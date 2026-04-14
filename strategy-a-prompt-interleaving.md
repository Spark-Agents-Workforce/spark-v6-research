# Strategy A: Prompt-Driven Interleaving Research

**Date:** 2026-04-11  
**Status:** Research complete  
**Question:** Can we reliably get Claude to produce `[text → widget → text → widget → text]` via prompting?

---

## TL;DR

**Prompting alone is unreliable.** Claude naturally batches all tool calls in a single generation step, then writes text after. However, combining a system prompt instruction with `disableParallelToolUse: true` (an Anthropic API parameter) achieves reliable interleaving at the cost of increased latency and token usage. This is the recommended approach for Strategy A.

---

## 1. How Claude Generates Tool Calls (API-Level Behavior)

### Single-step content blocks

A Claude response contains a `content` array of typed blocks. Claude CAN produce both `text` and `tool_use` blocks in the same response:

```json
{
  "stop_reason": "tool_use",
  "content": [
    { "type": "text", "text": "I'll check the current weather for you." },
    { "type": "tool_use", "id": "toolu_01...", "name": "get_weather", "input": { "location": "SF" } }
  ]
}
```

**Critical constraint:** Within a single generation step, Claude always produces text blocks FIRST, then tool_use blocks. It does NOT produce `[text, tool_use, text, tool_use]` within one step. This is a fundamental model behavior, not an API limitation. The API schema technically allows interleaved blocks, but the model never generates them that way.

### Multi-step behavior (the interleaving mechanism)

The AI SDK's `stopWhen: stepCountIs(N)` (or `maxSteps`) creates an agentic loop:

```
Step 1: Claude generates → [text₁, tool_call_A, tool_call_B]  → tools execute
Step 2: Claude receives results → [text₂, tool_call_C]        → tools execute
Step 3: Claude receives results → [text₃]                     → end_turn
```

The user sees: `text₁ → widgetA → widgetB → text₂ → widgetC → text₃`

This multi-step loop is **the only mechanism** for interleaving text between tool calls. Within a single step, text and tool calls cannot be interleaved.

### The batching problem

When Claude needs multiple tools, it naturally batches them in one step:

```
Step 1: [text₁, tool₁, tool₂, tool₃]  → all tools execute
Step 2: [text₂]                        → end
```

User sees: `text₁ → widget₁ → widget₂ → widget₃ → text₂`

This is exactly the problem: all widgets clumped together, then all narrative at the end.

---

## 2. What V5 Already Does

The current Spark V5 brain config prompt (in `convex/brainConfigSeed.ts`, line 337) already attempts interleaving:

> *"Work progressively: query ONE data source, write your analysis with the chart inline, then query the next thing if needed. Build the narrative step by step — each chart appears woven into your text at the moment you discuss it. Do NOT batch all queries first then write — the human reads your output as a stream and charts should appear as you reference them."*

The agent definition in `convex/agents/spark.ts` uses `stopWhen: stepCountIs(8)`, enabling up to 8 tool call round-trips. The model is `claude-opus-4-6`.

**V5 does NOT set `disableParallelToolUse`.** This means the prompt instruction is competing against Claude's natural batching behavior — and losing on complex queries.

---

## 3. The `disableParallelToolUse` API Parameter

Anthropic provides a dedicated API parameter: `disable_parallel_tool_use: true` in the `tool_choice` field.

**Effect:** Claude calls **at most one tool per step** (when `tool_choice.type` is `auto`) or **exactly one tool per step** (when `tool_choice.type` is `any` or `tool`).

**AI SDK support:** The `@ai-sdk/anthropic` provider exposes this as:

```typescript
providerOptions: {
  anthropic: {
    disableParallelToolUse: true
  }
}
```

**Convex Agent compatibility:** The `@convex-dev/agent` `streamText` wrapper spreads all args to the AI SDK's `streamText`, including `providerOptions`. Verified in the source — this works.

### Result with `disableParallelToolUse: true` + multi-step

```
Step 1: [text₁, tool₁]  → execute
Step 2: [text₂, tool₂]  → execute
Step 3: [text₃, tool₃]  → execute
Step 4: [text₄]         → end
```

User sees: `text₁ → widget₁ → text₂ → widget₂ → text₃ → widget₃ → text₄`

**This is the exact interleaving pattern we want.**

---

## 4. Implementation in Spark V6

### Option A: providerOptions at call site (simplest)

In `convex/agents/nodeActions.ts`, pass providerOptions through to `streamText`:

```typescript
const result = await sparkAgent.streamText(
  { ...ctx, orgId: args.orgId },
  { threadId: args.threadId, userId: args.userId },
  {
    promptMessageId: args.promptMessageId,
    system: fullSystem,
    providerOptions: {
      anthropic: {
        disableParallelToolUse: true,
      },
    },
  },
  {
    saveStreamDeltas: {
      chunking: "word",
      throttleMs: 100,
    },
  },
);
```

### Option B: prepareStep for dynamic control

Use `prepareStep` to conditionally disable parallel tool use based on step number:

```typescript
prepareStep: ({ stepNumber }) => {
  // Disable parallel tool use on all steps to enforce interleaving
  return {
    providerOptions: {
      anthropic: {
        disableParallelToolUse: true,
      },
    },
  };
},
```

