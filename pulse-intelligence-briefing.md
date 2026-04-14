# Pulse: Intelligence Briefing Architecture

## The Insight

Pulse is not a dashboard. It's an intelligence briefing — the same structure used by the CIA (President's Daily Brief), military commanders (OODA loop), and McKinsey (situation → implication → recommendation). These frameworks endure because they mirror how humans process information to make decisions.

Spark's innovation: the knowledge base can actually *answer* these questions for your specific org, every day, getting better over time. That's intelligence that compounds applied to the CEO's daily sense-making.

## The CEO's Job Is Sense-Making

The CEO's scarcest resource is time. Their day:

```
Information floods in (Slack, GitHub, Asana, email, meetings)
    ↓
Time spent FINDING the right information
    ↓
Time spent PROCESSING and ABSORBING it
    ↓
Time spent making DECISIONS
    ↓
Time spent checking if decisions LANDED
```

Every step leaks time. Spark compresses the entire chain. Pulse is where the compression is most visible — the CEO opens one page and the sense-making is already done.

## The Question Framework

CEOs systematically need four questions answered. Always the same four. The answers change every day because the world changes. The questions don't.

### What — What happened? What changed?

The awareness layer. Since you last looked, what's new?

- New knowledge pages created (facts, patterns, decisions extracted from signals)
- Entity profile changes (someone's velocity shifted, a project's health changed)
- Goals that moved (progress, new contributors, completed milestones)
- Signals volume and composition (more Slack activity than usual? fewer commits?)

**Knowledge source:** Recent events → sessions → knowledge pages. The extractor already processed this.

### Why — What's causing this? What's the root?

The causation layer. Don't just tell me what — tell me why.

- Pattern analysis from entity profiles ("Kevin's velocity dropped because he's blocked on external code review — this happened last quarter too")
- Decision tracing ("The team switched to REST last Tuesday, which stalled the API work")
- Cross-referencing signals across sources ("Asana tasks are closing but no PRs are merging — the work isn't shipping")

**Knowledge source:** Patterns, decisions, entity profiles, cross-references. The knowledge base's relational structure.

### So What — What does this mean? What's at risk? What's the opportunity?

The implications layer. This is where intelligence separates from information. The computational layer is a **reasoning engine that operates on the org's accumulated intelligence** — it reasons at the business level, not the task level.

- Strategic coherence ("Three decisions from Q1 contradict each other — here's where the strategy is incoherent")
- Emerging capabilities ("You're building expertise in auth and payments but your roadmap doesn't connect them — that's a compounding opportunity")
- Resource reality ("60% of engineering has gone to maintenance for 3 months. Nobody's named it as a strategic choice. Is that intentional?")
- Capability-to-opportunity mapping ("Your fastest path to the next revenue milestone is X, based on what your team has proven they can ship")

**Knowledge source:** The full computational layer — entity profiles, decision history, pattern library, knowledge gaps, capability inventory. This is strategic reasoning, not operational monitoring.

### Now What — What needs my attention? What should I do?

The action layer. Compress to decision.

- Strategic decisions waiting ("The platform vs agency question is unresolved and every week you defer it costs alignment")
- Opportunities ready to capture ("Kevin's proven the feature flag pattern works across 3 codebases — document it as an org capability and train the team")
- Resource reallocation ("If you shift Dom from maintenance to the payments integration, you unlock the auth+payments compound opportunity identified last week")
- Questions the CEO should be asking ("You haven't revisited the Q2 goals since the team grew. Do the goals still match the capacity?")

**Knowledge source:** The full intelligence base — open questions, decision history, entity capabilities, pattern library. The "Now What" layer is strategic recommendations, not a to-do list.

## Time Horizons

The same four questions apply at different time scales:

| Horizon | Cadence | What it covers |
|---------|---------|---------------|
| **Right now** | On page load | What needs attention this moment? |
| **This week** | Daily synthesis | What's the trajectory? What shifted? |
| **This quarter** | Weekly synthesis | Are we on track? What patterns are forming? |
| **Blind spots** | Dream Cycle (overnight) | What am I not seeing that I should be? |

