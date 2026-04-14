# Product Narrative — Sense, Think, Reflect, Act

*Working draft. Still at play.*

---

## Intelligence That Compounds

Your business emits intelligence constantly — every conversation, decision, and piece of work encodes how your team thinks and operates. Right now it dissipates. Spark captures it, structures the *how* into knowledge, enriches it with AI, and puts a computer on top. Not a dashboard. A living knowledge base your whole team — and your agents — can draw from. Every piece of work makes it more valuable. Intelligence that compounds.

---

## The Four Stages

### 1/ Sense

Your team is already generating signal — commits, conversations, decisions, support tickets, research. Spark connects to where your work happens and captures it automatically. Nothing to log. Nothing to remember to save. If it happened, Spark sensed it.

**What this means technically:**
- Composio service account connects to GitHub, Slack, Asana, Notion, Salesforce, Zendesk — wherever the team works
- Triggers push events in real-time (not polling, not manual)
- One admin connects once, Spark sees all team activity
- All signals flow into a single unified events stream

**The promise:** If work happened, Spark knows about it. Zero effort from the team.

---

### 2/ Think

Raw signal isn't useful. Spark's AI reads what comes in, extracts what matters, and writes it into structured knowledge pages — cross-referenced, organized, and connected to everything that came before. One conversation becomes part of a bigger picture.

**What this means technically:**
- Scoring pipeline doesn't just produce numbers — it extracts *knowledge*
- "Kevin merged an auth PR using feature flags" → knowledge: Kevin's auth migration pattern
- "Slack thread debated REST vs GraphQL" → knowledge: API design decision with reasoning and participants
- Knowledge pages are cross-referenced (who, what project, what pattern, what decision)
- Semantic search via `@convex-dev/rag` means knowledge is retrievable by meaning, not just keywords
- Synthesis engine compresses daily signals into weekly knowledge, weekly into monthly — fractal compounding

**The promise:** Spark doesn't just remember that things happened. It understands what they mean.

---

### 3/ Reflect

Is this consistent? What contradicts? What's stale? What's missing?

**What this means technically:**
- Claude Managed Agents run background investigations
- The system re-reads its own knowledge base and challenges it
- Detects contradictions: "Last month we decided to use REST. This week's Slack thread is debating GraphQL again."
- Detects staleness: "The onboarding runbook hasn't been updated since 3 team members joined."
- Detects absence: "Kevin usually ships daily. Nothing in 3 days."
- Detects gaps: "We have patterns documented for auth and payments but nothing for data migrations."
- Investigations produce NEW knowledge that feeds back into the base

**The promise:** The knowledge base doesn't just grow — it gets *better*. It questions itself.

**This is where compounding happens.** Sense and Think are linear (signal in → knowledge out). Reflect is the loop that improves existing knowledge using everything the system already knows. Every reflection cycle makes the entire base more valuable.

---

### 4/ Act

Now you have something to work with. Ask Spark anything and get answers with citations from your own knowledge. Point agents at it. Build dashboards from it. The intelligence your team generated is no longer trapped in someone's head — it's infrastructure anyone can use.

**What this means technically:**
- Chat: ask Spark questions, get answers grounded in your org's knowledge with citations
- Agents: external agents (Claude Code, Codex, Cursor, custom) query Spark's knowledge via MCP/API
- Dashboards: widgets generated from the knowledge base (team patterns, velocity, decision history)
- Onboarding: new hires access the org's accumulated intelligence from day one
- Decision support: "What happened last time we tried X?" → Spark has the answer with provenance

**The promise:** The intelligence your team generated is no longer trapped in someone's head — it's infrastructure anyone can use.

---

## How the Stages Map to Architecture

| Stage | Primary System | Technology |
|-------|---------------|------------|
| **Sense** | Signal ingestion | Composio triggers → Convex events table |
| **Think** | Knowledge extraction | Convex scoring pipeline + Anthropic API → knowledge base (`@convex-dev/rag`) |
| **Reflect** | Critical reasoning | Claude Managed Agents → investigations → knowledge updates |
| **Act** | Delivery | Convex real-time chat (Spark agent) + MCP API + widgets |

## The Flywheel

```
    Sense ──► Think ──► Reflect ──► Act
      ▲                    │          │
      │                    │          │
      │                    ▼          │
      │            Knowledge Base ◄───┘
      │                    │
      └────────────────────┘
         (richer context makes
          every new signal more
          valuable to interpret)
```

## Open Questions

- How does Reflect decide what to investigate? Priority queue of anomalies? Random sampling? User-triggered?
- How visible should Reflect be? Does the user see "Spark is investigating X" or does it happen silently?
- How does knowledge get structured? Free-form wiki pages? Typed records (decisions, patterns, profiles)? Both?
- When does Spark proactively surface insights vs wait to be asked? (The progressive trust ladder from computational layer research)
- How does "point agents at it" actually work? MCP server? API? Both?