This approach allows dynamic behavior (e.g., allow parallel on step 1 for initial data gathering, enforce sequential on later steps).

### System prompt instruction (keep and strengthen)

The V5 prompt instruction should be kept and slightly refined:

```
## Response Pattern

Build your response progressively — one tool call at a time:

1. Write a brief intro or context sentence
2. Call ONE tool to fetch data
3. Write analysis of that data, referencing the chart/widget
4. If more data is needed, call ONE more tool
5. Write analysis of the new data
6. Conclude with synthesis

NEVER batch multiple tool calls together. The user reads your response as a stream — each chart should appear exactly where you discuss it, woven into your narrative.
```

---

## 5. Risks and Trade-offs

### Latency (HIGH risk)

Each tool call is a separate round-trip: `LLM call → tool execute → LLM call`. For a query needing 3 tools:
- **With parallel (current V5):** 1 LLM call + 3 parallel tool executions + 1 LLM call = ~2 LLM latencies + tool time
- **With sequential:** 3 LLM calls + 3 sequential tool executions + 1 final LLM call = ~4 LLM latencies + tool time

This roughly doubles response time for multi-tool queries. However, because the user sees text streaming between each tool call, **perceived latency may feel lower** even though total time is higher.

### Token cost (MEDIUM risk)

Each step re-sends the full conversation history. For step N, the input includes all prior text, tool calls, and tool results. A 4-step response could cost ~2-3x the input tokens of a 2-step response. With `claude-opus-4-6` pricing, this adds up.

**Mitigation:** The Anthropic `contextManagement` feature (available via AI SDK providerOptions) can clear old tool uses. The V6 architecture should consider this for longer conversations.

### Prompt compliance drift (MEDIUM risk)

Even with `disableParallelToolUse`, Claude can still:
- Choose to call zero tools and just write text about all topics (rare but possible)
- Write very little text between tool calls (just "Let me check that..." boilerplate)
- Front-load all analysis after the last tool rather than distributing it

The system prompt instruction helps, but cannot guarantee rich narrative between each widget.

### Legitimate parallel use cases (LOW risk)

Some queries genuinely benefit from parallel tool calls:
- "Compare Kevin and Dominic's output this week" → two queries should run simultaneously
- "Show me goals AND live sessions" → independent data

With `disableParallelToolUse`, these become sequential. The user experience is actually fine (they see Kevin's data, then Dominic's data with narrative between), but total response time increases.

### Streaming UX considerations

The Convex Agent saves deltas with `{ chunking: "word", throttleMs: 100 }`. Tool call results appear as complete widgets when the tool finishes executing. Between steps, there's a gap (LLM processing time) where nothing streams. The UI should show a loading state or typing indicator during these gaps.

---

## 6. Findings Summary

| Approach | Reliable? | Complexity | Latency | Cost |
|----------|-----------|------------|---------|------|
| **Prompt only** (current V5) | ❌ Unreliable — Claude batches despite instruction | Low | Low | Low |
| **`disableParallelToolUse` only** | ⚠️ Works mechanically, but text quality between steps varies | Low | High | Medium |
| **Prompt + `disableParallelToolUse`** | ✅ Best reliability for single-tool-per-step interleaving | Low | High | Medium |
| **`prepareStep` + dynamic control** | ✅ Most flexible, can tune per-step | Medium | Tunable | Tunable |

### Recommendation

**Use `disableParallelToolUse: true` combined with the refined system prompt.** This is the correct Strategy A implementation:

1. The API parameter removes Claude's ability to batch tool calls
2. The multi-step loop (already at `stepCountIs(8)`) naturally creates the interleaving
3. The system prompt instruction guides Claude to write substantive narrative between each tool call

**The main trade-off is latency.** For V6, this is acceptable because:
- Users see incremental results (text, then widget, then text) rather than waiting for everything
- The perceived experience is more conversational and explanatory
- The alternative (batched widgets + text dump) feels worse even though it's technically faster

### What the system prompt instruction should look like

```
## Response Flow

You respond to data questions progressively, alternating between narrative and visualization:

1. Write 1-2 sentences of context or your initial take
2. Call exactly ONE tool (runOneoffQuery, searchKnowledge, etc.)
3. After receiving the result, write 2-3 sentences analyzing what the data shows
4. If more data would strengthen your answer, call ONE more tool
5. Analyze the new data in context of what you already showed
6. Synthesize with a brief conclusion

Each chart/widget should appear RIGHT where you discuss it — readers see your response streaming, and a chart after your setup sentence creates a natural reading flow. Never batch multiple tool calls. Never save all your analysis for after the last widget.
```

---

## 7. Open Questions for Strategy B/C

If Strategy A's latency penalty is unacceptable, alternative approaches include:

- **Strategy B: Client-side reordering** — Let Claude batch tool calls, but have the frontend reorder the rendered output to interleave text fragments with widgets. Requires splitting Claude's text output into sections and mapping them to tool results.
- **Strategy C: Post-processing pipeline** — Run a lightweight model to insert narrative commentary between widgets after all tool results are in.
- **Strategy D: Hybrid** — Use `disableParallelToolUse` only when 2+ tools are predicted, based on query analysis. Simple questions get the fast path.

These are separate research tracks.
