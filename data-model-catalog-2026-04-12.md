# Spark v6 — Unified Data Model Catalog

**Date:** 2026-04-12
**Author:** Database architecture review (subagent)
**Sources reviewed:**
- `spec/api.md` (API & Agent Interface — most complete schema definitions)
- `spec/ux/agents.md` (Agents UX)
- `spec/ux/chat.md` (Chat UX)
- `spec/ux/pulse.md` (Pulse UX)
- `spec/ux/findings.md` (Findings UX)
- `spec/knowledge.md` (Knowledge Architecture)

---

## Table Catalog

### 1. `events`

The normalized event store. All external signals land here after ingestion.

| Field | Type | Description |
|-------|------|-------------|
| `orgId` | string | Owning org. Derived from source auth (Composio user_id, webhook secret, API key). |
| `source` | string | Tool that generated it: `"github"`, `"slack"`, `"asana"`, `"notion"`, `"custom"` |
| `via` | string | Delivery channel: `"webhook"`, `"composio"`, `"api"` |
| `type` | string | Event type: `"push"`, `"pull_request"`, `"task_updated"`, `"message"`, etc. |
| `actor` | string | Who did it (person name or ID from source) |
| `summary` | string | One-line human-readable description |
| `timestamp` | number | When it happened (source timestamp, not receive time) |
| `raw` | object | Full original payload, preserved for extraction |
| `processed` | boolean | Whether the extractor has handled this event (default: false) |

**Referenced in:** api.md (Pipe 1 — full schema), chat.md (data source for `runOneoffQuery`), pulse.md (recent signals), knowledge.md (signal source for ingest pipeline)

**Consistency:** ✅ Clean. Schema defined once in api.md. Other files reference the table without contradicting the schema.

---

### 2. `knowledgePages`

The intelligence base. Every piece of structured knowledge — facts, patterns, decisions, entity profiles, projects, questions, findings, and goals.

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | Page type (see type catalog below) |
| `orgId` | string | Owning org (implied by all multi-tenant rules) |
| Frontmatter fields (vary by type): | | |
| — `entity` | string | Entity name (for pattern, entity types) |
| — `tags` | string[] | Categorization tags |
| — `confidence` | string | `"high"` / `"medium"` / `"low"` |
| — `lastConfirmed` | string (date) | Last evidence confirmation date |
| — `sources` | number | Count of source evidence items |
| Compiled Truth | markdown | Rewritable synthesis of current understanding |
| Evidence Timeline | markdown | Append-only, reverse-chronological evidence entries |
| Finding-specific fields (type = `"finding"`): | | |
| — `severity` | string | `"high"` / `"medium"` / `"low"` |
| — `status` | string | `"new"` / `"acknowledged"` / `"resolved"` / `"dismissed"` |
| — `implication` | string | Business impact ("the So What") |
| — `findingType` | string | One of seven finding types (see below) |
| — `sourceAgent` | string | Which computational layer run produced this |
| — `sourceRun` | string | Managed Agent session ID for traceability |

**Referenced in:** api.md (Pipe 2 tools, Pipe 7 frontend), chat.md (search, entity lookup, artifact storage), pulse.md (facts, goals, findings, entity profiles), findings.md (findings are knowledge pages), knowledge.md (canonical definition), agents.md (agent output destination)

#### ⚠️ INCONSISTENCY: `type` values across specs

| Type value | Defined in | Notes |
|------------|-----------|-------|
| `fact` | knowledge.md (K-6) | ✅ |
| `pattern` | knowledge.md (K-6) | ✅ |
| `decision` | knowledge.md (K-6) | ✅ |
| `entity` | knowledge.md (K-6) | ✅ |
| `project` | knowledge.md (K-6) | ✅ |
| `question` | knowledge.md (K-6) | ✅ |
| `finding` | findings.md (U-55) | ⚠️ **Not in knowledge.md's K-6 list.** findings.md says "Findings are knowledge pages (`knowledgePages` table, `type: "finding"`)" but knowledge.md's canonical type list (K-6) only has 6 types and omits `finding`. |
| `goal` | pulse.md | ⚠️ **Not in knowledge.md's K-6 list. Not in any canonical type definition.** pulse.md references `knowledgePages (type: "goal")` with "structured frontmatter" but no spec formally defines this type or its frontmatter schema. |

