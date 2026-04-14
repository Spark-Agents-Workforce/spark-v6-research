# Knowledge Intelligence — Phase 1b Build Brief

**Goal:** Add the ingest pipeline, search/ask actions, Spark agent knowledge tools, and crons. This makes the knowledge layer functional end-to-end.

**Verification:** `npx convex dev --once` must pass AND `pnpm build` must pass with zero errors. Commit when both pass.

---

## CRITICAL RULES

1. **ADDITIVE ONLY** — Do NOT modify Phase 1a files unless fixing a bug. No changes to schema.ts.
2. **"use node"** — Action files that call external APIs (AI, fetch) MUST have `"use node";` as the first line.
3. **Model files do NOT have "use node"** — They use `internalMutation`/`internalQuery` only.
4. **Follow existing patterns** — Look at `convex/agents/spark.ts` and `convex/agents/nodeActions.ts` for how agent tools and actions are structured.
5. **`internal.*` references** use `import { internal } from "../_generated/api"`.
6. **`components`** comes from `import { components } from "../_generated/api"`.
7. **`@convex-dev/agent`** version is `^0.6.1`. Use `Agent`, `createTool` from it.
8. **AI SDK imports**: `import { anthropic } from "@ai-sdk/anthropic"` — available in the project.
9. **ANTHROPIC_MODEL**: `import { ANTHROPIC_MODEL } from "../anthropic"` — currently `"claude-opus-4-6"`.
10. **scheduler pattern**: `ctx.scheduler.runAfter(0, internal.knowledge.ingest.nextStep, { args })` from a mutation to schedule next pipeline step.

---

## EXISTING CODE CONTEXT

### Current Spark Agent (`convex/agents/spark.ts`)

The spark agent uses `@convex-dev/agent`:
```typescript
import * as convexAgent from "@convex-dev/agent";
const Agent = convexAgent.Agent;
type ToolCtx = convexAgent.ToolCtx;
type SparkCtx = { orgId: Id<"orgs"> };
type MyCtx = ToolCtx & SparkCtx;

// Tools use createTool pattern:
const myTool = convexAgent.createTool<InputType, OutputType, MyCtx>({
  description: "...",
  inputSchema: z.object({ ... }),
  execute: async (ctx: MyCtx, args): Promise<unknown> => {
    return await ctx.runQuery(internal.some.query, { orgId: ctx.orgId, ...args });
  },
});

const sparkTools = { getLiveSessions, runOneoffQuery };

export const sparkAgent = new Agent<SparkCtx>(components.agent, {
  name: "Spark",
  languageModel: anthropic.chat(ANTHROPIC_MODEL),
  instructions: "...",
  tools: sparkTools,
  stopWhen: stepCountIs(5),
});
```

### Existing Model Files (`convex/knowledge/*.ts`)

Phase 1a created these internal CRUD functions:
- `internal.knowledge.sourcesModel.create` / `.get` / `.updateStatus` / `.findByHash` / `.listByKb` / `.createChunk` / `.getChunksBySource`
- `internal.knowledge.pagesModel.create` / `.get` / `.getBySlug` / `.findBySlugOrAlias` / `.update` / `.listByOrg` / `.getVersionsByPage` / `.createReference` / `.getBacklinks` / `.getOutboundLinks` / `.createAttribution` / `.getAttributionsByPage` / `.getAttributionsBySource`
- `internal.knowledge.ingestJobsModel.create` / `.get` / `.updateStatus` / `.updateProgress` / `.listByOrg` / `.getBySource`
- `internal.knowledge.knowledgeBasesModel.create` / `.get` / `.getByOrg` / `.getOrCreateDefault` / `.updateStats`

---

## Step 1: Create `convex/knowledge/ingest.ts` — Ingest Pipeline

This is a "use node" action file implementing the scheduled chain pipeline.

**Pipeline flow:**
1. `startIngest` (internalMutation) — create source + ingestJob + schedule `chunkSource`
2. `chunkSource` (internalAction) — split content into chunks, schedule `extractEntities`
3. `extractEntities` (internalAction) — AI extracts entities/concepts/claims, schedule `synthesizePages`
4. `synthesizePages` (internalAction) — AI creates/updates wiki pages, schedule `crossReference`
5. `crossReference` (internalAction) — AI creates references between pages, schedule `completeIngest`
6. `completeIngest` (internalMutation) — mark done, update KB stats

