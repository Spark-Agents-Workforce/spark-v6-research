# The Computational Layer

Transforms Spark from a dashboard (ingest → enrich → display) into a nervous system (perceive → gather intelligence → reason → decide → act → learn).

## The Two Layers

### Data Layer (shipped in v5)
Ingest → Enrich → Display. Events arrive via webhook, sessions get clustered and scored, AI writes summaries, the chat shows it. This is plumbing with intelligence. It works.

### Computational Layer (v6)
Perceive → Gather Intelligence → Reason → Decide → Act → Learn. The system maintains beliefs, notices things no one asked it to notice, investigates before you ask.

## Seven Columns

| Column | Status | Description |
|--------|--------|-------------|
| **Purpose** | In scope | Goals, priorities, what matters to the org |
| **Perception** | In scope | Detecting signals, anomalies, absences |
| **Intelligence Gathering** | In scope | Investigating, cross-referencing, browsing |
| **Reasoning** | In scope | Updating beliefs, testing hypotheses, drawing conclusions |
| **Action** | Parked | Taking action on behalf of users (too early for trust) |
| **Learning** | In scope | Improving from feedback, refining beliefs |
| **Trust** | Parked | Progressive autonomy ladder |

## Key Insights (from v5 research)

### POMDP Design
The system operates under partial observability. It can't see everything — it infers from signals. This means maintaining probability distributions over states, not point estimates.

### Absence as Highest-Value Signal
The most important thing to notice is what DIDN'T happen. Kevin usually ships daily but hasn't committed in 3 days. The sprint was supposed to end Friday but no PR was merged. Absence detection is the killer feature.

### OODA Loop as Meta-Architecture
Observe → Orient → Decide → Act. Each investigation cycle follows this loop. Multiple loops can run in parallel at different timescales (real-time event processing vs. weekly strategy review).

### Team Profiles as Belief States
Each team member has a 10-layer belief state: velocity norms, work patterns, collaboration graph, skill areas, quality signals, etc. These beliefs update with evidence, decay with time, and have confidence scores.

### Progressive Trust Ladder
1. **Silent** — system observes, learns, says nothing
2. **Observe** — system notices things, logs them internally
3. **Inform** — system surfaces observations when asked
4. **Advise** — system proactively suggests ("Kevin might be blocked")
5. **Act** — system takes action ("I assigned the backup to Sarah") — PARKED

## v6 Implementation via Managed Agents

The computational layer runs on Claude Managed Agents:

```
Convex (perception)
  │
  ├── Cron: detect anomalies in scoring data
  ├── Trigger: unusual Composio event patterns
  └── User: asks Spark a question requiring investigation
         │
         ▼
Claude Managed Agent (intelligence + reasoning)
  ├── Reads Convex data via MCP
  ├── Browses web (PRs, issues, external context)
  ├── Runs multi-step analysis
  ├── Updates beliefs with evidence
  └── Reports findings
         │
         ▼
Convex (storage + delivery)
  ├── Stores investigation results
  ├── Updates belief states
  └── Spark surfaces in chat (proactively or on-demand)
```

## New Schema Requirements

The computational layer needs tables that v5 doesn't have:

| Table | Purpose |
|-------|---------|
| `beliefs` | Per-team-member belief states (velocity norms, patterns, confidence scores) |
| `investigations` | Managed Agent investigation sessions (trigger, findings, evidence, conclusions) |
| `anomalies` | Detected anomalies (type, severity, actor, evidence, investigation status) |
| `hypotheses` | Active hypotheses being tested ("Kevin is blocked on code review") |

These extend the 17-table minimal schema from the v5 audit to ~21 tables.

## Research Sources (from v5)

The following v5 research docs informed this design:
- `memory/research/computational-layer/` — 367KB across 5 docs
- `memory/computational-layer-memorandum.md` — architecture memorandum
- `memory/computational-layer-chat-mapping.md` — how it maps to chat UX
