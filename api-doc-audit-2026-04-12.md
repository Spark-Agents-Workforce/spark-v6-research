# API Doc Audit — Spark v6 Spec vs Real Library Docs

**Date:** 2026-04-12  
**Method:** 5-agent swarm + direct verification against live docs  
**Libraries verified:** @convex-dev/agent (docs.convex.dev), Anthropic Managed Agents (platform.claude.com), Composio (docs.composio.dev), MCP SDK (@modelcontextprotocol/sdk v1.29.0)

---

## Executive Summary

The API spec (`spec/api.md`) is **substantially correct**. Every major architectural claim holds up against the real docs. We found **1 high-severity issue** (decision number collision), **3 medium issues** (field naming, unverified tool type, tool count mismatch), and several low-severity wording fixes.

**No architectural redesign needed.** The fixes are all spec edits, not architecture changes.

---

## 🔴 High Severity

### H-1: Decision Number U-53 Collision
**Where:** api.md A-15 references "U-53" for Composio whitelabeling. findings.md defines U-53 as computational layer output.  
**Impact:** Broken traceability. A coder following the link lands on the wrong decision.  
**Fix:** Find or create the correct U-number for Composio whitelabeling (likely in settings.md). Update api.md A-15.

---

## ⚠️ Medium Severity

### M-1: `mcp_toolset` Tool Type May Not Exist
**Where:** api.md Pipe 4, research/managed-agents-api-mapping.md  
**Claim:** Tools array includes `{ type: "mcp_toolset", mcp_server_name: "spark-convex" }`  
**Reality:** Anthropic tools docs only show `agent_toolset_20260401` and `custom` tool types. MCP servers are configured via top-level `mcp_servers` array on the agent, not as a tool type.  
**Impact:** Code using `mcp_toolset` will fail. The `mcp_servers` config at agent level is correct.  
**Fix:** Remove `mcp_toolset` from tools array examples. MCP access comes from `mcp_servers` on `agents.create()`, not from a tool entry.

### M-2: Usage Field Names Don't Match AI SDK Convention
**Where:** api.md usage table schema  
**Claim:** Fields named `inputTokens`, `outputTokens`, `cacheReadTokens`, `cacheWriteTokens`  
**Reality:** AI SDK's `LanguageModelUsage` uses `promptTokens`, `completionTokens`. Cache fields come from `providerMetadata`, not the base usage object.  
**Impact:** Wrong field names in code. Anthropic's provider metadata uses `cacheReadInputTokens` / `cacheCreationInputTokens`.  
**Fix:** Update usage table schema to match AI SDK types, or note the mapping explicitly.

### M-3: Pulse Tool Count Mismatch
**Where:** pulse.md says "Same 7 tools" but chat.md and api.md say 8  
**Impact:** Ambiguous — coder doesn't know if Pulse excludes `createAgent`.  
**Fix:** If Pulse intentionally excludes `createAgent`, say so explicitly. If not, change to 8.

### M-4: `description` Field Missing from agents.md
**Where:** api.md maps `description → description` (Anthropic API) but agents.md schema doesn't include it  
**Impact:** Coder doesn't know if description is customer-facing or auto-generated.  
**Fix:** Add `description` to agents.md schema, or note in api.md that it's derived.

---

## 📝 Low Severity / Wording Fixes

### L-1: Streaming Hook Name
api.md says "Frontend subscribes via `useQuery`" — actual hook is `useUIMessages` from `@convex-dev/agent/react` with `stream: true`.

### L-2: `maxSteps` Not Mentioned
Critical for multi-tool behavior. @convex-dev/agent defaults to `maxSteps: 1` (no automatic tool-call looping). Spec should specify this for Strategy B.

### L-3: Composio Secret Wording
"One global secret for all orgs" → should be "One webhook secret per Composio subscription (Spark uses one shared subscription across orgs)."

### L-4: Composio White-label Requires Own OAuth Apps
Spec implies logo upload is sufficient. Reality: Connect Link branding is easy (logo + title), but OAuth consent screens require custom OAuth apps per toolkit.

### L-5: Missing Session Status Events
Spec only handles `session.error`. Managed Agents also emits `session.status_terminated` (unrecoverable) and `session.status_rescheduled` (transient retry). Add to event handling.

### L-6: `session.outcome_evaluated` vs `span.outcome_evaluation_end`
Both exist in the docs. The spec only references the span event. Clarify which to use (or handle both).

### L-7: Knowledge.md Never Names the Table
`knowledgePages` is named in every other spec but knowledge.md — the canonical knowledge spec — only says "pages table."