```typescript
"use node";

import { v } from "convex/values";
import { internalAction, internalMutation } from "../_generated/server";
import { internal } from "../_generated/api";
import { generateText } from "ai";
import { anthropic } from "@ai-sdk/anthropic";

// ─── STEP 1: START INGEST ───────────────────────────────────────────

export const startIngest = internalMutation({
  args: {
    orgId: v.id("orgs"),
    sourceId: v.id("sources"),
    knowledgeBaseId: v.id("knowledgeBases"),
  },
  handler: async (ctx, args) => {
    // Create ingest job
    const jobId = await ctx.db.insert("ingestJobs", {
      orgId: args.orgId,
      sourceId: args.sourceId,
      knowledgeBaseId: args.knowledgeBaseId,
      status: "pending",
      createdAt: Date.now(),
    });

    // Update source status
    await ctx.db.patch(args.sourceId, { status: "processing" });

    // Schedule chunking step
    await ctx.scheduler.runAfter(0, internal.knowledge.ingest.chunkSource, {
      jobId,
      sourceId: args.sourceId,
      orgId: args.orgId,
      knowledgeBaseId: args.knowledgeBaseId,
    });

    return jobId;
  },
});

// ─── STEP 2: CHUNK SOURCE ──────────────────────────────────────────

export const chunkSource = internalAction({
  args: {
    jobId: v.id("ingestJobs"),
    sourceId: v.id("sources"),
    orgId: v.id("orgs"),
    knowledgeBaseId: v.id("knowledgeBases"),
  },
  handler: async (ctx, args) => {
    await ctx.runMutation(internal.knowledge.ingestJobsModel.updateStatus, {
      id: args.jobId,
      status: "chunking",
      currentStep: "Splitting content into chunks",
      startedAt: Date.now(),
    });

    const source = await ctx.runQuery(internal.knowledge.sourcesModel.get, {
      id: args.sourceId,
    });
    if (!source || !source.content) {
      await ctx.runMutation(internal.knowledge.ingestJobsModel.updateStatus, {
        id: args.jobId,
        status: "failed",
        error: "Source has no content",
      });
      return;
    }

    // Simple chunking: split by paragraphs, ~2000 chars per chunk
    const paragraphs = source.content.split(/\n\n+/);
    const chunks: { content: string; index: number }[] = [];
    let current = "";
    let index = 0;

    for (const para of paragraphs) {
      if (current.length + para.length > 2000 && current.length > 0) {
        chunks.push({ content: current.trim(), index });
        index++;
        current = para;
      } else {
        current += (current ? "\n\n" : "") + para;
      }
    }
    if (current.trim()) {
      chunks.push({ content: current.trim(), index });
    }

    // Store chunks
    for (const chunk of chunks) {
      await ctx.runMutation(internal.knowledge.sourcesModel.createChunk, {
        sourceId: args.sourceId,
        orgId: args.orgId,
        chunkIndex: chunk.index,
        content: chunk.content,
        tokenCount: Math.ceil(chunk.content.length / 4), // rough estimate
      });
    }

    // Schedule extraction
    await ctx.scheduler.runAfter(0, internal.knowledge.ingest.extractEntities, {
      jobId: args.jobId,
      sourceId: args.sourceId,
      orgId: args.orgId,
      knowledgeBaseId: args.knowledgeBaseId,
    });
  },
});

// ─── STEP 3: EXTRACT ENTITIES ──────────────────────────────────────

export const extractEntities = internalAction({
  args: {
    jobId: v.id("ingestJobs"),
    sourceId: v.id("sources"),
    orgId: v.id("orgs"),
    knowledgeBaseId: v.id("knowledgeBases"),
  },
  handler: async (ctx, args) => {
    await ctx.runMutation(internal.knowledge.ingestJobsModel.updateStatus, {
      id: args.jobId,
      status: "extracting",
      currentStep: "Extracting entities and concepts with AI",
    });

    const source = await ctx.runQuery(internal.knowledge.sourcesModel.get, {
      id: args.sourceId,
    });
    if (!source || !source.content) {
      await ctx.runMutation(internal.knowledge.ingestJobsModel.updateStatus, {
        id: args.jobId,
        status: "failed",
        error: "Source content not found",
      });
      return;
    }

    // Use AI to extract entities
    const { text } = await generateText({
      model: anthropic("claude-sonnet-4-20250514"),
      system: `You are a knowledge extraction agent. Given a source document, extract entities, concepts, and key claims.

Return ONLY valid JSON with this structure:
{
  "entities": [
    {
      "name": "string (canonical name)",
      "type": "entity|concept|project|pattern|decision|question",
      "description": "string (1-2 sentence summary)",
      "tags": ["string"],
      "claims": ["string (key fact or claim about this entity)"]
    }
  ]
}