**The canonical list in knowledge.md (decision K-6) says:**
> Six knowledge types: fact, pattern, decision, entity, project, question

**But the system actually uses 8 types.** `finding` is well-defined in findings.md but absent from K-6. `goal` is referenced in pulse.md but never formally defined anywhere.

**Recommendation:** Update K-6 in knowledge.md to list all 8 types. Define `goal` type with its frontmatter schema (targets, progress, deadline, etc.). Add `finding` to the canonical list with a cross-reference to findings.md.

#### Finding types (7 values for `findingType` field)

Defined in findings.md (U-54):
1. `contradiction`
2. `strategic_gap` (or `strategic gap` — no snake_case convention specified)
3. `resource_drift`
4. `emerging_capability`
5. `stale_decision`
6. `unanswered_question`
7. `blind_spot`

**Note:** findings.md uses human-readable names ("Strategic gap", "Resource drift") but doesn't specify the exact enum values. Implementation should standardize on either snake_case or kebab-case.

---

### 3. `threadOrgs`

Maps conversation threads to orgs, users, and purposes. Bridges `@convex-dev/agent` threads to Spark's multi-tenant model.

| Field | Type | Description |
|-------|------|-------------|
| `threadId` | string | Reference to `@convex-dev/agent` thread |
| `orgId` | string | Owning org |
| `userId` | string | Owning user |
| `purpose` | string | `"chat"` (default) \| `"pulse"` |
| `lastVisitAt` | number (timestamp) | Updated on page load; Pulse reads this for "what changed since last visit" |

**Referenced in:** chat.md (Auth + Threads section — full schema), pulse.md (thread lookup for briefings)

**Consistency:** ✅ Both files agree. chat.md defines the schema. pulse.md uses it correctly: `threadOrgs.byOrgAndPurpose(orgId, "pulse", userId)` and references `lastVisitAt` in the Pulse prompt template.

**Confirmed:** Yes, `threadOrgs` has both `purpose` and `lastVisitAt` fields.

---

### 4. `agentDefinitions`

Customer agent configurations. Also stores system agent configs (system tier, not customer-visible).

| Field | Type | Description | Source |
|-------|------|-------------|--------|
| `name` | string | Agent name | agents.md, api.md |
| `description` | string | Short summary | agents.md |
| `instructions` | string (markdown) | What the agent does (maps to MA `system`) | agents.md, api.md |
| `modelTier` | string | `"fast"` \| `"thorough"` | agents.md, api.md |
| `schedule` | string | Cron expression, interval, or event trigger | agents.md, api.md |
| `delivery` | object? | Optional: channel, target, condition | agents.md |
| `rubric` | string? (markdown) | Optional outcome definition (maps to `user.define_outcome`) | agents.md, api.md |
| `status` | string | `"draft"` \| `"active"` \| `"paused"` \| `"errored"` \| `"archived"` | agents.md |
| `anthropicAgentId` | string | Managed Agents API reference (internal) | agents.md |
| `anthropicEnvironmentId` | string | Managed Agents API reference (internal) | agents.md |
| `version` | number | Increments on edit | agents.md, api.md |
| `orgId` | string | Owning org | agents.md |

**Referenced in:** agents.md (full schema in "Data from DB" section), api.md (Pipe 3 system agents, Pipe 4 mapping table), pulse.md (agent health data source)

**Consistency between agents.md and api.md:** ✅ Consistent. agents.md has the complete field list. api.md's mapping table references a subset of the same fields with the same names and semantics. No conflicts.

**Note:** api.md (Pipe 3) mentions that system agent brain configs are "stored in `agentDefinitions` table (system tier, not customer-visible)." agents.md confirms the three-tier model but doesn't explicitly add a `tier` field to the schema. Implementation may need a `tier` field (`"system"` | `"customer"`) or a convention (e.g., system agents have no `schedule`).

---

### 5. `agentRuns`

Run history for customer agents. Pulled from Managed Agents SSE events.

