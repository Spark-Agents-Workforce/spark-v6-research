# Knowledge Architecture Research

*Research compiled 2026-04-10*

---

## gbrain (Garry Tan)

**Repo:** github.com/garrytan/gbrain — 2,236 stars, TypeScript/Bun, MIT license, created April 5, 2026
**Stack:** PostgreSQL + pgvector, Claude Haiku (query expansion), OpenAI (embeddings), MCP server

### What It Is

A personal knowledge management system that turns a git repo of markdown files into a searchable, AI-agent-maintained knowledge base. Ships as CLI + TypeScript library + MCP server (30+ tools). Garry's production instance: 10,000+ markdown files, 13 years of calendar data, 3,000+ person pages, 280+ meeting transcripts.

### The Key Invention: Compiled Truth + Timeline

Every page has two zones separated by a horizontal rule:

- **Above the line — Compiled Truth:** A rewritable synthesis of current understanding. When new evidence arrives, the AI rewrites this section entirely. A reader who skips the timeline still gets complete context.
- **Below the line — Timeline:** An append-only, reverse-chronological evidence trail. Never edited, never deleted. Every claim in the compiled truth traces back to timeline entries.

This is an "intelligence assessment" pattern — you get both current synthesis AND full provenance.

### Architecture

**Three layers:**
1. **Brain Repo (Git):** Markdown files as source of truth, human-editable
2. **GBrain (Retrieval):** Postgres + pgvector indexing layer
3. **AI Agent:** Skills define how to use the brain (via MCP or library import)

**Database:** 10 tables — `pages` (full-text search via tsvector + GIN), `content_chunks` (1536-dim embeddings via HNSW cosine), `links` (directional cross-references), `timeline_entries`, `page_versions`, `raw_data` (JSON sidecar), `ingest_log`, and more.

**Search pipeline (hybrid):**
1. Query expansion via Claude Haiku — 2 alternative phrasings
2. Parallel vector (pgvector cosine) + keyword (websearch_to_tsquery with weighted tsvector)
3. RRF fusion: `score = sum(1 / (60 + rank_in_list))`
4. 4-layer dedup: best chunk per page → Jaccard similarity filter (0.85) → type distribution cap (60% max per type) → per-page chunk limit (max 2)

**Sync:** Pure functions parsing `git diff --name-status` — no file watcher. Triggered externally (CLI, cron, agent).

### Bidirectional Read/Write

**Reading protocol:** Before any external API call: `search` → `query` → `get` → external APIs only as fallback.

**Writing protocol:** After every interaction: detect entities → check brain state → rewrite compiled truth → append to timeline → create bidirectional links → re-index.

**Enrichment tiers:** Tier 1 (key contacts): 10-15 API calls. Tier 2 (notable): 3-5. Tier 3 (minor): 1-2.

### The Dream Cycle

A nightly cron job where the agent:
1. Scans the day's conversations for every mentioned entity
2. Creates missing pages, enriches thin ones
3. Fixes broken citations and source attributions
4. Consolidates cross-conversation patterns

> "During the day you move fast and capture signal opportunistically. At night the agent goes back methodically."

### What Spark Should Steal

1. **Compiled Truth + Timeline pattern** — best solution for AI-maintained knowledge with provenance
2. **Source attribution as iron law** — `[Source: {who}, {channel}, {date} {time} {tz}]` on every write
3. **Back-link iron law** — every entity mention creates a bidirectional link
4. **The Dream Cycle** — overnight autonomous enrichment turns passive capture into compounding knowledge
5. **Hybrid search with RRF fusion** — production-grade, well-engineered retrieval
6. **Stale content detection** — flags pages where `updated_at` predates latest timeline entries
7. **MECE directory structure with RESOLVER.md** — each dir has a README for disambiguation rules
8. **MCP-first integration** — 30+ tools exposed via stdio to any AI tool

---

## Karpathy's Thinking

### The LLM Wiki (April 2026)

Karpathy's most direct contribution — a tweet (12M+ views) followed by a GitHub gist (2,100+ stars in 12 hours).

**Core thesis:** Stop using LLMs as search engines over documents. Use them as tireless knowledge engineers who compile, cross-reference, and maintain a living wiki.

