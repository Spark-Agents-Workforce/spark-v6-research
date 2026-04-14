# Spark v6 Architecture

## Three Layers

```
┌─────────────────────────────────────────────┐
│              User (browser / iOS)            │
└────────────────────┬────────────────────────┘
                     │
              ┌──────▼──────┐
              │   Vercel     │  Next.js frontend
              │  + Clerk     │  Auth + org identity
              └──────┬──────┘
                     │
              ┌──────▼──────┐
              │   Convex     │  Database + real-time
              │              │  Spark agent runtime
              │              │  Crons (scoring, synthesis)
              │              │  Vector search + RAG
              └──┬───────┬──┘
                 │       │
    ┌────────────▼┐  ┌───▼──────────────┐
    │  Composio    │  │  Anthropic       │
    │              │  │                  │
    │  Triggers ──►│  │  Claude API      │
    │  from GitHub │  │  (chat, scoring, │
    │  Asana,Slack │  │   synthesis)     │
    │  Notion,etc  │  │                  │
    │              │  │  Managed Agents  │
    │  OAuth mgmt  │  │  (computational  │
    │              │  │   layer)         │
    └──────────────┘  └─────────────────┘
```

## Core Platforms (4 vendors)

| Platform | Role | Why |
|----------|------|-----|
| **Convex** | Database, real-time subscriptions, backend functions, crons, file storage, vector search, interactive agent runtime (`@convex-dev/agent`), RAG (`@convex-dev/rag`) | Real-time is the product. Data and agent live in the same process — direct DB access, no API bridge. Native vector search means no external vector DB. |
| **Anthropic (Claude)** | All intelligence. Chat agent via API (inside Convex). Scoring (parallel Opus calls). Synthesis (daily/weekly/monthly). Computational layer via Managed Agents (investigations, deep analysis). | One model provider for everything. Opus for quality, Sonnet for speed. Managed Agents = computational layer runtime without building our own. |
| **Composio** | Integration hub. Connects org tools (GitHub, Asana, Slack, Notion, etc.). Triggers push events in real-time. Manages OAuth + token refresh. Service account pattern — one admin connects org-wide accounts, Spark sees all team activity. | 1000+ integrations, zero custom code per app. Replaces all custom webhook handlers and cron pullers. |
| **Clerk** | User auth, org management, multi-tenant identity. JWT → orgId on every request. Org switcher. Invite flows. | Deep Convex integration. `orgQuery`/`orgMutation` is the multi-tenant security foundation. |

## Deployment & Ops

| Service | Role |
|---------|------|
| **Vercel** | Frontend hosting (Next.js). Auto-deploy from git. Edge network. |
| **Sentry** | Error tracking + session replay. |
| **PostHog** | Product analytics (optional). |

## Framework Layer

| Framework | Role |
|-----------|------|
| **Next.js 16** | Frontend (App Router) |
| **React 19** | UI |
| **`@convex-dev/agent`** | Agent framework on Convex (threads, streaming, tool execution) |
| **`@convex-dev/rag`** | RAG pipeline on Convex (chunking, embeddings, vector search, filtered retrieval) |
| **Tailwind + shadcn/ui** | Styling + component primitives |

## Product Modules (what we build)

| Module | What It Is |
|--------|------------|
| **Spark agent** | System prompt, tools, `runOneoffQuery` sandboxed execution, `scopedDb`, schema metadata |
| **Event normalization** | Composio trigger payload → unified `events` table. One ingestion endpoint. |
| **Scoring pipeline** | Event clustering → session detection → 4-dimension Opus scoring |
| **Synthesis engine** | Daily/weekly/monthly narrative generation |
| **Computational layer** | Investigations, belief models, hypothesis testing (runs on Claude Managed Agents) |
| **Widget system** | Chart, table, leaderboard, stat-card, timeline, etc. + dispatcher |
| **Chat UI** | Message rendering, streaming, sidebar history, greeting |
| **Knowledge system** | Wiki pages, ingestion, semantic search via `@convex-dev/rag`, synthesis |
| **Settings / onboarding** | Composio Connect Links (service account pattern), team management, org config |

## Key Architectural Decisions

1. **Service account pattern for integrations** — Admin adds one org-wide account per tool (GitHub org, Asana workspace, Slack workspace). Spark sees all team activity. Zero team member friction.

2. **Vector search stays in Convex** — Native vector indexes + `@convex-dev/rag`. No Pinecone/Weaviate/external vector DB.

3. **Interactive agent stays in Convex** — Direct DB access, subscription-based streaming. Not moving to Managed Agents. The data and the brain live in the same process.

4. **Computational layer runs on Claude Managed Agents** — Long-running investigations, deep analysis, web browsing. Reports findings back to Convex. This is the "thinking slow" system.

5. **Composio replaces custom ingestion code** — Deletes all custom webhook handlers and cron pullers. Real-time triggers instead of 30-min polling.

6. **Single `events` table** — Merges old `events` + `signals`. Composio triggers normalize into one schema. Scoring pipeline runs on all events uniformly.

7. **Single message storage** — `@convex-dev/agent` manages all threads/messages. No legacy chat tables.

8. **17-table schema** — Down from 31. See [`v5-schema-audit.md`](./v5-schema-audit.md) for the full proposal.

## What's Different from v5

| Dimension | v5 | v6 |
|-----------|-----|-----|
| Signal ingestion | Custom GitHub webhook + Asana/Slack cron pullers | Composio triggers (all tools, real-time) |
| Integration onboarding | Manual webhook config by admin | One-click OAuth via Composio Connect Links |
| Deep analysis | Not built | Claude Managed Agents |
| Knowledge search | Text-based | Semantic via `@convex-dev/rag` + vector search |
| Message storage | 2 disconnected systems | 1 (`@convex-dev/agent`) |
| Schema | 31 tables | 17 tables |
| Dead code | ~35% | 0% |
| Codebase size | ~49K lines | Target: much less |