| Field | Type (inferred) | Description | Source |
|-------|-----------------|-------------|--------|
| Start time | number (timestamp) | When the run started | agents.md |
| Duration | number | How long it ran | agents.md |
| Outcome | string | `"satisfied"` / `"failed"` / `"needs_revision"` | agents.md, api.md |
| Cost | number | Token cost for the run | agents.md |
| Token usage | object | From `span.model_request_end` | agents.md, api.md |
| Error events | object/string | From `session.error` | agents.md, api.md |
| `agentDefinitionId` | string (inferred) | Link to parent agent | api.md (Pipe 4 flow) |
| `orgId` | string (inferred) | Owning org | implied |

**Referenced in:** agents.md (detail view, run history), api.md (Pipe 4 flow, Pipe 7 frontend), pulse.md (agent health)

**⚠️ Issue:** No spec provides exact field names with types. agents.md describes fields narratively. Field names like "Start time" and "Duration" are human descriptions, not schema keys. Implementation will need to define exact field names (e.g., `startTime`, `duration`, `outcome`, `costCents`, `tokenUsage`, `errors`).

---

### 6. `usage`

Token usage tracking for all AI calls across the system.

| Field | Type | Description |
|-------|------|-------------|
| `orgId` | string | Which org |
| `source` | string | `"chat"`, `"extractor"`, `"synthesizer"`, `"customer-agent"`, `"dream-cycle"` |
| `agentId` | string? | Optional. For customer agents: which agentDefinition |
| `model` | string | `"claude-sonnet-4-6"`, `"claude-opus-4-6"` |
| `inputTokens` | number | Input/prompt tokens |
| `outputTokens` | number | Output/completion tokens |
| `cacheReadTokens` | number | Cached input tokens read |
| `cacheWriteTokens` | number | Cached input tokens written |
| `costCents` | number | Computed: tokens × current model rate |
| `timestamp` | number | When the call happened |

**Referenced in:** api.md (Usage Tracking section — full schema)

**Consistency on field naming (`inputTokens` vs `promptTokens`):**

| Context | Field name | Convention |
|---------|-----------|------------|
| Spark `usage` table (api.md) | `inputTokens` | camelCase ✅ |
| `@convex-dev/agent` usageHandler | `inputTokens` | camelCase (AI SDK convention) |
| `generateText` result (AI SDK) | `result.usage.inputTokens` | camelCase |
| Anthropic SSE `span.model_request_end` | `model_usage.input_tokens` | snake_case (Anthropic API convention) |

**Verdict:** ✅ The Spark table consistently uses `inputTokens` (camelCase). The Anthropic API uses `input_tokens` (snake_case) at the wire level, but that's a different layer — the Spark code maps from API format to table format. No actual inconsistency in the data model. `promptTokens` does not appear anywhere.

---

### 7. `sessions`

Internal event clusters. Not user-visible.

| Field | Type | Description |
|-------|------|-------------|
| (no explicit schema) | | |

**Referenced in:** chat.md ("sessions are internal event clusters, not user-visible"), pulse.md (clustered work data)

**⚠️ Issue:** No spec defines the `sessions` table schema. chat.md mentions it as a data source for `runOneoffQuery` and `getLiveSessions` tools, and parenthetically notes sessions are "internal event clusters, not user-visible." The table exists conceptually but has no formal definition.

**Recommendation:** Define the `sessions` schema — likely needs fields like `orgId`, `events` (array of event IDs or inline), `startTime`, `endTime`, `summary`, `actors`, `type`.

---

### 8. `brainConfigs`

Markdown prompts stored in Convex, loaded per AI generation.

| Field | Type | Description |
|-------|------|-------------|
| (no explicit schema) | | |

**Referenced in:** api.md (Pipe 2 — "Brain configs as markdown in DB"), chat.md (brain config context assembly)

**⚠️ Issue:** No spec defines the `brainConfigs` table schema. api.md says "markdown prompts stored in `brainConfigs` table, loaded per generation" and mentions "Brain prompt loaded in `nodeActions.ts`, concatenated with schema context from `schema.meta.ts`." But no fields are specified.

**Note:** api.md (Pipe 3) also says "Brain configs for system agents: Stored in `agentDefinitions` table (system tier)." This creates ambiguity — are system agent prompts in `brainConfigs` or `agentDefinitions`? Most likely: `brainConfigs` is for the Spark chat agent (Pipe 2) and `agentDefinitions.instructions` is for system/customer agents (Pipes 3-4).

