# Refactor Investigation — April 10, 2026

4 Claude Code agents ran parallel investigations across the full codebase (~49K lines).

## The Headline

**~35% of the codebase is dead, one-time, or vestigial.**

| Category | Lines | % of Total |
|----------|-------|-----------|
| Active product code | ~32,500 | 65% |
| Dead / inactive code | ~11,400 | 23% |
| One-time migration scripts | ~4,900 | 10% |
| Ambiguous / needs verification | ~1,100 | 2% |
| **Total** | **~49,000** | |

---

## Phase 1: Safe Deletions (~16,300 lines, high confidence)

### Frontend Dead Code (~2,844 lines)

| File/Area | Lines | Why it's dead |
|-----------|-------|---------------|
| ~~Artifact system~~ | ~~1,411~~ | ~~Originally flagged as dead.~~ **REVISED: Port to v6 and wire to knowledge page editing. Text/code editing + versioning are needed for the knowledge base. Drop sheet + image editing only.** |
| `lib/ai/tools/` (create-document, edit-document, update-document, request-suggestions, get-weather) | 467 | Not in Spark's tool registry. Never called. |
| `lib/artifacts/server.ts` | 100 | Only called by dead artifact tool handlers |
| `app/(chat)/api/document/route.ts` | 161 | Only called by dead document components |
| `components/chat/weather.tsx` | 435 | Zero imports across entire codebase |
| `message.tsx` dead tool render blocks (createDocument, updateDocument, editDocument, requestSuggestions) | ~106 | Tools the agent never calls |
| `lib/ai/entitlements.ts` | 7 | Zero callers |
| `lib/editor/react-renderer.tsx` | 13 | Not imported anywhere |
| `components/ui/popover.tsx`, `label.tsx` | 64 | Zero imports |
| 4 unused icons (BoxIcon, DeltaIcon, RouteIcon, MenuIcon) | ~80 | Zero imports |

### Backend Dead Code (~8,032 lines)

| File/Area | Lines | Why it's dead |
|-----------|-------|---------------|
| `convex/rewriteHSDataModel.ts` | 1,803 | One-time H&S migration. Already ran. No callers. |
| `convex/rewriteHSData.ts` | 1,614 | Same. |
| `convex/cloneData.ts` | 634 | Zero references anywhere. |
| `convex/backfill.ts` | 360 | Zero references. One-time event backfill. |
| `convex/brainScoresBackfill.ts` | 211 | Zero external references. |
| `convex/scoreAnalytics.ts` | 365 | 6 exported queries, all with zero callers. Superseded by V3 scoring. |
| `convex/codeGod.ts` | 118 | `codeGodLeaderboard` — zero callers. UI never built. |
| `convex/workGraph.ts` | 73 | `workGraphData` — zero callers. |
| `convex/seedOrg.ts` | 58 | One-shot seed, zero callers. |
| `convex/knowledgeSeed.ts` | 405 | One-shot seed, zero callers. |
| `convex/rescoreRunner.ts` | 11 | CLI-only, zero active callers. |
| `convex/chatStreams.ts` | 49 | Only wrappers exist. Stream route returns 204. |
| `convex/chatVotes.ts` | 59 | Only wrappers exist. UI hardcodes `votes: undefined`. |
| `convex/autoresearchModel.ts` | 226 | No cron, no frontend, no backend callers. Only standalone shell scripts. |
| `convex/autoresearchIdeasModel.ts` | 106 | Same. |
| 33 dead functions in `dashboard.ts` | ~1,900 est. | 33 of 41 exports have zero callers. Only 8 are live. |

### Dead Schema Tables (4 confirmed dead)

| Table | Evidence |
|-------|----------|
| `scoringFeedback` | `correctScores` throws "temporarily disabled during V3 migration". No callers. |
| `autoresearchTracks` | Only in autoresearchModel.ts. No cron, no imports, no callers anywhere. |
| `autoresearchResults` | Same. |
| `autoresearchIdeas` | Same. |

### Vestigial Tables (part of dual-storage problem — see Schema section)

