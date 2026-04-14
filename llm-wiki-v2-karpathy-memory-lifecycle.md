# LLM Wiki v2 — Karpathy Extension
*Saved Apr 12, 2026 — review for Spark V6 Knowledge layer*

Source: https://x.com/heynavtoor/status/2043321909971202403

Karpathy's LLM Wiki got 5K stars in 48 hours. Someone extended it with memory lifecycle features.

## What v2 Adds (that we may not have yet)
1. **Forgetting curves** — facts that aren't accessed fade over time. Architecture decisions decay slowly, transient bugs decay fast.
2. **Confidence scoring** — every fact carries a score. Source count, recency, contradictions.
3. **Memory tiers** — working → episodic → semantic → procedural. Each more compressed, longer-lived.
4. **Contradiction resolution** — resolves based on recency, authority, supporting evidence.

## What We Already Have in V6
- BM25 + vector + RRF hybrid search ✅
- Sense → Think → Reflect pipeline ✅
- Compiled truth with evidence timelines ✅
- Dream Cycle for overnight reasoning ✅
- Knowledge graph with typed entities (in data model spec) ✅

## Action
Review forgetting curves and confidence scoring for Knowledge layer spec. Could prevent knowledge bloat and improve answer quality over time.

Built on agentmemory (persistent memory engine for AI agents). Open source.