Rules:
- Extract 3-15 entities depending on document complexity
- Use canonical names (e.g., "React" not "React.js" or "ReactJS")
- Each entity should have at least 1 claim
- Be specific about what the source actually says, not what you know generally
- Types: "entity" for named things (people, companies, tools), "concept" for ideas/methodologies, "project" for initiatives, "pattern" for recurring patterns, "decision" for architectural/business decisions, "question" for open questions`,
      prompt: `Extract entities from this source document titled "${source.title}":\n\n${source.content.slice(0, 30000)}`,
    });

    let extraction: { entities: Array<{ name: string; type: string; description: string; tags: string[]; claims: string[] }> };
    try {
      // Extract JSON from the response (handle markdown code blocks)
      const jsonMatch = text.match(/```(?:json)?\s*\n?([\s\S]*?)\n?```/) || [null, text];
      extraction = JSON.parse(jsonMatch[1] || text);
    } catch (e) {
      await ctx.runMutation(internal.knowledge.ingestJobsModel.updateStatus, {
        id: args.jobId,
        status: "failed",
        error: `Failed to parse extraction: ${e instanceof Error ? e.message : String(e)}`,
      });
      return;
    }

    // Schedule synthesis with extracted entities
    await ctx.scheduler.runAfter(0, internal.knowledge.ingest.synthesizePages, {
      jobId: args.jobId,
      sourceId: args.sourceId,
      orgId: args.orgId,
      knowledgeBaseId: args.knowledgeBaseId,
      entities: extraction.entities.map(e => ({
        name: e.name,
        type: e.type as "entity" | "concept" | "project" | "pattern" | "decision" | "question",
        description: e.description,
        tags: e.tags || [],
        claims: e.claims || [],
      })),
    });
  },
});

// ─── STEP 4: SYNTHESIZE PAGES ──────────────────────────────────────

export const synthesizePages = internalAction({
  args: {
    jobId: v.id("ingestJobs"),
    sourceId: v.id("sources"),
    orgId: v.id("orgs"),
    knowledgeBaseId: v.id("knowledgeBases"),
    entities: v.array(v.object({
      name: v.string(),
      type: v.union(
        v.literal("entity"), v.literal("concept"), v.literal("project"),
        v.literal("pattern"), v.literal("decision"), v.literal("question"),
      ),
      description: v.string(),
      tags: v.array(v.string()),
      claims: v.array(v.string()),
    })),
  },
  handler: async (ctx, args) => {
    await ctx.runMutation(internal.knowledge.ingestJobsModel.updateStatus, {
      id: args.jobId,
      status: "synthesizing",
      currentStep: "Creating and updating wiki pages",
    });

    const source = await ctx.runQuery(internal.knowledge.sourcesModel.get, {
      id: args.sourceId,
    });

    const createdPageIds: string[] = [];
    let pagesCreated = 0;
    let pagesUpdated = 0;

    for (const entity of args.entities) {
      // Check if page already exists
      const existing = await ctx.runQuery(internal.knowledge.pagesModel.findBySlugOrAlias, {
        orgId: args.orgId,
        name: entity.name,
      });

      if (existing) {
        // Merge new info into existing page
        const { text: mergedContent } = await generateText({
          model: anthropic("claude-sonnet-4-20250514"),
          system: `You are a wiki page editor. Merge new information into an existing wiki page.

Rules:
- Preserve all existing content that is still accurate
- Add new information from the source naturally
- Use markdown formatting
- Add source attribution inline where new claims appear: [Source: <source_title>]
- Do not duplicate existing information
- If new info contradicts existing, note both perspectives
- Keep the page focused on its topic
- Return ONLY the updated markdown content, no meta-commentary`,
          prompt: `Existing page "${existing.title}":\n\n${existing.content}\n\n---\n\nNew information from source "${source?.title || "Unknown"}":\n\n${entity.description}\n\nKey claims:\n${entity.claims.map(c => `- ${c}`).join("\n")}`,
        });

        await ctx.runMutation(internal.knowledge.pagesModel.update, {
          id: existing._id,
          content: mergedContent,
          sourceCount: existing.sourceCount + 1,
          changedBy: "ingest",
          changeReason: `Updated from source: ${source?.title || "Unknown"}`,
          sourceIds: [args.sourceId],
        });

        // Create attribution
        for (const claim of entity.claims) {
          await ctx.runMutation(internal.knowledge.pagesModel.createAttribution, {
            pageId: existing._id,
            sourceId: args.sourceId,
            orgId: args.orgId,
            excerpt: claim,
          });
        }

        createdPageIds.push(existing._id);
        pagesUpdated++;
      } else {
        // Create new page
        const slug = entity.name.toLowerCase().replace(/[^a-z0-9]+/g, "-").replace(/^-|-$/g, "");

        const { text: pageContent } = await generateText({
          model: anthropic("claude-sonnet-4-20250514"),
          system: `You are a wiki page author. Create a comprehensive wiki page from the given entity information.