The "blind spots" question is uniquely Spark. No dashboard answers "what questions aren't you asking?" Only a system with perfect memory of every decision, pattern, capability, and gap in your org can reason about what you're missing at the strategic level — not missing tasks, but missing *thinking*.

## Why This Works (First Principles)

This isn't a product decision — it's an epistemological one. Humans make decisions through a universal process:

1. **Awareness** — what's happening (perception)
2. **Understanding** — why it's happening (causation)
3. **Judgment** — what it means for me (implication)
4. **Action** — what I should do (decision)

Every intelligence briefing framework in history follows this structure because the structure comes from how human cognition works. Spark doesn't invent a new framework — it applies the proven one to a knowledge base that gets smarter every day.

The compounding happens because:
- Today's "What" builds on yesterday's knowledge
- This week's "Why" references patterns accumulated over months
- The "So What" gets sharper as the belief system has more evidence
- "Now What" becomes more actionable as Spark learns what the CEO actually acts on

## Precedents

| Framework | Domain | Structure | Spark Parallel |
|-----------|--------|-----------|---------------|
| **President's Daily Brief (PDB)** | CIA → White House | Key judgments → supporting intelligence → implications | Pulse synthesis → knowledge citations → findings |
| **OODA Loop** | Military strategy | Observe → Orient → Decide → Act | Sense → Think → Reflect → Act (our four stages) |
| **Situation-Complication-Resolution** | McKinsey / consulting | What is → what's wrong → what to do | What → So What → Now What |
| **BLUF (Bottom Line Up Front)** | Military communication | Conclusion first, evidence after | AI synthesis line first, widgets as evidence below |
| **After Action Review** | Military / agile | What happened, why, what we learned | Weekly synthesis with pattern extraction |

Spark's four stages (Sense → Think → Reflect → Act) map directly to the question framework:
- **Sense** feeds **What**
- **Think** feeds **Why**
- **Reflect** feeds **So What**
- **Act** feeds **Now What**

This isn't a coincidence — both frameworks derive from the same cognitive structure.

## Implementation: Pulse = Pre-Prompted Chat

Architecturally, Pulse is a Chat thread where the user didn't type the question. Spark already knows the question because:
1. You're the CEO (role from Clerk)
2. You opened Pulse (intent = briefing)
3. The question framework is fixed (What/Why/So What/Now What)

Same Spark agent, same tools, same widgets, same streaming. The prompt is:

```
You are delivering the CEO's intelligence briefing. Using the org's knowledge
base, answer these questions:

1. WHAT changed since their last visit? (cite specific knowledge pages)
2. WHY are the most important changes happening? (trace to patterns, decisions)
3. SO WHAT — what are the implications? What's at risk? What's emerging?
4. NOW WHAT — what needs their attention? What decision is waiting?

Be opinionated. Lead with the most important thing. Use inline widgets for
evidence (goal-alignment, entity-profile, finding, timeline). This is a
briefing, not a data dump.
```

The Report Model (Strategy B) handles the rest — tools fire behind shimmer, narrative streams with inline widgets as evidence.

**Update cadence:** The synthesis can be cached and refreshed:
- On page load if stale (> 30 min since last)
- User can pull-to-refresh for real-time
- Background refresh on significant new signals

## What Makes This Different From Every Dashboard

| Traditional Dashboard | Spark Pulse |
|----------------------|-------------|
| Shows metrics | Synthesizes meaning |
| You interpret the data | Spark interprets it for you |
| Same view every day | Different briefing based on what matters today |
| Answers questions you know to ask | Surfaces things you didn't know to ask about |
| Static charts | Narrative + inline evidence widgets |
| Data in, data out | Intelligence in, intelligence out — compounding |

The last row is the key. Dashboards are stateless — they show today's data with no memory of yesterday. Pulse is stateful — today's briefing builds on the accumulated intelligence from every day before it.