---

### 9. `teamMembers`

People in the org.

| Field | Type | Description |
|-------|------|-------------|
| (no explicit schema) | | |

**Referenced in:** pulse.md ("people in the org" — listed as a data source)

**⚠️ Issue:** Only mentioned once in pulse.md's data sources list. No schema. May overlap with `knowledgePages` entity profiles for people — unclear if this is a separate denormalized table or if pulse.md is loosely referring to entity-type knowledge pages.

---

### 10. `pageVersions`

Version history for knowledge page editing.

| Field | Type | Description |
|-------|------|-------------|
| (no explicit schema) | | |

**Referenced in:** chat.md (Artifact System — "Storage: Convex (`knowledgePages` + `pageVersions`)")

**⚠️ Issue:** Mentioned once. No schema defined. Likely stores version snapshots for the document editing artifact system.

---

### 11. `threads` + `messages`

Conversation history. Managed by `@convex-dev/agent`.

| Field | Type | Description |
|-------|------|-------------|
| (external dependency schema) | | Defined by `@convex-dev/agent`, not Spark specs |

**Referenced in:** chat.md (conversation history)

**Note:** These are external dependency tables. Their schema is defined by the `@convex-dev/agent` library, not by Spark specs. `threadOrgs` is Spark's mapping layer on top.

---

## Phantom Tables Analysis

Tables or concepts referenced but never formally defined as standalone tables:

### `beliefs` — ❌ No table

- **Mentioned in:** pulse.md ("belief states"), chat.md widget catalog ("belief" widget type)
- **Reality:** Beliefs appear to be a derived concept from the knowledge base (confidence scores, pattern strength), not a standalone table. The "belief" widget renders a view over knowledge pages, not a separate `beliefs` table.
- **Recommendation:** Clarify in specs that beliefs are derived, not stored. Or if they are stored, define the table.

### `investigations` — ❌ No table

- **Mentioned in:** api.md (Pipe 3 computational layer flow), knowledge.md (Dream Cycle lint operations)
- **Reality:** Investigations are Managed Agent sessions. Their logs go into the agent message stream and results become `knowledgePages` (type: finding). No separate `investigations` table.
- **Recommendation:** No action needed — the concept is an agent session pattern, not a data entity.

### `goals` (as standalone) — ❌ No table

- **Mentioned in:** pulse.md references `knowledgePages (type: "goal")` with "structured frontmatter"
- **Reality:** Goals live in `knowledgePages` with `type: "goal"`. Not a standalone table. But `goal` is not in knowledge.md's canonical type list (K-6).
- **Recommendation:** Add `goal` to the canonical type list in knowledge.md with its frontmatter schema (targets, deadlines, progress metrics, etc.).

### `findings` (as standalone) — ❌ No table

- **Mentioned in:** findings.md extensively
- **Reality:** Findings are `knowledgePages` with `type: "finding"`. Correctly described in findings.md (U-55). Not a standalone table.
- **Status:** ✅ Correctly modeled, but `finding` type missing from K-6 canonical list.

---

## Cross-Cutting Inconsistencies Summary

### 1. 🔴 `knowledgePages.type` canonical list is incomplete (K-6)

**Severity: High — affects implementation.**

knowledge.md decision K-6 says "Six knowledge types: fact, pattern, decision, entity, project, question." The system actually uses 8 types. Both `finding` and `goal` are actively referenced in other specs but absent from the canonical definition.

**Fix:** Update K-6 to: "Eight knowledge types: fact, pattern, decision, entity, project, question, finding, goal."

### 2. 🟡 `agentRuns` has no formal schema

**Severity: Medium — will cause implementation ambiguity.**

agents.md describes the data narratively but never provides a field-by-field schema like api.md does for `events` and `usage`. Implementers will need to invent field names.

**Fix:** Add an explicit field table to agents.md or api.md.

### 3. 🟡 `sessions` table referenced but never schema-defined

**Severity: Medium — core to `getLiveSessions` tool.**

chat.md references "sessions are internal event clusters" but no spec defines the schema. This table is central to the `getLiveSessions` Spark tool.

