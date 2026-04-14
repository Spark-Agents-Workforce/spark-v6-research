# V5 → V6 Migration Context

Extracted from v6 spec files 2026-04-12. This context is for human reference only — coding agents should read the v6 specs without needing v5 backstory.

---

## What Changed from V5

| V5 pattern | V6 decision | Why |
|------------|-------------|-----|
| Stored synthesis | On-demand from live knowledge | Knowledge base is always current |
| Impact scoring in core | Per-org customer agent | Scoring is a use case, not the intelligence |
| Impact leaderboard | Removed | Scoring optional, not core |
| Visible sessions | Internal processing unit | Users see knowledge, not "Session #421" |
| Activity feed | Removed as surface | Users see knowledge (Think output), not raw signals |
| Model picker | Removed | Anthropic only (S-1) |

## What Carried Forward

- `runOneoffQuery` + `scopedDb` — live data queries (events, sessions, scores, team stats)
- 7 of 8 Spark Chat tools (originally v5; `createAgent` added for v6)
- 16 of 24 widget types (8 new for v6)
- Document editor — ported from v5's Artifact class pattern to Convex storage
- Knowledge tables — v6 adds type field, frontmatter, evidence timeline, entity profiles. Pages table evolves, doesn't get replaced.
- Brain configs → agent instructions. Same concept (markdown prompts stored in DB), renamed to align with Anthropic terminology.

## V5 → V6 Report Model Comparison

| | V5 | V6 |
|---|---|---|
| Widget placement | Above text, in tool area | Inline in answer via markers |
| Tool execution | Visible as tool cards | Behind shimmer |
| Narrative quality | Sequential | Synthesized (all data before writing) |
| ChainOfThought | Open by default | Collapsed by default |

**The v5 problem:** Widgets rendered in the tool execution area above the text — they looked like "thinking artifacts," not part of the answer. V6's Strategy B (widget markers) fixes this.

## V5 → V6 Language Shift

- "The score is a byproduct. The knowledge is the product." — V5 scored work. V6 learns from it.
- "Transforms Spark from a dashboard into a nervous system." — the v5→v6 evolution in one line.
- V5 had "brain files" — V6 calls them "instructions" (Anthropic-aligned terminology).

## Migration Notes

- V5 knowledge tables are the foundation. V6 adds type field, frontmatter, evidence timeline, entity profiles. Pages table evolves, doesn't get replaced. Migration strategy in `spec/migration.md`.
- Ingest pipeline: evolve from v5 — add Compiled Truth + Timeline + source attribution
- Knowledge tools: evolve from v5 — add MCP server for external agents
- Search: evolve from v5 — add vector search + hybrid RRF + reranking
- Document editing: port from v5 artifact system — humans refine AI-generated pages