Rules:
- Use markdown formatting with clear sections
- Start with a 1-2 sentence summary
- Organize information logically
- Add source attribution: [Source: <source_title>]
- Be factual and specific — only state what the source says
- Include a "Key Facts" or "Overview" section
- Return ONLY the markdown content`,
          prompt: `Create a wiki page for "${entity.name}" (type: ${entity.type}).\n\nDescription: ${entity.description}\n\nKey claims from source "${source?.title || "Unknown"}":\n${entity.claims.map(c => `- ${c}`).join("\n")}`,
        });

        const pageId = await ctx.runMutation(internal.knowledge.pagesModel.create, {
          orgId: args.orgId,
          knowledgeBaseId: args.knowledgeBaseId,
          title: entity.name,
          slug,
          content: pageContent,
          pageType: entity.type,
          tags: entity.tags,
          status: "active",
          sourceCount: 1,
          createdBy: "ingest",
        });

        // Create attributions
        for (const claim of entity.claims) {
          await ctx.runMutation(internal.knowledge.pagesModel.createAttribution, {
            pageId,
            sourceId: args.sourceId,
            orgId: args.orgId,
            excerpt: claim,
          });
        }

        createdPageIds.push(pageId);
        pagesCreated++;
      }
    }

    // Update progress
    await ctx.runMutation(internal.knowledge.ingestJobsModel.updateProgress, {
      id: args.jobId,
      progress: {
        entitiesExtracted: args.entities.length,
        pagesCreated,
        pagesUpdated,
        referencesCreated: 0,
      },
      pageIds: createdPageIds as any,
    });

    // Schedule cross-referencing
    await ctx.scheduler.runAfter(0, internal.knowledge.ingest.crossReference, {
      jobId: args.jobId,
      orgId: args.orgId,
      knowledgeBaseId: args.knowledgeBaseId,
      pageIds: createdPageIds as any,
    });
  },
});

// ─── STEP 5: CROSS-REFERENCE ───────────────────────────────────────

export const crossReference = internalAction({
  args: {
    jobId: v.id("ingestJobs"),
    orgId: v.id("orgs"),
    knowledgeBaseId: v.id("knowledgeBases"),
    pageIds: v.array(v.string()),
  },
  handler: async (ctx, args) => {
    await ctx.runMutation(internal.knowledge.ingestJobsModel.updateStatus, {
      id: args.jobId,
      status: "cross_referencing",
      currentStep: "Building cross-references between pages",
    });

    // Get all active pages for this org to find cross-reference targets
    const allPages = await ctx.runQuery(internal.knowledge.pagesModel.listByOrg, {
      orgId: args.orgId,
      status: "active",
    });

    const pageTitleMap = allPages.map(p => ({ id: p._id, title: p.title, slug: p.slug }));
    let refsCreated = 0;

    for (const pageIdStr of args.pageIds) {
      const page = await ctx.runQuery(internal.knowledge.pagesModel.get, {
        id: pageIdStr as any,
      });
      if (!page) continue;

      // Use AI to find references
      const { text } = await generateText({
        model: anthropic("claude-sonnet-4-20250514"),
        system: `You analyze wiki pages to find cross-references to other pages.

Given a wiki page and a list of other page titles, identify which other pages are referenced, mentioned, or related.

Return ONLY valid JSON:
{
  "references": [
    {
      "targetTitle": "exact title from the list",
      "type": "mentions|depends_on|contradicts|part_of|related_to",
      "context": "brief snippet showing the connection"
    }
  ]
}