| Table | Evidence |
|-------|----------|
| `chats` | Legacy Vercel chatbot storage. Agent system uses its own threads. |
| `messages` | Same — duplicates agent component's internal message storage. |
| `votes` | UI hardcodes `votes: undefined`. chatVotes.ts has zero external callers. |
| `suggestions` | Only written by dead request-suggestions tool. |
| `streams` | chatStreams.ts has zero external callers. Route returns 204. |
| `documents` | Only used by dead artifact system. |

### Cron to Kill

| Cron | Schedule | Why |
|------|----------|-----|
| `evaluate code god features` | Every 15 min | Writes to `codeGodFeatures` table but `codeGodLeaderboard` (the reader) has zero callers. UI was never built. Running every 15 min for nothing. |

---

## Phase 2: Medium-Confidence Removals (~1,100 lines, needs verification)

| Area | Lines | Risk |
|------|-------|------|
| `data-stream-handler.tsx` + `DataStreamProvider` | ~132 | Processes artifact stream deltas. If artifacts go, only remaining purpose is chat title updates via SWR. May overlap with Convex subscriptions. |
| `lib/db/queries.ts` — document/suggestion functions | ~150 | Only callers are dead artifact tools and dead API route. |
| `lib/db/queries.ts` — chat/message/vote functions | ~200 | May be called dynamically — check sidebar-history. |
| `lib/ai/prompts.ts` artifact portions | ~80 | Dead if artifacts are dead. |
| `lib/editor/` (config, functions, suggestions) | ~196 | Editor infra for artifact text editor. Dead if artifacts go. |
| `convex/chatSuggestions.ts` | 40 | Needs verification of callers. |
| Dead individual functions across active model files | ~332 | personScoreDataInternal, loadBrainContextPublic, getByVersionHash, listRecent, listWithStats, getAllUnscoredSessions, getRecentCorrections, recentBySource, recentInternal, activeTapsInternal |

---

## Phase 3: Consolidation Opportunities

### `dashboard.ts` → slim down
2,391 lines, only ~300 active (8 of 41 functions). Extract the 8 live functions to a focused file, delete the rest.

### `prompt-input.tsx` + `multimodal-input.tsx` → 1,966 lines for one input
prompt-input is a composable library, multimodal-input consumes it. Only one consumer. Consider whether the abstraction layer pays for itself.

### `icons.tsx` → 1,213 lines, 57 of 61 used
93% utilization. Low priority but could switch to individual file imports.

### `hooks/use-active-chat.tsx` → 540 lines, 4 concerns
Thread lifecycle, message I/O, generation control, state derivation. `votes`, `addToolApprovalResponse` are dead. Could split into focused hooks.

### `components/chat/message.tsx` → 657 lines
~110 lines of dead artifact tool render blocks. After cleanup, review remaining structure.

### `convex/sessions.ts` → 1,274 lines
Dense but 100% active. 16 exports, 0 dead. Optional: extract clustering helpers.

### Chat storage tables (`chats`, `messages`, `documents`)
The `@convex-dev/agent` component manages its own threads/messages internally. The `chats`/`messages` tables are legacy from the Vercel fork's database schema. They may overlap with the agent's own storage. Verify whether sidebar-history still reads from the legacy tables or has been migrated to agent threads.

---

## Architecture Summary

### What the product actually is (6 code paths):
1. **Chat** — user types → Spark agent → `runOneoffQuery` / knowledge tools → widget renders
2. **Ingestion** — GitHub webhook → event storage → enrichment
3. **Scoring** — cron → cluster events into sessions → score with Opus
4. **Synthesis** — cron → generate daily/weekly/monthly narrative summaries
5. **Signals** — cron → pull Asana + Slack data
6. **Knowledge** — wiki pages with CRUD + search + synthesis

### What the codebase also contains (but shouldn't):
- Full artifact editing system from Vercel ai-chatbot (documents, versioning, code/text/sheet/image editors)
- Weather widget
- Voting system
- Suggestions system
- 4,900 lines of one-time migration scripts
- Score analytics dashboard that was never wired to UI
- Code God leaderboard that was never wired to UI
- Work graph that was never wired to UI
- Autoresearch system that runs from shell scripts only

---

## Recommended Refactor Sequence

