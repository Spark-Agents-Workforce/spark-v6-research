# Research — Spark v6

This directory contains all research, investigation findings, and architectural decisions driving the v6 rebuild.

## The Map

### Where We Came From
- [`v5-codebase-audit.md`](./v5-codebase-audit.md) — 4 parallel Claude Code agents investigated the v5 codebase (~49K lines). Found ~35% dead/vestigial code. Full dead code inventory, schema audit, architecture analysis.
- [`v5-schema-audit.md`](./v5-schema-audit.md) — Deep dive on the 31-table schema. Usage matrix, dead tables, dual message storage problem, minimal 17-table proposal.

### Where We're Going
- [`positioning.md`](./positioning.md) — **Intelligence That Compounds.** The north star. What Spark is and why it matters.
- [`product-narrative.md`](./product-narrative.md) — **Sense → Think → Reflect → Act.** The four stages. How intelligence flows through the system.
- [`architecture.md`](./architecture.md) — The v6 platform architecture. 4 core vendors, 3 layers (signal → data → intelligence), key decisions locked.
- [`composio-integration.md`](./composio-integration.md) — How Composio handles Asana/Slack/Notion integration. Service account pattern. Source-agnostic ingestion (S-10).
- [`managed-agents.md`](./managed-agents.md) — Claude Managed Agents for the computational layer. Why the interactive agent stays on Convex. Where Managed Agents fits.
- [`computational-layer.md`](./computational-layer.md) — The vision: perceive → gather intelligence → reason → decide → act → learn. Ported from v5 research.

### Deep Research (April 10)
- [`knowledge-architecture-research.md`](./knowledge-architecture-research.md) — **gbrain, Karpathy, agentic knowledge bases, notable systems.** Convergence finding: everyone lands on the same loop.
- [`ai-native-search-research.md`](./ai-native-search-research.md) — **Convex search capabilities, hybrid patterns, reranking.** BM25 + vector + RRF + Cohere rerank.

### The Spec
- [`v6-spec.md`](./v6-spec.md) — **The full product spec (working draft).** Everything in concert: product → knowledge architecture → UX → API → data model → scoring → migration → GTM.

### Reference (from v5)
- [`v5-knowledge-build-brief.md`](./v5-knowledge-build-brief.md) — Knowledge system build spec from April 8 (Phase 1a + 1b). The foundation v6 evolves.
- [`v5-premium-chat-ui.md`](./v5-premium-chat-ui.md) — Chat UI craft playbook (877 lines from v5 docs)
- [`v5-qa-methodology.md`](./v5-qa-methodology.md) — QA system from 4 sprint cycles, 267 test runs

## Key Numbers

| Metric | v5 | v6 Target |
|--------|-----|-----------|
| Total lines | ~49,000 | TBD (much less) |
| Active lines | ~32,500 | = product code |
| Schema tables | 31 | 17 |
| Custom integrations | 2 (GitHub webhook + signal crons) | 1 (GitHub webhook stays — better pipe). Asana/Slack/Notion via Composio. |
| AI providers | 1 (Anthropic via AI SDK) | 1 (Anthropic — API + Managed Agents) |
| Message storage systems | 2 (disconnected!) | 1 (`@convex-dev/agent`) |
| Dead code | ~35% | 0% |