Rules:
- Only reference pages from the provided list
- Use exact titles from the list
- "mentions" for direct references
- "depends_on" for conceptual dependencies
- "contradicts" for conflicting information
- "part_of" for hierarchical relationships
- "related_to" for loose topical connections
- Be conservative — only include clear connections`,
        prompt: `Page: "${page.title}"\nContent:\n${page.content.slice(0, 10000)}\n\nAvailable pages:\n${pageTitleMap.filter(p => p.id !== page._id).map(p => `- ${p.title}`).join("\n")}`,
      });

      try {
        const jsonMatch = text.match(/```(?:json)?\s*\n?([\s\S]*?)\n?```/) || [null, text];
        const result = JSON.parse(jsonMatch[1] || text);

        for (const ref of result.references || []) {
          const targetPage = allPages.find(p =>
            p.title.toLowerCase() === ref.targetTitle.toLowerCase()
          );
          if (!targetPage || targetPage._id === page._id) continue;

          const validTypes = ["mentions", "depends_on", "contradicts", "supersedes", "part_of", "related_to"];
          const refType = validTypes.includes(ref.type) ? ref.type : "related_to";

          await ctx.runMutation(internal.knowledge.pagesModel.createReference, {
            orgId: args.orgId,
            fromPageId: page._id,
            toPageId: targetPage._id,
            referenceType: refType as any,
            context: ref.context?.slice(0, 500),
          });
          refsCreated++;
        }
      } catch {
        // Non-fatal: cross-referencing failure doesn't block completion
        console.warn(`Cross-reference parsing failed for page ${page.title}`);
      }
    }

    // Schedule completion
    await ctx.scheduler.runAfter(0, internal.knowledge.ingest.completeIngest, {
      jobId: args.jobId,
      orgId: args.orgId,
      knowledgeBaseId: args.knowledgeBaseId,
      refsCreated,
    });
  },
});

// ─── STEP 6: COMPLETE INGEST ───────────────────────────────────────

export const completeIngest = internalMutation({
  args: {
    jobId: v.id("ingestJobs"),
    orgId: v.id("orgs"),
    knowledgeBaseId: v.id("knowledgeBases"),
    refsCreated: v.number(),
  },
  handler: async (ctx, args) => {
    const job = await ctx.db.get(args.jobId);
    if (!job) return;

    // Update job status
    await ctx.db.patch(args.jobId, {
      status: "completed" as const,
      currentStep: "Done",
      completedAt: Date.now(),
      progress: {
        entitiesExtracted: job.progress?.entitiesExtracted ?? 0,
        pagesCreated: job.progress?.pagesCreated ?? 0,
        pagesUpdated: job.progress?.pagesUpdated ?? 0,
        referencesCreated: args.refsCreated,
      },
    });

    // Update source status
    await ctx.db.patch(job.sourceId, { status: "processed" as const });

    // Update KB stats
    const kb = await ctx.db.get(args.knowledgeBaseId);
    if (kb) {
      const pageCount = (await ctx.db
        .query("pages")
        .withIndex("by_kb", (q) => q.eq("knowledgeBaseId", args.knowledgeBaseId).eq("status", "active"))
        .collect()).length;
      const sourceCount = (await ctx.db
        .query("sources")
        .withIndex("by_kb", (q) => q.eq("knowledgeBaseId", args.knowledgeBaseId).eq("status", "processed"))
        .collect()).length;

      await ctx.db.patch(args.knowledgeBaseId, {
        pageCount,
        sourceCount,
        lastIngestAt: Date.now(),
      });
    }
  },
});

// ─── SESSION AUTO-INGEST (CRON) ────────────────────────────────────

export const autoIngestSessions = internalAction({
  args: {},
  handler: async (ctx) => {
    // Find all orgs with knowledge bases
    const allKbs = await ctx.runQuery(internal.knowledge.ingest.listAllKbs, {});

    for (const kb of allKbs) {
      // Find recent scored sessions that have knowledgeCreated content
      const sessions = await ctx.runQuery(internal.knowledge.ingest.findIngestibleSessions, {
        orgId: kb.orgId,
      });

      for (const session of sessions) {
        // Check if already ingested
        const existingSource = await ctx.runQuery(internal.knowledge.sourcesModel.findByHash, {
          orgId: kb.orgId,
          contentHash: `session-${session._id}`,
        });
        if (existingSource) continue;

        // Build content from session
        const content = [
          `# Session: ${session.displayName} — ${session.summary || "Work session"}`,
          "",
          session.summary ? `## Summary\n${session.summary}` : "",
          session.knowledgeCreated ? `## Knowledge Created\n${session.knowledgeCreated}` : "",
          session.decisionsMade ? `## Decisions Made\n${session.decisionsMade}` : "",
          session.reasoning ? `## Reasoning\n${session.reasoning}` : "",
          `## Metadata`,
          `- Actor: ${session.displayName} (${session.actor})`,
          `- Repos: ${(session.repos || []).join(", ")}`,
          `- Work Type: ${session.workType || "unknown"}`,
          `- Duration: ${Math.round((session.duration || 0) / 60000)} minutes`,
          `- Date: ${new Date(session.startTime).toISOString().split("T")[0]}`,
        ].filter(Boolean).join("\n");

        // Create source and trigger ingest
        const sourceId = await ctx.runMutation(internal.knowledge.sourcesModel.create, {
          orgId: kb.orgId,
          knowledgeBaseId: kb._id,
          title: `Session: ${session.displayName} — ${session.summary?.slice(0, 80) || "Work session"}`,
          sourceType: "session",
          content,
          contentHash: `session-${session._id}`,
          sessionId: session._id,
          status: "pending",
        });

        // Start ingest
        await ctx.runMutation(internal.knowledge.ingest.startIngest, {
          orgId: kb.orgId,
          sourceId,
          knowledgeBaseId: kb._id,
        });
      }
    }
  },
});

// Helper queries for the cron
export const listAllKbs = internalQuery({
  args: {},
  handler: async (ctx) => {
    // Get all knowledge bases (cross-org for cron)
    return await ctx.db.query("knowledgeBases").collect();
  },
});