**Week 1: Delete dead code (zero risk to product)**
1. Delete one-time migration scripts (4,900 lines)
2. Delete artifact system + transitive deps (2,650 lines)
3. Delete weather, dead tools, dead icons, dead UI primitives (~600 lines)
4. Delete dead dashboard.ts functions (1,900 lines)
5. Delete scoreAnalytics, codeGod, workGraph, seedOrg, knowledgeSeed, autoresearch (1,350 lines)
6. Kill codeGodEval cron
7. Clean dead render blocks from message.tsx (110 lines)
→ **~11,500 lines removed. Codebase: ~37,500 lines.**

**Week 2: Verify and remove medium-confidence dead code**
1. Verify data-stream-handler purpose
2. Verify lib/db/queries.ts chat functions (sidebar-history dependency)
3. Remove verified dead code (~1,100 lines)
4. Clean dead tables from schema (requires Convex migration)
→ **Codebase: ~36,400 lines.**

**Week 3: Consolidation**
1. Extract 8 live dashboard.ts functions to focused file
2. Clean use-active-chat.tsx (remove dead stubs, consider splitting)
3. Evaluate prompt-input.tsx abstraction layer
→ **Codebase: ~35,000 lines, cleaner architecture.**

---

---

## Schema Deep Dive (from schema investigation agent)

### Table Census: 31 tables, 4 dead, 17 would suffice

Full table-by-table usage matrix traced. 27 tables are actively referenced. 4 are completely dead (scoringFeedback, autoresearchTracks/Results/Ideas).

### Critical Finding: Dual Message Storage

There are **two parallel conversation storage systems** that are completely disconnected:

1. **V4 Chat Tables** (`chats`, `messages`, `votes`, `documents`, `suggestions`, `streams`) — 6 tables. Used by the frontend chat UI via `lib/db/queries.ts`. This is the Vercel ai-chatbot template pattern.

2. **`@convex-dev/agent` Component** — manages its own `threads` and `messages` internally (via `components.agent.threads.*` and `components.agent.messages.*`). Used by agents/mutations.ts, agents/queries.ts, the HTTP chat endpoint.

A conversation in one system doesn't appear in the other. The frontend reads from V4 tables for sidebar history, but the agent writes to its own component tables. This is the biggest structural debt in the codebase.

**Recommendation:** Consolidate onto `@convex-dev/agent` threads/messages. The agent component already handles thread management, message storage, and streaming.

### Merge Opportunity: `events` + `signals`

Both store org-scoped, timestamped work activity with similar shapes. `events` = GitHub webhooks, `signals` = Asana/Slack/Notion cron pulls. Could merge into one table with a `source` discriminator. Would let the scoring pipeline score all work signals uniformly.

### `sessions` Table Bloat

~40 fields, most optional. Carries full scoring output, automation analysis, dependency graph, and knowledge metadata all inline. Could decompose into `sessions` (~15 core fields) + `sessionScores` + `sessionAnalysis`.

### Minimal Schema (if redesigned from scratch)

17 tables down from 31:
- **Keep as-is:** orgs, teamMembers, goals, syntheses, brainConfig, knowledgeBases, sources, sourceChunks, pages, pageVersions, references, sourceAttributions, ingestJobs
- **Merge:** events + signals → events (with source discriminator)
- **Decompose:** sessions → sessions + sessionScores
- **Replace:** chats/messages/streams/briefingThreads → agent-managed threads
- **Merge:** orgConfigs → orgs
- **Drop:** scoringFeedback, autoresearch*, votes, documents, suggestions, streams, codeGodFeatures (fold into sessionScores), taps (fold into agent content)

### Unused Indexes

| Table | Index | Notes |
|-------|-------|-------|
| brainScores | `by_org_brain` | Never appears in any `.withIndex()` call |
| streams | `by_stream_id` | Never queried |

---

## For the "Where We're Going" Conversation

The refactor gets us from ~49K → ~35K lines. But the real question is whether the remaining 35K is the right foundation for the computational layer. Key tensions:

1. **The Vercel ai-chatbot shell** — we've deleted its guts (artifacts, documents, voting) but we're still wearing its skeleton (layout patterns, route structure, component naming). Is this the right skeleton for what Spark becomes?

2. **Chat-first vs. ambient** — the computational layer's highest-value mode is noticing things without being asked. The current architecture is 100% request-response. Where does the proactive surface live?