**Three-layer architecture:**
1. **Raw Sources (immutable):** Articles, papers, repos dropped into `raw/`. Obsidian Web Clipper converts web content to Markdown.
2. **The Wiki (mutable):** LLM-generated markdown — summaries, concept pages, entity pages, cross-referenced articles. The LLM owns this layer entirely.
3. **The Schema (configuration):** A `CLAUDE.md` specifying wiki structure, conventions, and workflows.

**Three core operations:**
- **Ingest:** LLM reads sources, extracts info, writes summaries, updates entity pages, flags contradictions, maintains cross-references across 10-15 related pages simultaneously
- **Query:** Users ask questions; LLM navigates the compiled index, synthesizes answers. Valuable analyses get filed back as new pages.
- **Lint:** Periodic health checks — contradictions, stale claims, orphan pages, missing cross-references, data gaps

**Navigation:** `index.md` (content catalog) + `log.md` (append-only chronological record of ingests/queries/maintenance).

**Results:** A single research topic grew to ~100 articles and 400,000 words without Karpathy writing a single word directly.

> "You never (or rarely) write the wiki yourself — the LLM writes and maintains all of it. You're in charge of sourcing, exploration, and asking the right questions."
> "Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase."

### Why Markdown Over RAG/Embeddings/Graphs

Karpathy explicitly rejects vector databases for mid-sized knowledge bases:
- Knowledge is compiled once and kept current, not re-derived on every query — compounding effect
- Avoids the "black box" problem of vector embeddings — every claim traceable to a specific `.md` file
- RAG fragments documents into arbitrary chunks that lose context
- Embedding models and graph databases are overengineering for most use cases
- At scale (~100+ sources), add lightweight local search (BM25/vector hybrid) rather than full infrastructure

### The "Idea File" Philosophy

> "In this era of LLM agents, there is less of a point/need of sharing the specific code/app, you just share the idea, then the other person's agent customizes & builds it for your specific needs."

Knowledge artifacts shift from implementations to conceptual descriptions that agents instantiate locally.

### Explicit > Implicit

Prefers explicit, inspectable memory artifacts over opaque "AI that allegedly gets better the more you use it":
1. **Explicit** — you can see what the AI "knows"
2. **Editable** — you can correct, remove, restructure
3. **Portable** — not locked into any provider
4. **Auditable** — every claim traces to sources

### Software 1.0 → 2.0 → 3.0

- 1.0: Traditional code
- 2.0: Neural network weights (2017)
- 3.0: Natural-language + LLM interfaces — "The hottest new programming language is English"

Knowledge was once in databases and code (1.0), then compressed into model weights (2.0), and now lives in structured natural language that LLMs maintain and reason over (3.0).

### AutoResearch

Autonomous system that fully closes the research loop — design experiments, edit training code, collect data, optimize hyperparameters, improve LLMs with no human in the loop. 630 lines of code, one GPU, one markdown prompt. 700 experiments in 2 days, 20 discovered optimizations.

This is knowledge *creation*, not just management — agents generating new knowledge through experimentation.

### How This Applies

1. **Markdown is the right substrate** — human-readable, LLM-readable, version-controllable, portable
2. **The "compiler" metaphor** — raw sources are "source code"; wiki is the "compiled executable"
3. **Three operations cover everything:** Ingest, Query, Lint
4. **The schema document is the actual product** — it transforms a generic LLM into a disciplined knowledge worker
5. **Start simple, add infrastructure at scale** — flat markdown + `index.md` until ~100 sources
6. **Knowledge creation > knowledge management** — agents should discover, not just organize

---

## Agentic Knowledge Base Patterns

### Format Wars: What's Winning

**Hybrid approaches dominate. No single format wins.**

| Format | Strengths | Best For |
|--------|-----------|----------|
| Vector embeddings | Semantic search, fuzzy matching | Finding similar content |
| Knowledge graphs | Multi-hop reasoning, relationship traversal | Entity relationships, compliance |
| Structured records (JSON/SQL) | Precise queries, ACID | Transactional data, configs |
| Markdown/wiki | Human+LLM readable, easy to produce | Documentation, procedures |

**The winning pattern: "triple store"** — vector embeddings for semantic search + knowledge graphs for relationships + hierarchical indexes for navigation. Production systems increasingly maintain all three simultaneously.

**Markdown improves RAG accuracy by 20-35%** compared to HTML or plain text. It's the de facto format for document-oriented knowledge.

**TOON (Token-Optimized Object Notation)** — emerged late 2025 for high-volume agent pipelines. Reduces costs 30-60% while improving parsing accuracy for tabular data.