export const findIngestibleSessions = internalQuery({
  args: { orgId: v.id("orgs") },
  handler: async (ctx, { orgId }) => {
    // Get recent scored sessions with knowledgeCreated content
    const cutoff = Date.now() - 24 * 60 * 60 * 1000; // last 24 hours
    const sessions = await ctx.db
      .query("sessions")
      .withIndex("by_org_startTime", (q) => q.eq("orgId", orgId).gte("startTime", cutoff))
      .collect();

    return sessions.filter(
      (s) => s.status === "scored" && s.knowledgeCreated && s.knowledgeCreated.length > 10
    );
  },
});
```

**IMPORTANT:** The `internalQuery` import is needed alongside `internalAction` and `internalMutation`. The file needs:
```typescript
import { internalAction, internalMutation } from "../_generated/server";
```
But ALSO needs `internalQuery` for the helper queries at the bottom. Import all three:
```typescript
import { internalAction, internalMutation, internalQuery } from "../_generated/server";
```

---

## Step 2: Create `convex/knowledge/query.ts` — Search + Ask

"use node" action file for knowledge search and ask functionality.

```typescript
"use node";

import { v } from "convex/values";
import { internalAction } from "../_generated/server";
import { internal } from "../_generated/api";
import { generateText } from "ai";
import { anthropic } from "@ai-sdk/anthropic";

export const ask = internalAction({
  args: {
    orgId: v.id("orgs"),
    question: v.string(),
    limit: v.optional(v.number()),
  },
  handler: async (ctx, args) => {
    // Search pages using text search
    const searchResults = await ctx.runQuery(internal.knowledge.query.searchPages, {
      orgId: args.orgId,
      query: args.question,
      limit: args.limit ?? 10,
    });

    if (searchResults.length === 0) {
      return {
        answer: "I don't have any knowledge pages that match your question. Try adding some sources to your knowledge base first.",
        pageIds: [],
        pages: [],
      };
    }

    // Build context from search results
    const context = searchResults
      .map((p: any) => `## ${p.title} (${p.pageType})\n${p.content}`)
      .join("\n\n---\n\n");

    // Generate answer
    const { text: answer } = await generateText({
      model: anthropic("claude-sonnet-4-20250514"),
      system: `You are a knowledge assistant. Answer questions using the provided wiki pages. Always cite which pages your answer draws from by mentioning the page title in brackets, e.g., [Page: React Hooks].

Rules:
- Only use information from the provided pages
- If the pages don't contain enough information, say so
- Be concise but thorough
- Cite specific pages for each claim`,
      prompt: `Question: ${args.question}\n\nKnowledge base pages:\n\n${context.slice(0, 50000)}`,
    });

    return {
      answer,
      pageIds: searchResults.map((p: any) => p._id),
      pages: searchResults.map((p: any) => ({ id: p._id, title: p.title, slug: p.slug, pageType: p.pageType })),
    };
  },
});

// Helper query for text search (runs in query context, not action)
export const searchPages = internalQuery({
  args: {
    orgId: v.id("orgs"),
    query: v.string(),
    limit: v.optional(v.number()),
  },
  handler: async (ctx, { orgId, query: searchQuery, limit }) => {
    return await ctx.db
      .query("pages")
      .withSearchIndex("search_pages", (q) =>
        q.search("content", searchQuery).eq("orgId", orgId)
      )
      .take(limit ?? 20);
  },
});
```

**IMPORTANT:** This file also needs `internalQuery`:
```typescript
import { internalAction } from "../_generated/server";
```
Must be:
```typescript
import { internalAction, internalQuery } from "../_generated/server";
```

Wait — `internalQuery` is imported from `"../_generated/server"`. Make sure both `internalAction` and `internalQuery` are imported.

Actually, looking at the existing code pattern, `internalQuery` needs to be imported. The file should have:
```typescript
import { internalAction } from "../_generated/server";
import { internalQuery } from "../_generated/server";
```
Or combined:
```typescript
import { internalAction, internalQuery } from "../_generated/server";
```

---

## Step 3: Add Spark Agent Knowledge Tools

Edit `convex/agents/spark.ts`. Add 5 new knowledge tools to the `sparkTools` object.

**What to add (after the existing `runOneoffQuery` tool, before `sparkTools` object):**

```typescript
// ─── KNOWLEDGE TOOLS ─────────────────────────────────────────────────