### L-8: agents.md References `findings` as Separate Collection
Should reference `knowledgePages (type: "finding")` instead, per the shared data model.

### L-9: knowledge.md K-6 Lists 6 Types, Should Be 7
findings.md adds `finding` as a 7th knowledge page type. K-6 reads as exhaustive.

### L-10: pulse.md References Undefined Tables
`beliefs` and `investigations` tables don't exist in any spec. Need definition or clarification.

### L-11: Custom Tools Not in Spec
Managed Agents supports `{ type: "custom" }` tool definitions with `input_schema`. Could be useful for the computational layer as an alternative to MCP — agent calls custom tool → Convex action executes directly. Not urgent but worth noting.

### L-12: `user.interrupt` Not in Spec
Powerful for steering computational layer investigations. Add to Pipe 3 design.

---

## ✅ Verified Correct (No Changes Needed)

| Claim | Source |
|-------|--------|
| `usageHandler` callback on @convex-dev/agent | docs.convex.dev/agents/usage-tracking |
| `createTool` API and tool context (agent, userId, threadId, messageId) | docs.convex.dev/agents/tools |
| Delta streaming via `saveStreamDeltas: true` | docs.convex.dev/agents/streaming |
| `client.beta.sessions.create({ agent, environment_id })` | platform.claude.com/docs |
| `agent_toolset_20260401` with 8 tools (bash, read, write, edit, glob, grep, web_fetch, web_search) | platform.claude.com/docs/managed-agents/tools |
| Tool configs with `{ name, enabled }` + `default_config` | platform.claude.com/docs/managed-agents/tools |
| ALL 8 SSE event types in spec (agent.message, agent.tool_use, agent.mcp_tool_use, span.model_request_end, session.status_idle with stop_reason, session.error with retry_status, span.outcome_evaluation_end, agent.thread_context_compacted) | platform.claude.com/docs/managed-agents/events-and-streaming |
| Rate limits: 60 creates/min, 600 reads/min | platform.claude.com/docs |
| Research preview: outcomes, multi-agent, memory | platform.claude.com/docs |
| `composio.create(user_id)` with org mapping | docs.composio.dev |
| `POST /api/v3.1/webhook_subscriptions` | docs.composio.dev |
| V3 payload with `metadata.user_id`, `metadata.trigger_slug`, `type: "composio.trigger.message"` | docs.composio.dev |
| HMAC-SHA256 webhook verification with `webhook-signature`, `webhook-id`, `webhook-timestamp` headers | docs.composio.dev |
| `session.mcp.url` and `session.mcp.headers` for MCP integration | docs.composio.dev |
| 4-tool MCP design (spark_search, spark_ask, spark_entity, spark_push) | Architecture analysis |
| Convex-embedded MCP via WebStandardStreamableHTTPServerTransport (stateless mode) | @modelcontextprotocol/sdk v1.29.0 |
| Environment creation with `{ type: "cloud", networking: { type: "unrestricted" } }` | platform.claude.com/docs |
| Strategy B widget markers `[widget:type](toolCallId)` consistent across api.md, chat.md, pulse.md | Cross-spec audit |
| Findings = knowledgePages (type: "finding") consistent across api.md, findings.md, chat.md, pulse.md | Cross-spec audit |

---

## MCP Server Design Notes (from Pipe 5 audit)

The Pipe 5 audit produced especially detailed analysis worth preserving:

1. **4 tools are the right design.** Fewer, composable primitives > 7 specific tools. External LLMs compose better with tight surfaces.
2. **Add structured filters to `spark_search`.** Actor, type, date range filters alongside semantic search. Recovers cheap structured query capability without adding a 5th tool.
3. **`spark_ask` needs tight rate limiting.** 10/min per key (vs 600/min for reads). Each call costs $0.01-0.05 in Claude tokens.
4. **Auth infrastructure is the prerequisite.** Per-org API keys, hashed storage, lookup, revocation — blocks both Pipe 1 and Pipe 5.
5. **Standalone MCP server should coexist** with Convex-embedded endpoint. Many MCP clients still need local stdio.
6. **Build order:** API keys table → Convex MCP handler → spark_search → spark_entity → spark_push → spark_ask → rate limiting.

---

## Detailed Audit Reports

Full per-pipe reports in `/tmp/spark-api-audit/`:
- `audit-pipe2-chat.md` — @convex-dev/agent verification
- `audit-pipe3-4-managed-agents.md` — Managed Agents API verification  
- `audit-pipe5-mcp.md` — MCP server architecture analysis
- `audit-pipe6-composio.md` — Composio integration verification
- `audit-cross-spec.md` — Cross-spec consistency check
