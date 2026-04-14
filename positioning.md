# Positioning — Intelligence That Compounds

## The Line

> Your business emits intelligence constantly — every conversation, decision, and piece of work encodes how your team thinks and operates. Right now it dissipates. Spark captures it, structures the how into knowledge, enriches it with AI, and puts a computer on top. Not a dashboard. A living knowledge base your whole team — and your agents — can draw from. Every piece of work makes it more valuable. Intelligence that compounds.

## What This Means for the Product

### The unit of value is compounding knowledge

Every signal that enters Spark doesn't just get scored and displayed. It gets interpreted in the context of everything Spark already knows, and it makes the system smarter for next time.

| Signal | v5: what we did | v6: what we should do |
|--------|-----------------|----------------------|
| Kevin merges a PR | Score the session, show on dashboard | Learn that Kevin's auth migration approach uses feature flags → add to Kevin's profile → next time someone touches auth, Spark knows who has precedent |
| Dominic closes 3 Asana tasks in a day | Count as velocity signal | Learn that Dominic ships fastest with 2-day task scoping → surface this pattern when sprint planning asks for estimates |
| Slack thread about API design | Ingest as a signal | Extract the *decision* and *reasoning* → add to knowledge base → next time someone asks "why did we choose REST over GraphQL?", Spark has the answer with provenance |
| No commits from Kevin for 3 days | Detect absence anomaly | Cross-reference with what Spark knows about Kevin's patterns → investigate → "Kevin is usually blocked when waiting on code review from external teams" |

### The knowledge base IS the product

The chat UI, the widgets, the scores — those are interfaces. The product is the knowledge base underneath. It grows every day. It makes every query more valuable because the context is richer.

### "A computer on top"

Not a dashboard that shows you data. A computer that:
- **Reasons** about your business using accumulated knowledge
- **Notices** things you didn't ask about
- **Connects** dots across tools, people, and time
- **Remembers** precedent and context that humans forget
- **Compounds** — every week of use makes it meaningfully better

### What agents draw from

"Your whole team — and your agents — can draw from" means Spark isn't just for humans looking at a screen. It's the knowledge layer that OTHER agents query:
- An agent writing a design doc asks Spark: "What's the precedent for API versioning decisions?"
- An agent planning a sprint asks Spark: "What's Dominic's realistic velocity this week given his current WIP?"
- An agent reviewing a PR asks Spark: "Has this codebase been touched by someone who doesn't usually work here?"

Spark becomes infrastructure for intelligence, not just a product for humans.

## How the Architecture Serves This

| Architecture Decision | How It Serves Compounding Intelligence |
|----------------------|---------------------------------------|
| **Composio (service account)** | Captures ALL org activity — nothing dissipates. Every tool, every team member, one connection. |
| **Single events table** | All signals scored uniformly. No blind spots from "we don't have that integration." |
| **`@convex-dev/rag`** | Knowledge base with semantic search. The more knowledge stored, the better retrieval gets. |
| **Convex real-time** | New knowledge is immediately available. No batch lag. Write a wiki page → it's in the next query. |
| **Claude Managed Agents** | Deep investigations that PRODUCE knowledge, not just consume it. Every investigation adds to the base. |
| **Scoring pipeline** | Doesn't just score — extracts patterns, updates team profiles, feeds the knowledge base. |
| **Synthesis engine** | Periodic distillation. Compresses daily noise into durable knowledge. Weekly synthesis builds on daily. Monthly builds on weekly. Fractal compounding. |

## The Flywheel

```
More signals captured (Composio)
        │
        ▼
More knowledge extracted (scoring + Managed Agents)
        │
        ▼
Better context for interpretation (RAG + knowledge base)
        │
        ▼
More valuable insights per signal
        │
        ▼
More teams connect more tools ──────────► back to top
```

Every new signal is MORE valuable than the last because there's more context to interpret it against. This is the compounding.

## Not an Engineering Tool — A Business Intelligence Compound

The positioning is deliberately domain-agnostic. "Intelligence that compounds" works for ANY company doing knowledge work:

| Domain | Signals | Knowledge That Compounds |
|--------|---------|-------------------------|
| **Engineering** | Commits, PRs, code reviews, deploys | How the team builds, who owns what, what patterns ship fastest |
| **Sales** | Deals, calls, emails, pipeline changes | What objections arise, which reps close fastest on enterprise, which sequences convert |
| **Operations** | Tickets, incidents, runbooks, escalations | Which issues recur, who resolves what fastest, where process breaks down |
| **Product** | Specs, user research, feature requests, A/B tests | What users actually want, which bets paid off, how decisions were made |
| **Design** | Reviews, handoffs, iterations, feedback | What the team's quality bar is, where handoffs break, which patterns get reused |
| **Any knowledge work** | Conversations, decisions, tasks | How the org thinks and operates |

The architecture doesn't change per domain. Composio connects different tools (Salesforce instead of GitHub, Zendesk instead of Asana). The scoring rubric adapts. The knowledge base is domain-specific. But the system — signal → knowledge → compounding — is universal.

This is the difference between a vertical SaaS tool and a platform. Spark starts with engineering because that's where the founders have depth. But the architecture is built for "connect any tool, extract knowledge, compound it."

## The Buyer: Execs Who Can't Afford Processing Time

The buyer is a leader whose scarcest resource is time. Their day:

```
Information floods in (Slack, GitHub, Asana, email, meetings)
        ↓
Time spent FINDING the right information
        ↓
Time spent PROCESSING and ABSORBING it
        ↓
Time spent DECIDING
        ↓
(repeat, all day, every day)
```

Execs are good at deciding. The bottleneck is everything BEFORE the decision — finding, processing, absorbing. That's where all the time goes.

**Spark compresses the entire chain before the decision.**

| Without Spark | With Spark |
|--------------|------------|
| Scan Slack threads | Spark already sensed it |
| Read GitHub activity | Spark already thought about it |
| Cross-reference Asana | Spark already reflected on contradictions |
| Synthesize in your head | Ask Spark → decision-ready answer with citations |
| 45 minutes | 30 seconds |

The four stages map to the exec's pain:

| Stage | Time it eliminates |
|-------|-------------------|
| **Sense** | Finding information (it comes to Spark automatically) |
| **Think** | Processing raw signals into meaning |
| **Reflect** | Cross-referencing, catching contradictions, noticing gaps |
| **Act** | Delivers decision-ready knowledge with evidence |

**The pitch:** Spark gives you your processing time back. You go straight from "I need to know" to "here's the answer, here's the evidence, here's what contradicts it."

**The closer:** And it gets faster. Week 1, Spark has a week of knowledge. Month 6, it has the full history of how your team operates. The exec's processing time approaches zero as the knowledge base grows. Every week you use Spark, the next decision gets faster. That's compounding.

## Implications for v6 Build

1. **Knowledge extraction must be first-class** — not just scoring sessions, but extracting reusable knowledge from every signal. "Kevin uses feature flags for auth migrations" is knowledge. "Session scored 4.2" is a metric.

2. **The knowledge base needs structure** — not just wiki pages. Team profiles (belief states), decision records, pattern libraries, precedent graphs. The `@convex-dev/rag` + wiki pages are a start, but the computational layer should actively WRITE to the knowledge base, not just read from it.

3. **Synthesis is compounding in action** — daily synthesis compresses a day's signals into knowledge. Weekly synthesis builds on daily. Monthly builds on weekly. Each layer adds interpretive context the layer below didn't have.

4. **Agent-accessible API** — Spark's knowledge base needs to be queryable by external agents (via MCP, API, or tool). "Intelligence that your agents can draw from" means Spark is infrastructure, not just a product.