type SearchKnowledgeInput = { query: string; pageType?: string; limit?: number };
const searchKnowledge = convexAgent.createTool<SearchKnowledgeInput, unknown, MyCtx>({
  description:
    "Search the knowledge wiki for pages matching a query. Returns page titles, types, and content snippets. Use this to find information in the team's knowledge base before answering knowledge-related questions.",
  inputSchema: z.object({
    query: z.string().describe("Search query to find relevant wiki pages"),
    pageType: z
      .enum(["entity", "concept", "project", "pattern", "decision", "question", "glossary", "index", "log"])
      .optional()
      .describe("Optional filter by page type"),
    limit: z.number().optional().describe("Max results to return (default 10)"),
  }),
  execute: async (ctx: MyCtx, args): Promise<unknown> => {
    const results = await ctx.runQuery(internal.knowledge.query.searchPages, {
      orgId: ctx.orgId,
      query: args.query,
      limit: args.limit ?? 10,
    });
    return results.map((p: any) => ({
      id: p._id,
      title: p.title,
      slug: p.slug,
      pageType: p.pageType,
      status: p.status,
      confidence: p.confidence,
      sourceCount: p.sourceCount,
      snippet: p.content.slice(0, 300),
      tags: p.tags,
    }));
  },
});

type GetKnowledgeItemInput = { slug: string };
const getKnowledgeItem = convexAgent.createTool<GetKnowledgeItemInput, unknown, MyCtx>({
  description:
    "Get a full wiki page by its slug. Returns the complete page content, backlinks, and source attributions.",
  inputSchema: z.object({
    slug: z.string().describe("URL slug of the wiki page to retrieve"),
  }),
  execute: async (ctx: MyCtx, args): Promise<unknown> => {
    return await ctx.runQuery(internal.knowledge.pagesModel.getBySlug, {
      orgId: ctx.orgId,
      slug: args.slug,
    });
  },
});

type AddKnowledgeItemInput = {
  title: string;
  content: string;
  pageType?: string;
  tags?: string[];
};
const addKnowledgeItem = convexAgent.createTool<AddKnowledgeItemInput, unknown, MyCtx>({
  description:
    "Create or update a wiki page in the knowledge base. If a page with the same title/slug already exists, it will be updated with the new content.",
  inputSchema: z.object({
    title: z.string().describe("Page title"),
    content: z.string().describe("Markdown content for the page"),
    pageType: z
      .enum(["entity", "concept", "project", "pattern", "decision", "question", "glossary", "index", "log"])
      .optional()
      .describe("Page type (default: concept)"),
    tags: z.array(z.string()).optional().describe("Tags for the page"),
  }),
  execute: async (ctx: MyCtx, args): Promise<unknown> => {
    // Get or create default KB
    const kbId = await ctx.runMutation(internal.knowledge.knowledgeBasesModel.getOrCreateDefault, {
      orgId: ctx.orgId,
    });

    const slug = args.title.toLowerCase().replace(/[^a-z0-9]+/g, "-").replace(/^-|-$/g, "");

    // Check for existing page
    const existing = await ctx.runQuery(internal.knowledge.pagesModel.getBySlug, {
      orgId: ctx.orgId,
      slug,
    });

    if (existing) {
      await ctx.runMutation(internal.knowledge.pagesModel.update, {
        id: existing._id,
        content: args.content,
        title: args.title,
        tags: args.tags,
        changedBy: "spark",
        changeReason: "Updated by Spark agent",
      });
      return { action: "updated", pageId: existing._id, slug };
    }

    const pageId = await ctx.runMutation(internal.knowledge.pagesModel.create, {
      orgId: ctx.orgId,
      knowledgeBaseId: kbId,
      title: args.title,
      slug,
      content: args.content,
      pageType: (args.pageType as any) ?? "concept",
      tags: args.tags ?? [],
      status: "active",
      sourceCount: 0,
      createdBy: "spark",
    });

    return { action: "created", pageId, slug };
  },
});

type ListKnowledgeSourcesInput = { status?: string };
const listKnowledgeSources = convexAgent.createTool<ListKnowledgeSourcesInput, unknown, MyCtx>({
  description:
    "List raw knowledge sources by status. Shows what documents have been ingested into the knowledge base.",
  inputSchema: z.object({
    status: z
      .enum(["pending", "processing", "processed", "failed"])
      .optional()
      .describe("Filter by processing status"),
  }),
  execute: async (ctx: MyCtx, args): Promise<unknown> => {
    // Get org's default KB
    const kbs = await ctx.runQuery(internal.knowledge.knowledgeBasesModel.getByOrg, {
      orgId: ctx.orgId,
    });
    if (kbs.length === 0) return [];

    const sources = await ctx.runQuery(internal.knowledge.sourcesModel.listByKb, {
      knowledgeBaseId: kbs[0]._id,
      ...(args.status ? { status: args.status as any } : {}),
    });

    return sources.map((s: any) => ({
      id: s._id,
      title: s.title,
      sourceType: s.sourceType,
      status: s.status,
      createdAt: s.createdAt,
    }));
  },
});

