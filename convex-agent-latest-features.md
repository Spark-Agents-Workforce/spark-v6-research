# @convex-dev/agent — Feature Audit for Spark V6

**Date:** 2026-04-11
**Current version in V5:** 0.6.1 (latest on npm — we're up to date)
**AI SDK:** v6 (aligned — 0.6.x tracks AI SDK v6)

## Summary

V5 already runs on 0.6.1, the latest release. There is no version upgrade needed. However, V5 uses only a fraction of the framework's capabilities. V6 should adopt several features that V5 leaves on the table: `contextHandler`, `usageHandler`, `rawRequestResponseHandler`, tool approval, `useUIMessages` with streaming status, `SmoothText`, rate limiting, and the playground.

---

## 1. What V5 Uses Today

| Feature | How V5 Uses It |
|---------|---------------|
| `Agent` class | Single `sparkAgent` with custom `SparkCtx` (orgId) |
| `createTool` | 7 tools with typed `MyCtx` (ToolCtx + SparkCtx) |
| `createThread` / `saveMessage` | Mutation-first pattern: save prompt in mutation, schedule action |
| `continueThread` | Not used — V5 passes `{ threadId }` directly |
| `streamText` + `saveStreamDeltas` | Two paths: (1) nodeActions uses `{ chunking: "word", throttleMs: 100 }` for async streaming, (2) httpAction uses `{ returnImmediately: true }` + `toUIMessageStreamResponse()` |
| `listUIMessages` + `syncStreams` | Query layer correctly composes both |
| `abortStream` | Used in `failGeneration` mutation |
| `stopWhen: stepCountIs(8)` | On agent definition |
| `vStreamArgs` | Exposed in query args |
| Thread auth | Manual `requireOwnedThread` pattern |

### What V5 Does NOT Use

- `contextHandler` — no context filtering/enrichment
- `usageHandler` — no token tracking
- `rawRequestResponseHandler` — no request/response logging
- `contextOptions` — uses defaults (100 recent, no search)
- `textEmbeddingModel` — no vector search on messages
- `needsApproval` / tool approval flow (new in 0.6.0)
- `useUIMessages` hook (uses custom hook instead)
- `SmoothText` / `useSmoothText`
- `optimisticallySendMessage`
- `Workflow` component integration
- Rate limiting
- File/image support in messages
- Playground API
- `DeltaStreamer` (used internally, not directly)

---

## 2. Key Features V6 Should Adopt

### 2.1 `contextHandler` — Custom Context Assembly ⭐ HIGH PRIORITY

**What:** A callback that controls exactly which messages are sent to the LLM. Receives `{ search, recent, inputMessages, inputPrompt, existingResponses, allMessages }` and returns the final `ModelMessage[]`.

**Why V6 needs it:** V5 concatenates `brainPrompt + liveContext + schemaContext + widgetCatalog` as the `system` param. With `contextHandler`, V6 can:
- Inject org-specific context (team roster, active goals) as structured messages
- Filter out irrelevant search results
- Add few-shot examples for widget selection
- Summarize long thread histories
- Pull in messages from related threads (e.g., a parent briefing thread)

**Pattern:**
```ts
const sparkAgent = new Agent<SparkCtx>(components.agent, {
  contextHandler: async (ctx, args) => {
    const orgContext = await buildOrgContext(ctx, ctx.orgId);
    const fewShot = getWidgetFewShotExamples();
    return [
      ...fewShot,
      ...args.recent,
      ...orgContext,
      ...args.inputMessages,
      ...args.inputPrompt,
      ...args.existingResponses,
    ];
  },
});
```

### 2.2 `usageHandler` — Token Cost Tracking ⭐ HIGH PRIORITY

**What:** Callback fired after every LLM call with `{ userId, threadId, agentName, model, provider, usage, providerMetadata }`.

**Why V6 needs it:** Observatory already has cost analysis tools. Capturing per-call token usage in a Convex table enables:
- Per-user/per-org billing
- Cost dashboards (Spark eating its own dog food)
- Anomaly detection (runaway tool loops)
- Model comparison

**Pattern:**
```ts
usageHandler: async (ctx, args) => {
  await ctx.runMutation(internal.usage.insertRaw, {
    orgId: ctx.orgId,
    userId: args.userId,
    agentName: args.agentName,
    model: args.model,
    provider: args.provider,
    usage: args.usage,
  });
},
```

### 2.3 Tool Approval (`needsApproval`) — NEW IN 0.6.0 ⭐ MEDIUM

**What:** Tools can declare `needsApproval: true` (or a function). When the LLM calls one, execution pauses until `agent.approveToolCall()` or `agent.denyToolCall()` is called. Unresolved approvals are auto-denied when a new generation starts.

**Why V6 should consider it:** The `addKnowledgeItem` and `runOneoffQuery` tools write data. Tool approval adds a human-in-the-loop gate for destructive or expensive operations. Could be opt-in per tool.

**Pattern:**
```ts
const addKnowledgeItem = createTool({
  // ...
  needsApproval: true, // or (ctx, args) => args.pageType === "decision"
});
// Client subscribes to pending approvals, shows approve/deny UI
// Server: agent.approveToolCall(ctx, { toolCallId })
```

### 2.4 `rawRequestResponseHandler` — LLM Debugging ⭐ MEDIUM

**What:** Callback with the raw request/response from the LLM provider. For logging, observability, replay.

**Why V6 needs it:** Observatory is literally an observability product. Capturing raw LLM interactions enables:
- Prompt debugging
- Latency tracking per LLM call
- Regression detection (same prompt, different output)
- Log streaming to Axiom/Datadog

**Pattern:**
```ts
rawRequestResponseHandler: async (ctx, { request, response }) => {
  await ctx.runMutation(internal.debug.logLlmCall, {
    request: JSON.stringify(request).slice(0, 10000),
    response: JSON.stringify(response).slice(0, 10000),
    timestamp: Date.now(),
  });
},
```

### 2.5 `useUIMessages` with Streaming Status ⭐ HIGH PRIORITY

**What:** The `useUIMessages` hook from `@convex-dev/agent/react` returns UIMessages with `status` ("streaming" | "pending" | "success" | "failed"), `agentName`, `order`, `stepOrder`, and `key`. Supports `stream: true` for delta-based streaming.

**Why V6 needs it:** V5 uses a custom `useChat` hook that reimplements much of this. V6 should adopt the framework's hook directly:
- `message.status === "streaming"` for loading indicators
- `message.agentName` for multi-agent display
- Proper pagination via `loadMore`
- Built-in delta synchronization

**Pattern:**
```tsx
const { results, status, loadMore } = useUIMessages(
  api.agents.queries.getThreadMessages,
  { threadId },
  { initialNumItems: 20, stream: true },
);
```

### 2.6 `SmoothText` / `useSmoothText` ⭐ MEDIUM

**What:** Text smoothing for streaming responses. Adapts speed to match incoming rate. `startStreaming` option for conditional activation.

**Why V6 needs it:** Replaces any custom typing animation. One-liner integration.

**Pattern:**
```tsx
import { useSmoothText } from "@convex-dev/agent/react";

function MessageBubble({ message }) {
  const [visibleText] = useSmoothText(message.text, {
    startStreaming: message.status === "streaming",
  });
  return <div>{visibleText}</div>;
}
```

### 2.7 `optimisticallySendMessage` ⭐ MEDIUM

**What:** Optimistic update helper for mutations. Shows user message immediately in the message list.

**Why V6 needs it:** V5 has a custom optimistic update. The framework version handles both MessageDoc and UIMessage formats.

**Pattern:**
```tsx
const sendMessage = useMutation(api.agents.mutations.sendMessage)
  .withOptimisticUpdate(
    optimisticallySendMessage(api.agents.queries.getThreadMessages)
  );
```

### 2.8 `contextOptions` — Hybrid Search ⭐ MEDIUM

**What:** Configure `textSearch`, `vectorSearch`, `recentMessages`, `searchOtherThreads`, and `messageRange` for context assembly.

**Why V6 should use it:**
- `textSearch: true` for finding relevant past tool results
- `vectorSearch: true` with `textEmbeddingModel` for semantic thread memory
- `searchOtherThreads: true` for cross-thread memory (same user's past conversations)
- `recentMessages: 50` (tune down from default 100 for cost)

Requires setting `textEmbeddingModel` on the Agent:
```ts
textEmbeddingModel: openai.embedding("text-embedding-3-small"),
contextOptions: {
  recentMessages: 50,
  searchOptions: {
    limit: 10,
    textSearch: true,
    vectorSearch: true,
    messageRange: { before: 2, after: 1 },
  },
},
```

### 2.9 Rate Limiting ⭐ LOW (but consider for multi-tenant)

**What:** Integrates with `@convex-dev/rate-limiter` component. Fixed-window for message frequency, token-bucket for token usage. Client-side `useRateLimit` hook shows countdown.

**Why V6 might need it:** Multi-tenant product — prevents one org from consuming all LLM capacity. Per-user rate limits prevent abuse. Built-in patterns for both message-rate and token-rate limiting with reservation system for over-budget requests.

### 2.10 Playground API ⭐ LOW (but useful for debugging)

**What:** `definePlaygroundAPI` exposes agents for the Convex agent playground. Inspect prompts, context, message metadata, streaming state.

**Why V6 should add it:** Free debugging tool. Takes ~5 lines to set up.

```ts
import { definePlaygroundAPI } from "@convex-dev/agent";
export const { listAgents, chat, listThreads, ... } = definePlaygroundAPI(
  components.agent,
  [sparkAgent],
);
```

### 2.11 Workflows for Multi-Step Operations ⭐ CONSIDER FOR LATER

**What:** Durable, retryable, resumable workflows using `@convex-dev/workflow`. Each step is recorded and replayed on failure.

**Why V6 might need it later:** Complex operations like "analyze all sessions from last week, generate briefing, update knowledge base" could benefit from workflow durability. But adds complexity — consider only when Spark has multi-step autonomous operations.

### 2.12 `continueThread` Pattern ⭐ LOW

**What:** Returns a `Thread` object with convenience methods (`thread.generateText()`, `thread.streamText()`, etc.) instead of passing `{ threadId }` everywhere.

**Current V5:** Passes `{ threadId, userId }` to each call. Works fine but slightly more verbose.

---

## 3. What's NOT in the Library (Custom Build Required)

These V6 features cannot come from @convex-dev/agent:

| Feature | Status |
|---------|--------|
| Brain config from DB | V5 already does this (brainConfigModel) |
| Schema context injection | V5 already does this (schema.meta.ts) |
| Org-scoped tools with custom ctx | V5 already does this (SparkCtx) |
| Widget rendering from tool results | Custom — framework has no widget concept |
| Multi-brain routing | Custom — framework routes by Agent, not by prompt |

---

## 4. Migration Considerations

Since V5 is already on 0.6.1, there is **no version migration**. The work is purely additive — adopting features the framework offers that V5 doesn't use.

### Breaking changes already handled in 0.6.0:
- ✅ `parameters` → `inputSchema` in `createTool` (V5 already uses `inputSchema`)
- ✅ AI SDK v6 types (V5 already on v6)
- ✅ `stopWhen` instead of `maxSteps` (V5 already uses `stopWhen`)

### One API difference to note:
- V5 uses `convexAgent.createTool<InputType, OutputType, MyCtx>()` with explicit generics. The framework supports this but the docs show the simpler `createTool({ args: z.object(...) })` pattern. Both work.

---

## 5. Recommended V6 Adoption Order

| Priority | Feature | Effort | Impact |
|----------|---------|--------|--------|
| 1 | `contextHandler` | Medium | High — replaces string-concat system prompt with structured context |
| 2 | `useUIMessages` + `stream: true` | Medium | High — replaces custom chat hook, gets status/streaming for free |
| 3 | `usageHandler` | Low | High — per-call token tracking, enables cost dashboard |
| 4 | `SmoothText` | Low | Medium — polish, one-liner |
| 5 | `optimisticallySendMessage` | Low | Medium — replaces custom optimistic update |
| 6 | `rawRequestResponseHandler` | Low | Medium — LLM observability |
| 7 | Tool approval for write tools | Medium | Medium — human-in-the-loop for KB writes |
| 8 | `contextOptions` + vector search | Medium | Medium — cross-thread memory |
| 9 | Rate limiting | Medium | Low-Medium — multi-tenant protection |
| 10 | Playground API | Low | Low — free debugging tool |

---

## 6. Key Patterns for V6 Architecture

### Streaming: Async-first with Delta Streaming
V5's `nodeActions.ts` pattern is correct: save prompt in mutation → schedule action → `streamText` with `saveStreamDeltas` → client subscribes via `syncStreams`. V6 should keep this pattern.

The `{ chunking: "word", throttleMs: 100 }` config in V5 is reasonable. Options:
- `chunking: "line"` — for code-heavy responses
- `chunking: "word"` — for natural language (current)
- Custom regex — for widget JSON boundaries

### Thread Management: Mutation-First
V5's pattern of `saveMessage` in mutation → `scheduler.runAfter(0, ...)` → action generates is the recommended best practice. Keep it.

### Multi-Agent Threads
The framework supports multiple agents writing to the same thread. V6 could use this for:
- Spark (chat) + Synthesizer (background analysis) sharing a thread
- `agentName` on each message distinguishes who said what

### Human Agent Pattern
`saveMessage` with `role: "assistant"` and custom `agentName` allows human messages in agent threads. Useful if a human admin needs to inject context into a Spark conversation.