### Knowledge Linting

This area is immature but accelerating:

**Freshness:** Time since expert verification; content beyond service window flagged as stale. Automated accuracy scores validate against established facts.

**Dedup:** Near-duplicate detection at indexing layer. Mem0's write-time approach: compare new facts against existing memories → ADD/UPDATE/DELETE/NOOP.

**Validation pipelines:** Linter-in-the-loop pattern (Factory.ai) — standards as lint rules wired into agent loops. Monitor: override frequency, false-negative rates, correction time, freshness.

**No dominant open-source "knowledge linter" tool exists yet.** This is a gap.

### Organization

**AI-assisted taxonomy with human oversight wins.** Prescribed core categories + AI-discovered additional structure from usage patterns (Zep/Graphiti's "prescribed vs. learned ontology").

### RAG Architecture (Current State)

1. **Naive RAG** — document retrieval → LLM. Small-scale only.
2. **Advanced RAG** — query optimization + hybrid retrieval (BM25 + vectors) + re-ranking. **This is the production default** — 15-30% recall improvement.
3. **Self-RAG** — model generates reflection tokens, decides when retrieval is needed.
4. **Corrective RAG (CRAG)** — relevance evaluation agent + query refinement agent.
5. **Agentic RAG** — autonomous agents in the pipeline with reflection, planning, tool use.
6. **GraphRAG** (Microsoft) — knowledge graph extraction + Leiden clustering + community summaries + embeddings. Global and local query modes.
7. **Long RAG** — sections/entire documents instead of chunks, preserving context.

**Production optimization:** Embedding caches cut p95 latency from 2.1s to 450ms.

### Agent Memory Frameworks

**Mem0** (formerly EmbedChain) — Vector DB + knowledge graph + KV store. Three scopes: user, session, agent. Automatic conflict resolution. 26% improvement over OpenAI baselines, 91% lower p95 latency.

**Zep/Graphiti** — Temporal knowledge graph that tracks how facts change over time. Higher accuracy (63.8% vs Mem0's 49.0% on LongMemEval). Slower due to async LLM calls.

**Letta (formerly MemGPT)** — OS-inspired three-tier: Core Memory (in-context/RAM) → Recall Memory (searchable history/disk cache) → Archival Memory (long-term/cold storage). Agent manages its own memory via function calls.

**Letta's provocative finding:** "Is a Filesystem All You Need?" — simple file-based storage with good retrieval can compete with sophisticated memory frameworks.

---

## Notable Systems

### Notion AI
- Block-based architecture — every piece of content is a modular, nestable block
- Relational databases with Relations and Rollups form an interconnected knowledge graph
- RAG: OpenAI embeddings → Turbopuffer vector DB, with Postgres → Kafka → Hudi → S3 data lake keeping embeddings fresh
- AI Agent 3.0 can work across hundreds of pages simultaneously for 20 minutes
- **Lesson:** Structured, relational data dramatically improves AI retrieval vs flat documents

### Mem.ai
- Dual-store: knowledge graph + vector database
- Auto-tagging with nested tags and AI-suggested categories
- Self-organizing Collections that auto-populate based on topic relevance
- "Zero-organization" philosophy — AI handles all organizational work
- **Lesson:** The burden of organization should shift entirely to AI. Self-organizing collections are compelling but can feel opaque.

### Granola
- AI notepad for meetings. $1.5B valuation (March 2026, $125M Series C)
- You write shorthand during meetings; AI enriches using full transcript
- AI text in gray (yours in black), hyperlinks to exact transcript timestamps
- MCP server + APIs — meeting knowledge flows into any AI tool
- **Lesson:** "Human notes as AI steering" — capture at moment of creation, let AI structure and enrich. MCP-first means becoming a knowledge *source* not a destination.

### YC Companies

**Nessie (YC F25) — "Perplexity for Your Mind"**
- Turns scattered AI chat history (ChatGPT, Claude, Gemini) into searchable personal knowledge base
- Auto-distills conversations into structured notes by topic
- "Shareable Brains" — send your "Product Strategy Brain" to a cofounder
- 300K+ AI conversations imported in 3 weeks
- **Insight:** Your AI conversations are already a massive knowledge base — they just need structure

**Hyperspell (YC F25) — "Memory Layer for AI Agents"**
- Infrastructure giving agents memory across Slack, Gmail, Notion, Drive
- Builds a "memory graph" by continuously indexing connected accounts
- Multi-tenant with per-user data isolation
- **Insight:** Agents need persistent, cross-tool organizational memory

### Other Notable Tools

**Tana** — $25M raised, 160K+ waitlist. Supertags modeled on OOP: tag as `#book` and it becomes a typed object with fields. Knowledge graph workspace where info flows based on types and relationships.

**Obsidian** — Plain Markdown on your device. MCP integration means agents can read/write your vault directly. Maximum AI interoperability through open formats.

**Reflect** — End-to-end encrypted, privacy-first notes.

### Research

**Mem0** published findings: hybrid vector + graph + KV architecture, 26% accuracy improvement, 91% lower latency, 90%+ token savings. AWS selected as exclusive memory provider for their Agent SDK.

**A-MEM (academic)** — Multi-level graph: base events → clustered supernodes → distilled insights/strategies.

**Martin Fowler's Feedback Flywheel** — what distinguishes a team that merely uses AI from one that *gets better with it* is whether they turn each interaction into a small improvement in shared artifacts.

---

## Recommendations for Spark v6

### Architecture

1. **Adopt the Compiled Truth + Timeline pattern** (gbrain). Every entity page has a rewritable synthesis zone and an immutable evidence ledger. This is the best solution for AI-maintained knowledge with provenance.

2. **Markdown as primary substrate, with typed frontmatter.** Both Karpathy and Garry Tan converge on markdown. Add YAML frontmatter with `type`, `aliases`, and custom fields per type (à la Tana's supertags). Human-readable, LLM-friendly, version-controllable knowledge with structure.

3. **Hybrid retrieval: BM25 + vector + RRF fusion.** The proven production default. gbrain's implementation (query expansion, parallel search, 4-layer dedup) is the reference implementation. You already have `@convex-dev/rag` for the vector side — add keyword search + RRF fusion.

4. **Three core operations: Ingest, Query, Lint.** Karpathy's framework covers everything. Ingest compiles raw sources into wiki. Query retrieves and synthesizes. Lint validates freshness, deduplicates, and flags contradictions.

### Knowledge Loop

5. **Dream Cycle for autonomous enrichment.** Overnight batch processing: create missing pages, enrich thin ones, fix broken links, consolidate patterns. Day = capture. Night = compile. You already have crons for scoring and synthesis — add a knowledge maintenance cron.

6. **Write-time deduplication** using Mem0's ADD/UPDATE/DELETE/NOOP pattern. Every new fact is compared against existing knowledge before storage.

7. **Source attribution as iron law.** Every write includes `[Source: who, channel, date time tz]`. Non-negotiable for trust and auditability.

### Integration

8. **MCP-first architecture.** Expose knowledge operations as MCP tools (like gbrain's 30+ tools). This makes Spark a knowledge source for any AI tool — Claude Code, Cursor, custom agents.

9. **Capture at moment of creation.** Don't ask users to log knowledge separately. Intercept from meetings (Granola pattern), AI conversations (Nessie pattern), and tool usage. Composio triggers already give you this for dev tools — extend to meetings and chat.

10. **Shareable knowledge units.** Package knowledge as queryable, shareable "brains" rather than static documents. An org's "Engineering Culture Brain" or "Architecture Decisions Brain" that any team member's agent can query.

### What NOT to Do

- **Don't start with a knowledge graph database.** Markdown + hybrid search scales well. Add graph when you actually need multi-hop relationship reasoning.
- **Don't build a black box.** Explicit, inspectable, editable knowledge > opaque "AI that gets smarter." Every piece of knowledge should be a file a human can read.
- **Don't require manual organization.** Self-organizing collections + prescribed core taxonomy + AI-discovered additional structure.
- **Don't try to be the destination.** Be the knowledge *source* via MCP/APIs. Let users query from their existing tools.

### The Convergence

gbrain, Karpathy's LLM Wiki, and the best agent memory systems all converge on the same architecture:

```
Raw signals → AI compilation → Structured markdown with provenance → Hybrid search → Agent consumption
     ↑                                                                                      |
     └──────────────────────── Knowledge creation loop ────────────────────────────────────┘
```

The difference between a note-taking app and a knowledge system is whether it compounds. The Dream Cycle + source attribution + back-linking + lint = compound interest for knowledge.