3. **Single-tool architecture** — `runOneoffQuery` is powerful but everything flows through one tool. As the agent gets smarter (beliefs, investigations, autonomous monitoring), does it need more structured tool types?

4. **Schema for beliefs** — the current schema stores events, sessions, scores, syntheses. The computational layer needs to store beliefs, hypotheses, investigation threads, confidence scores. That's a different data model.

These are product architecture questions, not code hygiene questions. The cleanup gets the house in order so we can have that conversation clearly.

---

## Rebuilt Stack — The Platform

### Core Platforms (4 vendors)

| Platform | Role | Why |
|----------|------|-----|
| **Convex** | Database, real-time subscriptions, backend functions, crons, file storage, vector search, interactive agent runtime (`@convex-dev/agent`), RAG (`@convex-dev/rag`) | Real-time is the product. Data and agent live in the same process — direct DB access, no API bridge. Native vector search means no external vector DB. |
| **Anthropic (Claude)** | All intelligence. Chat agent via API (inside Convex). Scoring (parallel Opus calls). Synthesis (daily/weekly/monthly). Computational layer via Managed Agents (investigations, deep analysis). | One model provider for everything. Opus for quality, Sonnet for speed. Managed Agents = computational layer runtime without building our own. |
| **Composio** | Integration hub. Connects org tools (GitHub, Asana, Slack, Notion, etc.). Triggers push events in real-time. Manages OAuth + token refresh. **Service account pattern** — one admin connects org-wide accounts, Spark sees all team activity. | 1000+ integrations, zero custom code per app. Replaces all custom webhook handlers and cron pullers. |
| **Clerk** | User auth, org management, multi-tenant identity. JWT → orgId on every request. Org switcher. Invite flows. | Deep Convex integration. `orgQuery`/`orgMutation` is the multi-tenant security foundation. |

### Deployment & Ops

| Service | Role |
|---------|------|
| **Vercel** | Frontend hosting (Next.js). Auto-deploy from git. Edge network. |
| **Sentry** | Error tracking + session replay. |
| **PostHog** | Product analytics (via Vercel rewrites). Optional/lightweight. |

### Framework Layer

| Framework | Role |
|-----------|------|
| **Next.js 16** | Frontend (App Router) |
| **React 19** | UI |
| **`@convex-dev/agent`** | Agent framework on Convex (threads, streaming, tool execution) |
| **`@convex-dev/rag`** | RAG pipeline on Convex (chunking, embeddings, vector search, filtered retrieval) |
| **Tailwind + shadcn/ui** | Styling + component primitives |

### What We Build (product code)

| Module | What It Is |
|--------|------------|
| Spark agent | System prompt, tools, `runOneoffQuery` sandboxed execution, `scopedDb`, schema metadata |
| Event normalization | Composio trigger payload → unified `events` table. One ingestion endpoint. |
| Scoring pipeline | Event clustering → session detection → 4-dimension Opus scoring |
| Synthesis engine | Daily/weekly/monthly narrative generation |
| Computational layer | Investigations, belief models, hypothesis testing (runs on Claude Managed Agents) |
| Widget system | 11 widget types (chart, table, leaderboard, etc.) + dispatcher |
| Chat UI | Message rendering, streaming, sidebar history, greeting |
| Knowledge system | Wiki pages, ingestion, semantic search via `@convex-dev/rag`, synthesis |
| Settings / onboarding | Composio Connect Links (service account pattern), team management, org config |

### Key Architectural Decisions

- **Service account pattern for integrations** — admin adds one org-wide account per tool (GitHub org, Asana workspace, Slack workspace). Spark sees all team activity. Zero team member friction.
- **Vector search stays in Convex** — native vector indexes + `@convex-dev/rag`. No Pinecone/Weaviate/external vector DB.
- **Interactive agent stays in Convex** — direct DB access, subscription-based streaming. Not moving to Managed Agents.
- **Computational layer runs on Claude Managed Agents** — long-running investigations, deep analysis, web browsing. Reports findings back to Convex.
- **Composio replaces custom ingestion code** — deletes `github.ts`, `signals.ts`, and 2 polling crons. Real-time triggers instead of 30-min polling.
- **Single `events` table** — merges old `events` + `signals`. Composio triggers normalize into one schema. Scoring pipeline runs on all events uniformly.