type SummarizeKnowledgeInput = { topic: string };
const summarizeKnowledge = convexAgent.createTool<SummarizeKnowledgeInput, unknown, MyCtx>({
  description:
    "Search and return multiple wiki pages for a topic to synthesize into an answer. Use for broad topic overviews that span multiple pages.",
  inputSchema: z.object({
    topic: z.string().describe("Topic to summarize across knowledge pages"),
  }),
  execute: async (ctx: MyCtx, args): Promise<unknown> => {
    const results = await ctx.runQuery(internal.knowledge.query.searchPages, {
      orgId: ctx.orgId,
      query: args.topic,
      limit: 15,
    });
    return results.map((p: any) => ({
      id: p._id,
      title: p.title,
      pageType: p.pageType,
      content: p.content,
      tags: p.tags,
      sourceCount: p.sourceCount,
    }));
  },
});
```

**Then update the `sparkTools` object:**

Change:
```typescript
const sparkTools = {
  getLiveSessions,
  runOneoffQuery,
};
```

To:
```typescript
const sparkTools = {
  getLiveSessions,
  runOneoffQuery,
  searchKnowledge,
  getKnowledgeItem,
  addKnowledgeItem,
  listKnowledgeSources,
  summarizeKnowledge,
};
```

**Also update `stepCountIs`:** Change `stepCountIs(5)` to `stepCountIs(8)` on the agent definition — knowledge workflows need more steps.

---

## Step 4: Add Knowledge Cron

Edit `convex/crons.ts`. Add after the existing monthly synthesis cron:

```typescript
crons.interval("knowledge session bridge", { minutes: 30 },
  internal.knowledge.ingest.autoIngestSessions);
```

**IMPORTANT:** The `autoIngestSessions` function is defined in `convex/knowledge/ingest.ts` as an `internalAction`. Make sure the `internal.knowledge.ingest.autoIngestSessions` reference matches.

---

## Step 5: Verify

1. Run `npx convex dev --once` — must complete with no errors
2. Run `pnpm build` — must complete with no errors
3. If both pass, commit with message: `feat: add Knowledge Intelligence pipeline + agent tools (Phase 1b)`

### Common Issues to Watch For:

- **Missing "use node":** `ingest.ts` and `query.ts` must have `"use node";` as the FIRST LINE (before any imports).
- **Import issues in ingest.ts:** Needs `internalAction`, `internalMutation`, AND `internalQuery` from `"../_generated/server"`.
- **Import issues in query.ts:** Needs `internalAction` AND `internalQuery`.
- **Convex function references:** `internal.knowledge.ingest.*` must match the exported function names exactly.
- **Type mismatches in spark.ts:** The `createTool` generic type params must match. If there are issues, use `convexAgent.createTool<any, any, MyCtx>` as a fallback.
- **`generateText` import:** `import { generateText } from "ai"` — this is from the Vercel AI SDK, already installed.
- **`internalQuery` not on "use node" files:** Actually, `internalQuery` CAN be exported from a "use node" file — Convex routes it correctly. But if there are issues, move the `searchPages` query to a separate file (e.g., `convex/knowledge/queryHelpers.ts` without "use node").

### If `internalQuery` in a "use node" file causes errors:

Create `convex/knowledge/queryHelpers.ts` (NO "use node"):
```typescript
import { v } from "convex/values";
import { internalQuery } from "../_generated/server";

export const searchPages = internalQuery({
  args: {
    orgId: v.id("orgs"),
    query: v.string(),
    limit: v.optional(v.number()),
  },
  handler: async (ctx, { orgId, query: searchQuery, limit }) => {
    return await ctx.db
      .query("pages")
      .withSearchIndex("search_pages", (q) =>
        q.search("content", searchQuery).eq("orgId", orgId)
      )
      .take(limit ?? 20);
  },
});
```

And update references in `query.ts` and `spark.ts` to use `internal.knowledge.queryHelpers.searchPages`.

Similarly, move `listAllKbs` and `findIngestibleSessions` from `ingest.ts` to a separate `convex/knowledge/ingestHelpers.ts` file (NO "use node").

---

## File Summary

| File | Type | Description |
|---|---|---|
| `convex/knowledge/ingest.ts` | New | Ingest pipeline: 6-step scheduled chain with AI extraction + synthesis |
| `convex/knowledge/query.ts` | New | Search + ask actions for querying the knowledge base |
| `convex/agents/spark.ts` | Modified | Add 5 knowledge tools + bump stepCount to 8 |
| `convex/crons.ts` | Modified | Add knowledge session bridge cron |

Optional (if "use node" + internalQuery causes issues):
| `convex/knowledge/queryHelpers.ts` | New | Search query moved out of "use node" file |
| `convex/knowledge/ingestHelpers.ts` | New | Helper queries moved out of "use node" file |
