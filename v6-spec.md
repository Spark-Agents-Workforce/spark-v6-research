# Spark v6 — Product Spec

*Everything in concert. Vision → product → knowledge architecture → UX → API → data model → scoring → migration → GTM.*

---

## Vision

**Intelligence That Compounds.** Your business emits intelligence constantly. Spark captures it, structures the *how* into knowledge, enriches it with AI, and puts a computer on top. Every piece of work makes it more valuable.

**Buyer:** Leaders who can't afford processing time. Spark compresses finding → processing → absorbing → deciding into a single interaction.

**Four stages:** Sense → Think → Reflect → Act.

---

## Product: What v6 Does on Day 1

### The MVP loop

1. **Admin connects tools** (3 clicks in settings via Composio Connect Links)
   - GitHub org, Slack workspace, Asana workspace — or whatever the team uses
   - Service account pattern: one connection sees all team activity

2. **Signals flow in automatically** (Sense)
   - Every commit, PR, message, task update, ticket — captured in real-time
   - Team members do nothing. Zero adoption friction.

3. **Spark extracts knowledge** (Think)
   - Each signal scored AND knowledge extracted
   - "Kevin merged auth PR with feature flags" → pattern stored in knowledge base
   - "Slack thread decided on REST over GraphQL" → decision stored with reasoning + participants
   - Daily synthesis compresses the day into durable knowledge
   - Weekly synthesis builds on daily. Monthly on weekly.

4. **Spark questions its own knowledge** (Reflect)
   - Background investigations run when anomalies detected
   - "Kevin hasn't committed in 3 days" → investigate → report findings
   - "Sprint goal was X but no related PRs merged" → flag contradiction
   - Stale knowledge detected and marked for review

5. **Everyone draws from it** (Act)
   - **Chat:** Ask Spark anything → answer grounded in org knowledge with citations
   - **Agents:** External agents query Spark via MCP/API
   - **Widgets:** Charts, leaderboards, timelines generated from the knowledge base
   - **Proactive:** Spark surfaces important findings without being asked

### Document Editing (ported from v5 artifact system)

Spark writes first drafts. Humans refine them. The editor is how humans participate in knowledge creation.

- **Knowledge page editor** — Spark extracts a pattern or decision, user refines it
- **Report editor** — Spark generates a board summary, exec edits before sharing
- **Doc generation** — "Write me a design doc based on what you know about auth" → Spark drafts → user edits → saves as knowledge
- **Versioning + diff** — see what Spark wrote vs what the human changed. Provenance for AI vs human contributions.
- **Code blocks** — knowledge pages can include code snippets, runbooks, API docs (CodeMirror)

The v5 artifact system (~2,650 lines) was dead because it was never wired to Spark's tools. In v6 we port the text/code editing + versioning and wire it to knowledge page tools. Sheet and image editing are dropped.

### What's NOT in v6 MVP
- Action stage (Spark taking action on your behalf — parked, trust not earned yet)
- Custom scoring rubrics per domain (engineering-focused first)
- White-label / embed (future)
- Mobile-native features beyond WebView shell

---

## Information Architecture: The Knowledge Base

### Three types of knowledge

| Type | What it is | Example | How it's created |
|------|-----------|---------|-----------------|
| **Facts** | Discrete, timestamped truths | "Kevin merged PR #421 on April 8" | Automatically from signals |
| **Patterns** | Recurring behaviors and approaches | "Kevin uses feature flags for migrations" | Extracted by Think stage from repeated facts |
| **Decisions** | Choices made with reasoning | "Team chose REST over GraphQL because of client compatibility" | Extracted from conversations + PRs + docs |

### Knowledge pages

Each piece of knowledge is a **page** in the knowledge base:
- Has a type (fact, pattern, decision)
- Has provenance (which signals produced it, when, confidence)
- Has cross-references (people, projects, other pages)
- Has a freshness score (when last confirmed, when it might be stale)
- Is searchable by meaning (semantic search via `@convex-dev/rag`)

### Entity profiles

Living documents that accumulate knowledge about key entities:

**People profiles:**
- Velocity norms (what's normal for this person)
- Work patterns (when they ship, how they break down work)
- Skill areas (what they've touched, depth vs breadth)
- Collaboration graph (who they work with, review patterns)
- Current state (what they're working on, any anomalies)

**Project profiles:**
- Health (momentum, blockers, risks)
- Decision history (what was decided and why)
- Pattern library (how this project gets built)
- Team (who's involved, roles)

**Org profile:**
- Norms (velocity, quality bar, communication patterns)
- Active goals and progress
- Cross-team dependencies
- Cultural patterns (how decisions get made, how conflicts resolve)

### How structure emerges

Knowledge starts unstructured (raw signals). The Think stage structures it into typed pages. The Reflect stage cross-references, challenges, and connects. Over time, entity profiles become rich and interconnected.

The system doesn't require anyone to define a taxonomy upfront. Structure emerges from the signals.

---

## UX: Screens and Surfaces

### Still chat-first

Chat is the primary surface. It's how execs interact — they ask, Spark answers. But the chat is now backed by a real knowledge base, not just database queries.

### Core screens

| Screen | What it does |
|--------|-------------|
| **Chat** | Ask anything. Answers with citations from knowledge base. Widgets rendered inline. |
| **Knowledge** | Browse the knowledge base. Pages organized by entity, type, recency. Search by meaning. |
| **Activity** | Real-time signal feed. What's happening now across all connected tools. |
| **Settings** | Connect tools (Composio). Manage team. Org config. |

### Chat interactions

| User intent | What Spark does |
|------------|----------------|
| "How is Kevin doing this week?" | Pulls Kevin's profile, recent signals, any anomalies. Answers with evidence. |
| "What was the decision on API versioning?" | Searches decisions. Returns the page with reasoning, participants, date, provenance. |
| "Compare Dominic and Kevin's shipping patterns" | Pulls both profiles, generates comparison with charts. |
| "What should I worry about?" | Pulls all active anomalies, stale knowledge, contradictions. Prioritizes by severity. |
| "Write a summary for the board" | Synthesizes across all knowledge into narrative. Cites evidence. |

### Reflect surface

How does the user SEE Reflect working?

**Option A: Silent + on-demand.** Reflect runs in background. User sees results only when they ask ("What should I worry about?") or when Spark proactively surfaces high-severity findings.

**Option B: Investigation feed.** A visible stream of "Spark investigated X and found Y." Like a research assistant's notebook.

**Option C: Knowledge page annotations.** Reflect adds notes to existing pages: "⚠️ This contradicts [other page]" or "🕐 Stale — not confirmed since March."

**Recommendation:** Start with A + C. Silent background + annotations on knowledge pages. Add B later if users want to see the work.

### Proactive surface

When does Spark speak up unprompted?

- **High severity anomalies** — someone's velocity dropped to zero, a sprint goal has no activity
- **Contradictions** — a new decision contradicts an existing one
- **Stale critical knowledge** — something important hasn't been confirmed in a while

Delivery: notification in-app (and eventually push/email). Progressive trust — starts conservative, earns the right to interrupt more.

---

## API: How Agents and External Systems Query Spark

### MCP Server (primary)

Spark exposes an MCP server that any agent can connect to:

```
Tools available:
  - spark_search(query) → semantic search across knowledge base
  - spark_entity(type, name) → get entity profile (person, project, org)
  - spark_decisions(topic?) → list decisions, optionally filtered by topic
  - spark_patterns(person?, project?) → list patterns
  - spark_anomalies(active?) → list current anomalies
  - spark_ask(question) → free-form question, returns synthesized answer
```

This is how "point agents at it" works. Claude Code asks Spark about API conventions. A sprint planning agent asks about team velocity. A new hire's onboarding agent asks about project context.

### REST API (secondary)

For integrations that don't speak MCP:

```
GET  /api/v1/knowledge/search?q=...
GET  /api/v1/entities/:type/:name
GET  /api/v1/decisions
GET  /api/v1/anomalies
POST /api/v1/ask
```

Authenticated via org API key. Org-scoped.

### Webhook out (future)

Push notifications when Spark detects something important:
```
POST to customer URL:
  { type: "anomaly", severity: "high", entity: "kevin", summary: "..." }
```

---

## Data Model: The 17+4 Tables

### Core (from v5 audit, refined)

| Table | Purpose |
|-------|---------|
| `orgs` | Multi-tenancy + config (merged orgConfigs) |
| `teamMembers` | People in the org (GitHub login, display name, etc.) |
| `events` | All signals from all sources (merged events + signals) |
| `sessions` | Clustered work sessions (core fields only) |
| `sessionScores` | Scoring results per session (extracted from old sessions bloat) |
| ~~`goals`~~ | ~~Team goals and tracking~~ — **Merged into `knowledgePages` (type: `"goal"`).** Goals are user-created lenses for viewing org activity, momentum, and focus. Structured frontmatter on knowledge pages, not a separate table. |
| `syntheses` | Periodic narrative summaries (daily/weekly/monthly) |
| `brainConfig` | AI prompts and personalities |

### Knowledge (evolved from v5 knowledge system)

| Table | Purpose |
|-------|---------|
| `knowledgePages` | All knowledge: facts, patterns, decisions. Typed, cross-referenced, scored for freshness. |
| `pageVersions` | Revision history for knowledge pages |
| `entityProfiles` | Living profiles for people, projects, org. Accumulated knowledge. |
| `sources` | Ingested content sources |
| `sourceChunks` | Chunked content for vector search |
| `references` | Page-to-page cross-references |
| `sourceAttributions` | Provenance: which signals produced which knowledge |
| `ingestJobs` | Knowledge pipeline state |

### Computational layer (new in v6)

| Table | Purpose |
|-------|---------|
| `anomalies` | Detected anomalies (type, severity, entity, evidence, status) |
| `investigations` | Managed Agent investigation sessions (trigger, findings, evidence, conclusions) |
| `beliefs` | Confidence-scored beliefs about entities (velocity norms, patterns, health) |
| `hypotheses` | Active hypotheses being tested ("Kevin is blocked on code review") |

**Total: 21 tables.** (17 from v5 minimal + 4 new for computational layer)

### Agent-managed (not in our schema)

Thread and message storage handled by `@convex-dev/agent` component internally.

---

## Scoring v6: Knowledge Extraction, Not Just Numbers

### What v5 scoring does
4 parallel Opus calls per session → output, importance, quality, shipping certainty → impact score.

### What v6 scoring should do

Same 4 dimensions (they work), PLUS:

1. **Pattern extraction** — "What pattern does this session demonstrate?" → stored as knowledge page
2. **Decision detection** — "Was a decision made in this session?" → stored with reasoning
3. **Entity profile update** — Update the actor's profile with this session's evidence
4. **Anomaly check** — "Is this session anomalous for this person/project?" → flag if yes
5. **Cross-reference** — "What existing knowledge does this session relate to?" → add references

The score is a byproduct. The knowledge is the product.

### Implementation

The scoring pipeline becomes a two-phase process:
1. **Score** (existing) — 4 parallel Opus calls for the dimensions
2. **Extract** (new) — 1 additional call that reads the session + existing entity profile and produces: patterns found, decisions detected, profile updates, anomaly flags, cross-references

Phase 2 is where the compounding happens. It reads existing knowledge to interpret new signals.

---

## Migration: v5 → v6

### Strategy: New repo, incremental migration

v6 is a new repo (`spark-v6`), not a branch of v5. Reasons:
- 35% dead code is easier to not-copy than to delete
- Schema changes are fundamental (dual message storage → single, events + signals → merged)
- New dependencies (Composio, Managed Agents)
- Clean commit history

### Migration phases

**Phase 1: Foundation**
- New Next.js + Convex project in spark-v6
- Clerk auth (same config, same orgs)
- New 21-table schema
- Port the Spark agent (tools, `runOneoffQuery`, `scopedDb`)
- Port the chat UI (message rendering, widgets, sidebar)
- Port scoring pipeline
- Port synthesis engine
- **Goal:** Feature parity with v5 chat, minus dead code

**Phase 2: Composio**
- Replace GitHub webhook with Composio triggers
- Replace signal crons with Composio triggers
- Build settings UI with Connect Links
- Merge events + signals into single events table
- **Goal:** Same signals flowing, less code, more integrations available

**Phase 3: Knowledge**
- Evolve knowledge system from wiki pages to typed knowledge (facts, patterns, decisions)
- Add entity profiles
- Upgrade scoring to extract knowledge (phase 2 of scoring pipeline)
- Wire `@convex-dev/rag` for semantic search
- **Goal:** Knowledge base that compounds

**Phase 4: Reflect**
- Integrate Claude Managed Agents
- Build anomaly detection
- Build investigation pipeline
- Add beliefs and hypotheses tables
- Wire proactive surface (in-app notifications)
- **Goal:** Spark questions its own knowledge and surfaces findings

**Phase 5: Act (API)**
- MCP server for external agent access
- REST API for integrations
- **Goal:** Spark as infrastructure, not just a product

### Data migration

- Export v5 events/sessions/scores/syntheses → import into v6 schema
- Knowledge pages port directly
- Chat history: agent threads are in `@convex-dev/agent` component — need to verify portability
- Team members, goals, org config: straightforward copy

### Cutover

- Run v5 and v6 in parallel during Phase 1
- v6 gets its own Convex deployment
- Switch DNS when v6 has feature parity + Composio working
- Keep v5 accessible for 30 days as fallback

---

## GTM / Pricing

### Wedge: Engineering teams

Start where we have depth. "Connect your GitHub in 30 seconds, ask Spark about your team." The engineering use case is tangible, demonstrable, and has clear signal sources.

### Expansion: Any knowledge work team

Once the pattern proves out, Composio makes it trivial to add Salesforce, Zendesk, HubSpot, Linear, Jira, etc. Same system, different signals.

### Pricing model (draft)

| Tier | Price | What you get |
|------|-------|-------------|
| **Free** | $0 | 1 org, 3 tool connections, 100 knowledge pages, community support |
| **Team** | $X/seat/mo | Unlimited connections, unlimited knowledge, daily synthesis, API access |
| **Business** | $X/seat/mo | Everything + Reflect (investigations), priority support, SSO |
| **Enterprise** | Custom | Everything + custom integrations, dedicated instance, SLA |

### Key GTM decisions (open)

- Is the free tier generous enough to show compounding? (Need at least 2-4 weeks of data to feel the value)
- Per-seat vs per-org? Execs buy per-org. ICs buy per-seat. Who's the buyer?
- Is API access gated or included? If Spark is "infrastructure," gating the API limits the platform story.
- How do we measure and communicate compounding? ("Your knowledge base grew 340% this month" — is that meaningful to the buyer?)

---

## Open Questions (across all layers)

1. **Knowledge structure:** How much typing is enough? Too little = messy. Too much = brittle. Start with facts/patterns/decisions and see what emerges?

2. **Reflect triggers:** What triggers an investigation? Anomaly detection only? Or also periodic sweeps ("review all beliefs older than 30 days")?

3. **Proactive threshold:** How confident does Spark need to be before interrupting the user? Start very conservative (only high-severity, high-confidence)?

4. **Agent API design:** MCP tools should be simple but powerful. What's the right abstraction level? `spark_ask(question)` is maximally flexible but opaque. Structured tools are predictable but rigid.

5. **Entity profile schema:** How do we represent beliefs about people without being creepy? "Kevin's velocity dropped" is useful. "Kevin seems disengaged" is a judgment. Where's the line?

6. **Multi-tenant knowledge isolation:** Different orgs must never see each other's knowledge. Current `orgQuery` pattern works. But what about the MCP server — how does it authenticate and scope?

7. **Knowledge decay:** How does freshness work? Linear decay? Event-triggered refresh? Does stale knowledge get archived or deleted?

8. **v5 users during migration:** WayFX and Heart & Soil are on v5 prod. How do we migrate them without disruption? Parallel running + data export/import + DNS cutover?
