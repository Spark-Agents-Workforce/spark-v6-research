# v5 Schema Audit

Extracted from the parallel investigation (April 10, 2026). The schema agent traced every table's usage across the full codebase.

## Table Usage Matrix

| Table | Queries/Mutations | Crons | HTTP | Frontend | Status |
|-------|-------------------|-------|------|----------|--------|
| **orgs** | orgs, seedOrg, synthesis, dashboard, many others | Yes | Yes | Yes | **ACTIVE** |
| **orgConfigs** | orgConfigs, addScoresFeature | No | Indirect | Indirect | **ACTIVE** |
| **events** | events, sessionsModel, dashboard, synthesis, agents/queryAction | Yes | Yes | Yes | **ACTIVE** |
| **syntheses** | synthesis, synthesisModel, dashboard | Yes | Yes | Yes | **ACTIVE** |
| **goals** | goalsModel, dashboard, workGraph, seedGoals, sessionsModel | Indirect | Yes | Yes | **ACTIVE** |
| **sessions** | sessions, sessionsModel, dashboard, activity, scoreboard, codeGodEval, agents/spark | Yes | Yes | Yes | **ACTIVE** |
| **scoringFeedback** | sessionsModel (throws immediately) | No | No | No | **DEAD** |
| **codeGodFeatures** | codeGodEvalModel, codeGod, dashboard, status | Yes | No | No | **ACTIVE** (but reader has 0 callers) |
| **brainConfig** | brainConfigModel, brainConfigSeed, agents/chat, agents/spark | Yes | Indirect | No | **ACTIVE** |
| **teamMembers** | sessionsModel, dashboard, synthesisModel, scoreboard | Yes | Yes | Yes | **ACTIVE** |
| **briefingThreads** | intelligence/briefing | Yes | No | No | **ACTIVE** |
| **signals** | signalsModel, signals, dashboard | Yes | No | Yes | **ACTIVE** |
| **taps** | tapModel, tapGeneration, dashboard | Yes | No | Yes | **ACTIVE** |
| **autoresearchTracks** | autoresearchModel only | No | No | No | **DEAD** |
| **autoresearchResults** | autoresearchModel only | No | No | No | **DEAD** |
| **autoresearchIdeas** | autoresearchIdeasModel only | No | No | No | **DEAD** |
| **brainScores** | brainScoresModel, rescoreV2, brainScoresBackfill | No | No | No | **ACTIVE** |
| **chats** | chatChats, chatMessages, chatVotes, chatStreams | No | No | Yes | **ACTIVE** (legacy) |
| **messages** | chatMessages, chatChats | No | No | Yes | **ACTIVE** (legacy) |
| **votes** | chatVotes, chatChats, chatMessages | No | No | Yes | **ACTIVE** (legacy) |
| **documents** | chatDocuments | No | No | Yes | **ACTIVE** (legacy) |
| **suggestions** | chatSuggestions, chatDocuments | No | No | Yes | **ACTIVE** (legacy) |
| **streams** | chatStreams, chatChats | No | No | Yes | **ACTIVE** (legacy) |
| **knowledgeBases** | knowledge/* | Yes | No | Yes | **ACTIVE** |
| **sources** | knowledge/* | Yes | No | Yes | **ACTIVE** |
| **sourceChunks** | knowledge/* | Yes | No | No | **ACTIVE** |
| **pages** | knowledge/* | Yes | No | Yes | **ACTIVE** |
| **pageVersions** | knowledge/* | Yes | No | No | **ACTIVE** |
| **references** | knowledge/* | Yes | No | No | **ACTIVE** |
| **sourceAttributions** | knowledge/* | Yes | No | No | **ACTIVE** |
| **ingestJobs** | knowledge/* | Yes | No | Yes | **ACTIVE** |

## Critical Finding: Dual Message Storage

Two parallel conversation storage systems, completely disconnected:

### System 1: V4 Chat Tables (Vercel fork legacy)
- `chats`, `messages`, `votes`, `documents`, `suggestions`, `streams` — 6 tables
- Used by frontend chat UI via `lib/db/queries.ts`
- Vercel ai-chatbot template pattern with external IDs, cascade deletes, full CRUD

### System 2: `@convex-dev/agent` Component
- Manages own `threads` and `messages` internally
- Used by `agents/mutations.ts`, `agents/queries.ts`, HTTP chat endpoint
- The actual chat engine

**Problem:** Frontend reads from System 1 for sidebar history. Agent writes to System 2. They don't see each other.

**v6 Decision:** Consolidate onto `@convex-dev/agent` threads/messages. Drop the 6 legacy tables.

## Merge: events + signals → events

| Field | events | signals | Merged |
|-------|--------|---------|--------|
| orgId | ✅ | ✅ | ✅ |
| actor | ✅ | ✅ | ✅ |
| timestamp | ✅ | ✅ | ✅ |
| type | ✅ | ✅ | ✅ |
| source | ✅ (optional) | ✅ | ✅ (required — "github", "asana", "slack", etc.) |
| title | ✅ | ✅ | ✅ |
| payload | ✅ | ✅ | ✅ |

Both have org-scoped time-range indexes. Difference is origin (webhook vs cron pull). In v6 with Composio, both arrive as trigger events — no reason for separate tables.

## sessions Table Bloat

~40 fields, most optional. Carries scoring output, automation analysis, dependency graph, knowledge metadata inline.

**v6 Proposal:** Decompose into:
- `sessions` (~15 core fields: orgId, actor, repo, startTime, endTime, eventCount, status)
- `sessionScores` (output, importance, quality, shippingCertainty, impactPoints, outcome, workType, confidence, summary, reasoning, scorerVersion)
- `sessionAnalysis` (automationPotential, automationBlockers, repeatPattern, skills, complexity)

## v6 Minimal Schema (17 tables)

| Table | Purpose | Replaces |
|-------|---------|----------|
| orgs | Multi-tenancy + config | orgs + orgConfigs |
| teamMembers | GitHub login → display name | teamMembers |
| events | All work signals | events + signals |
| sessions | Clustered work sessions (core) | sessions (slimmed) |
| sessionScores | Scoring results | Extracted from sessions + brainScores |
| goals | Team goals and tracking | goals |
| syntheses | AI periodic summaries | syntheses |
| brainConfig | AI prompts/personalities | brainConfig |
| knowledgeBases | KB metadata | knowledgeBases |
| sources | Ingested content sources | sources |
| sourceChunks | Chunked content for search | sourceChunks |
| pages | Wiki pages | pages |
| pageVersions | Page revisions | pageVersions |
| references | Page-to-page links | references |
| sourceAttributions | Source provenance | sourceAttributions |
| ingestJobs | Knowledge pipeline state | ingestJobs |
| *(agent-managed)* | Threads + messages | chats/messages/streams/briefingThreads |

**Dropped:** scoringFeedback, autoresearch* (3), votes, documents, suggestions, streams, codeGodFeatures, taps, chats, messages, briefingThreads

## Unused Indexes

| Table | Index | Notes |
|-------|-------|-------|
| brainScores | `by_org_brain` | Never used in any `.withIndex()` call |
| streams | `by_stream_id` | Never queried |