**Fix:** Define schema in api.md or a new `spec/data-model.md`.

### 4. 🟡 `brainConfigs` vs `agentDefinitions.instructions` — overlapping prompt storage

**Severity: Medium — potential confusion.**

api.md Pipe 2 says Spark Chat brain configs are in `brainConfigs` table. Pipe 3 says system agent brain configs are in `agentDefinitions` table. The boundary is logical (Chat agent → brainConfigs, all other agents → agentDefinitions) but never stated explicitly.

**Fix:** Add a note clarifying: `brainConfigs` is for the Spark Chat agent only. System and customer agents use `agentDefinitions.instructions`.

### 5. 🟢 `findingType` enum values — no casing convention

**Severity: Low — cosmetic, but affects API consistency.**

findings.md lists finding types as human-readable ("Strategic gap", "Resource drift") without specifying the exact enum string format. Implementers may use `strategic_gap`, `strategic-gap`, or `strategicGap`.

**Fix:** Standardize in findings.md. Recommend snake_case to match: `contradiction`, `strategic_gap`, `resource_drift`, `emerging_capability`, `stale_decision`, `unanswered_question`, `blind_spot`.

### 6. 🟢 `teamMembers` — may be redundant with entity profiles

**Severity: Low — needs clarification.**

pulse.md lists `teamMembers` as a data source. Knowledge.md defines entity profiles for people as `knowledgePages (type: "entity")`. Are these the same data via different names, or does `teamMembers` hold structured membership records (role, start date, etc.) while entity profiles hold accumulated intelligence?

**Fix:** Clarify in specs. Most likely `teamMembers` is a lightweight membership table (orgId, userId, name, role) and entity profiles are the rich knowledge accumulation.

### 7. 🟢 `agentDefinitions` missing `tier` field

**Severity: Low — implicit but should be explicit.**

api.md says system agent configs are stored in `agentDefinitions` (system tier). agents.md schema doesn't include a `tier` field. The three-tier model (Spark agent, system agents, customer agents) implies a discriminator.

**Fix:** Add `tier: "system" | "customer"` to the agentDefinitions schema, or document the convention used to distinguish them.

---

## Complete Table Index

| # | Table | Schema Defined? | Primary Spec | Also Referenced In |
|---|-------|----------------|-------------|-------------------|
| 1 | `events` | ✅ Full | api.md | chat.md, pulse.md, knowledge.md |
| 2 | `knowledgePages` | ✅ Partial (base + finding fields) | knowledge.md, findings.md | api.md, chat.md, pulse.md, agents.md |
| 3 | `threadOrgs` | ✅ Full | chat.md | pulse.md |
| 4 | `agentDefinitions` | ✅ Full | agents.md | api.md, pulse.md |
| 5 | `agentRuns` | ⚠️ Narrative only | agents.md | api.md, pulse.md |
| 6 | `usage` | ✅ Full | api.md | — |
| 7 | `sessions` | ❌ No schema | chat.md | pulse.md |
| 8 | `brainConfigs` | ❌ No schema | api.md | chat.md |
| 9 | `teamMembers` | ❌ No schema | pulse.md | — |
| 10 | `pageVersions` | ❌ No schema | chat.md | — |
| 11 | `threads` + `messages` | External (`@convex-dev/agent`) | chat.md | — |

**Tables with full schemas:** 4 of 11
**Tables with partial/narrative schemas:** 2 of 11
**Tables with no schema:** 4 of 11 (plus 1 external dependency)

---

## Recommendations

1. **Immediate:** Update knowledge.md K-6 to list all 8 `knowledgePages` types, including `finding` and `goal`.
2. **Immediate:** Define the `goal` knowledge page type — frontmatter schema (targets, progress, deadline, owner, status).
3. **Before implementation:** Write formal schemas for `agentRuns`, `sessions`, `brainConfigs`, `teamMembers`, `pageVersions` — either in a dedicated `spec/data-model.md` or inline in the relevant spec files.
4. **Before implementation:** Clarify `brainConfigs` vs `agentDefinitions.instructions` boundary.
5. **Before implementation:** Standardize `findingType` enum casing.
6. **Consider:** Add `tier` field to `agentDefinitions` to distinguish system vs customer agents.
