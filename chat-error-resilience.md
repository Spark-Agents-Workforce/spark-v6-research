# Chat Error Recovery & Resilience — V6 Research

> Research date: 2026-04-11
> Context: V5 Spark has known bugs around error handling. This document researches the right patterns for V6.

---

## Table of Contents

1. [V5 Bug Inventory](#v5-bug-inventory)
2. [AI SDK Error Handling Capabilities](#ai-sdk-error-handling)
3. [Convex Agent Error Patterns](#convex-agent-error-patterns)
4. [V5 Code Analysis](#v5-code-analysis)
5. [Graceful Degradation Strategy](#graceful-degradation)
6. [V6 Recommendations](#v6-recommendations)

---

## 1. V5 Bug Inventory {#v5-bug-inventory}

### B1: Silent Backend Failures

**Symptom:** When `streamText` or a tool call fails, the only error handling is a single try/catch around the entire `sendMessageNode` action. If the error happens after streaming has started but before `consumeStream()` resolves, the assistant message may be left in a permanent `pending` or `streaming` state with no error visible to the user.

**Root cause in code** (`convex/agents/nodeActions.ts:110-180`):
```typescript
try {
  // ... setup ...
  const result = await sparkAgent.streamText(ctx, ...);
  generationOrder = result.order;
  await result.consumeStream();
} catch (error) {
  console.error("[agents/nodeActions] Generation failed:", error);
  await recoverGenerationFailure(ctx, args, error, generationOrder);
}
```

The catch block calls `recoverGenerationFailure`, which does two things:
1. Calls `failGeneration` mutation (which calls `abortStream` + `finalizeMessage`)
2. Falls back to `ensureFailedAssistantForPrompt` if the first attempt didn't finalize

**Gaps:**
- No `onError` callback on `streamText` — errors during streaming (mid-stream provider failures, token limit exceeded) only surface when `consumeStream()` rejects
- No `onAbort` callback — abort events aren't distinguishable from errors
- Individual tool execution failures within the agent loop are not caught — if `runOneoffQuery` throws, the entire generation fails
- No timeout configuration on `streamText` — relies entirely on the client-side 30s inactivity timer

### F-002: Stop-then-Resend Race Condition

**Symptom:** User clicks stop, then immediately sends a new message. The stop mutation and the new sendMessage mutation race. Possible outcomes:
1. Stop finalizes the old assistant message, new message proceeds normally (correct)
2. New message's action starts before stop mutation runs, creating two concurrent generation actions for the same thread
3. Stop mutation runs after new generation starts, killing the new generation instead of the old one

**Root cause in code** (`hooks/use-active-chat.tsx:291-315`):
```typescript
const stop = useCallback(async () => {
  // ...
  await failGenerationMutation({
    threadId: chatId,
    ...(typeof activeAssistant.order === "number"
      ? { order: activeAssistant.order }
      : {}),
    reason: "Stopped by user",
  });
}, [...]);
```

The stop mutation targets a specific `order` number, which helps. But:
- The `sendMessage` callback doesn't check if a stop is in flight
- There's no mutex/lock between stop and send operations
- The `isGenerating` guard prevents double-sends during normal streaming, but the state update from stop may not have propagated by the time the user clicks send

### 30-Second Inactivity Timeout

**Symptom:** If no new streaming chunks arrive for 30 seconds, the client auto-fails the generation. This is aggressive — tool calls like `runOneoffQuery` can legitimately take 10-20 seconds, and if the model is "thinking" (reasoning) before responding, 30 seconds of silence is normal.

**Root cause in code** (`hooks/use-active-chat.tsx:356-391`):
```typescript
inactivityTimeoutRef.current = window.setTimeout(() => {
  console.warn("Inactive assistant detected, auto-failing");
  void failGenerationMutation({
    threadId: chatId,
    reason: "Timed out after 30 seconds of inactivity",
  });
}, 30_000);
```

The timeout resets whenever `activeGenerationProgressKey` changes — this is a composite key of the message ID, status, and parts content. So it does reset on new tool call starts, text chunks, etc. But:
- During extended tool execution (e.g., a complex query), there may be no parts updates
- The timeout is a fixed 30s regardless of context (tool calls should get more time)
- It's client-side only — if the tab is backgrounded/throttled, the timer may fire incorrectly
- Multiple tabs open on the same chat could each fire the timeout independently

---

## 2. AI SDK Error Handling Capabilities {#ai-sdk-error-handling}

### streamText Error Surface

The AI SDK provides these error-handling hooks for `streamText`:

#### `onError` callback
Called when an error occurs during streaming. Does **not** stop the stream from throwing — the error still propagates to `consumeStream()`.

#### `onAbort` callback (key finding)
**Called when a stream is aborted via AbortSignal. `onFinish` is NOT called on abort.** This is a critical distinction — V5 has no `onAbort` handler, meaning abort cleanup is entirely dependent on the client-side timeout + failGeneration mutation.

```typescript
const result = streamText({
  model: anthropic('claude-sonnet-4-20250514'),
  prompt: '...',
  onAbort: ({ steps }) => {
    // Persist partial results, cleanup
    console.log('Stream aborted after', steps.length, 'steps');
  },
  onFinish: ({ steps, totalUsage }) => {
    // Normal completion only
  },
});
```

#### `timeout` configuration (key finding for replacing 30s client timer)
The SDK supports granular timeout configuration:
```typescript
const result = streamText({
  model: '...',
  timeout: {
    totalMs: 300_000,    // 5 min total for the entire call
    stepMs: 120_000,     // 2 min per individual LLM call/step
    chunkMs: 45_000,     // 45s between stream chunks (stall detection!)
  },
});
```

- **`chunkMs`** is exactly what V5's 30s client-side inactivity timer is trying to do, but server-side and properly integrated with the SDK. This should **replace** the client-side timeout.
- **`stepMs`** handles individual LLM calls within multi-step tool loops
- **`totalMs`** provides an overall ceiling

#### `maxRetries` (default: 2)
The SDK automatically retries failed LLM API calls up to `maxRetries` times. This covers transient API errors (503, rate limits) without any custom code.

#### Error parts in `fullStream`
The full stream supports typed error parts:
```typescript
for await (const part of fullStream) {
  switch (part.type) {
    case 'error': { /* streaming error */ break; }
    case 'abort': { /* abort event */ break; }
    case 'tool-error': { /* individual tool execution error */ break; }
  }
}
```

The `tool-error` part type is particularly relevant — it means individual tool failures can be surfaced to the model (and thus to the user) without killing the entire generation.

#### Tool result `isError` flag
When a tool's `execute` function throws, the AI SDK can mark the tool result with `isError: true` and pass the error message back to the model. The model can then decide to skip that tool's output, explain the error, or try an alternative approach. This is the foundation for graceful degradation.

---

## 3. Convex Agent Error Patterns {#convex-agent-error-patterns}

### Actions Can't Auto-Retry

Convex mutations and queries are automatically retried on internal errors (they're deterministic). Actions are NOT — they have side effects. The `sendMessageNode` action is an action, so:
- If it fails, Convex won't retry it
- The caller (the `sendMessage` mutation that schedules it) must handle retry logic
- Currently, V5 has zero retry logic — if the action fails, it just calls `recoverGenerationFailure`

### Convex Retrier Component

Convex provides an [Action Retrier](https://convex.dev/components/retrier) component for exactly this case. It wraps unreliable actions with exponential backoff:
- Configurable max failures
- Exponential backoff between retries
- Uses mutations + scheduling for reliability (survives server restarts)

### Convex Workflow Component

For multi-step agent workflows, the [Workflow component](https://convex.dev/components/workflow) provides:
- Durable execution that survives server crashes
- Step-level retry with configurable settings
- Automatic resume from last completed step
- onComplete handler for success/failure notification

### Workpool for Rate Limiting

The [Workpool component](https://convex.dev/components/workpool) provides:
- Configurable concurrency limits
- Async work queue
- Built-in retries
- Success/failure callbacks

### Key Insight: Convex Actions Have a 10-Minute Timeout

Convex actions have a hard 10-minute execution limit. For Spark's chat, this is usually plenty — but if the model enters an extended multi-tool loop (8 steps × 20s each = 160s for tool execution alone, plus LLM thinking time), it could approach this limit. V6 should:
1. Set `stepCountIs(8)` (already done in V5) as the max loop count
2. Add `totalMs` timeout on `streamText` well under 10 minutes (e.g., 5 minutes)
3. Consider the Workflow component for truly long-running agent tasks

---

## 4. V5 Code Analysis {#v5-code-analysis}

### nodeActions.ts — recoverGenerationFailure

```
Line 56-106: recoverGenerationFailure function
```

**What it does:**
1. Extracts error message from the caught error
2. Looks up the prompt message order (if not already known) to find the right assistant message
3. Calls `failGeneration` internal mutation, which:
   - Calls `abortStream` on the Convex agent component (stops any in-progress streaming)
   - Calls `finalizeMessage` with `status: "failed"` and the error reason
4. If `failGeneration` didn't finalize (returns `{ finalized: false }`), falls back to `ensureFailedAssistantForPrompt` which creates a new failed assistant message

**What's good:**
- Two-phase recovery (try to finalize existing message, fall back to creating a failed one)
- Captures the error reason for display to the user
- Handles the case where `generationOrder` isn't known yet

**What's missing:**
- No distinction between recoverable and unrecoverable errors
- No retry logic — every error is immediately terminal
- No partial result preservation — if the stream produced 3 widgets and then failed on the 4th tool call, all output is discarded
- `recoverGenerationFailure` itself can fail (the catch-of-catch on line 104 just logs)
- No telemetry/metrics on failure types — can't track whether failures are transient API issues vs. actual bugs

### mutations.ts — failGenerationHandler

```
Line 106-160: failGenerationHandler
```

**What it does:**
1. Calls `abortStream` to cancel in-flight streaming on the agent component
2. Finds the pending assistant message
3. Calls `finalizeMessage` with failed status

**Race condition risks:**
- `abortStream` can fail if the stream doesn't exist (caught with console.error)
- `finalizeMessage` can fail if another mutation already finalized it (caught with console.error)
- Both failures are swallowed — the function returns `{ finalized: false }` which triggers the fallback

### use-active-chat.tsx — Client-Side Error State Machine

The client has these error-related states:

```
status: "pending" | "streaming" | "success" | "failed"
derivedStatus: "streaming" | "submitted" | "error" | "ready"
```

**State derivation logic:**
1. If any message is `streaming` → `"streaming"`
2. If any message is `pending` or `streaming` → `"submitted"`
3. If last message is `failed` AND the error text is NOT a user-stop reason → `"error"`
4. Otherwise → `"ready"`

**User-stop detection:**
```typescript
const USER_STOP_REASONS = ["Stopped by user", "User stopped generation"];
```
If the last failed message's error text contains one of these strings, it's NOT treated as an error. Smart — but fragile (string matching on error messages).

**Inactivity timeout mechanics:**
The timeout fires 30s after the last change to `activeGenerationProgressKey`, which is:
```
`${messageId}:${status}:${partsKey}`
```
Where `partsKey` concatenates all part types, text lengths, tool states, and outputs. So ANY change to the message parts resets the timer. But during a long tool execution where no parts update happens (the tool is running server-side), the timer counts down.

**Navigation guard:**
When the user navigates to a different chat, `ActiveChatNavigationGuard` calls `stopGeneration` on the previous chat. This is good — prevents orphaned generations. But it's fire-and-forget (`.catch` just logs).

---

## 5. Graceful Degradation Strategy {#graceful-degradation}

### The Question

> If a tool call fails mid-report, should the AI skip that widget and continue? Should it retry? Should it show a partial report with an error indicator?

### Recommendation: Skip-and-Annotate with Optional Retry

The right pattern is a **layered strategy** depending on the failure type:

#### Layer 1: Tool-Level Try/Catch (individual tool resilience)

Wrap each tool's `execute` function in try/catch. On failure, return a structured error result rather than throwing:

```typescript
execute: async (ctx, args) => {
  try {
    const result = await ctx.runQuery(...);
    return { data: result, widget: args.widget, title: args.title };
  } catch (error) {
    return {
      error: true,
      errorType: classifyError(error), // "transient" | "query_error" | "timeout" | "permission"
      message: error instanceof Error ? error.message : "Query failed",
      widget: args.widget,
      title: args.title,
    };
  }
}
```

**Why this works:** The AI SDK passes tool results back to the model. If the model sees `{ error: true, message: "Query timed out" }`, it can:
- Tell the user "I couldn't load commit velocity data right now, but here's what I found from the other queries..."
- Decide to retry the query with a simpler approach
- Skip the widget and note the gap

This keeps the model in control of recovery decisions — which is what you want from an AI assistant.

#### Layer 2: Widget Error States (client-side graceful rendering)

On the client, widgets should handle error results gracefully:

```typescript
// In the widget dispatcher
if (toolResult.error) {
  return <WidgetError 
    title={toolResult.title}
    message={toolResult.message}
    errorType={toolResult.errorType}
    onRetry={() => regenerateToolCall(toolCallId)}
  />;
}
```

This shows a visible error indicator in-place — the user sees "Widget X failed to load" rather than the entire message dying. The rest of the report renders normally around it.

#### Layer 3: Model-Guided Recovery

Add instructions to the brain prompt:

```
When a tool call returns an error result:
- For transient errors: acknowledge the gap and continue with available data
- For query errors: try a simpler query approach if possible
- Never retry the exact same tool call more than once
- Always tell the user which data couldn't be loaded
```

This leverages the model's judgment. It won't blindly retry — it'll adapt its approach.

#### Layer 4: Server-Side Timeouts (replace client-side timer)

Use the AI SDK's built-in timeout instead of the 30s client timer:

```typescript
const result = await sparkAgent.streamText(ctx, threadConfig, promptConfig, {
  // ... existing config ...
  timeout: {
    totalMs: 300_000,   // 5 min overall ceiling
    stepMs: 90_000,     // 90s per LLM step (thinking + generation)
    chunkMs: 60_000,    // 60s between chunks (stall detection)
  },
});
```

**Why 60s for chunkMs instead of 30s:** Tool executions can legitimately take 20-30 seconds. A 60s chunk timeout gives enough room for:
- Tool execution (up to 30s)
- Model thinking/reasoning (up to 30s between visible output)
- Network jitter

The client-side timer becomes a **fallback** only — set to 120s or longer, catching cases where the server-side timeout somehow fails to fire.

### What NOT To Do

1. **Don't auto-retry at the action level.** The Convex Retrier component is designed for idempotent actions. `sendMessageNode` is not idempotent — retrying it could create duplicate messages or duplicate tool calls with external side effects.

2. **Don't silently swallow tool errors.** The user needs to know when data is missing. A partial report with a gap annotation is better than a complete-looking report with missing data.

3. **Don't fail the entire generation on a single tool error.** This is V5's worst behavior — one bad query kills the whole response. The model should keep going.

4. **Don't put retry buttons on individual widgets that re-run the entire generation.** If a widget fails, a retry button should regenerate just that tool call, not the whole message. (This is harder to implement but much better UX.)

---

## 6. V6 Recommendations {#v6-recommendations}

### Priority 1: Server-Side Timeout (replaces B1 + 30s timer)

**What:** Add `timeout` config to `streamText` call. Remove or extend client-side inactivity timer to 120s as a backstop.

**Where:** `convex/agents/nodeActions.ts` → `sparkAgent.streamText()` options

**Config:**
```typescript
timeout: {
  totalMs: 300_000,
  stepMs: 90_000,
  chunkMs: 60_000,
}
```

**Impact:** Eliminates false-positive timeout kills during tool execution. Provides proper stall detection server-side.

### Priority 2: Tool-Level Error Boundaries (fixes B1 for tool calls)

**What:** Wrap each tool's `execute` in try/catch, return structured error objects instead of throwing.

**Where:** `convex/agents/spark.ts` — every tool's `execute` function

**Pattern:**
```typescript
execute: async (ctx, args) => {
  try {
    // existing logic
  } catch (error) {
    return {
      error: true,
      errorType: classifyError(error),
      message: error.message,
      widget: args.widget,  // preserve widget type for error UI
      title: args.title,    // preserve title for error UI
    };
  }
}
```

**Impact:** Individual tool failures don't kill the generation. Model gets error context and can adapt.

### Priority 3: onAbort + onError Callbacks (fixes abort handling)

**What:** Add `onAbort` and `onError` callbacks to `streamText`.

**Where:** `convex/agents/nodeActions.ts`

**Pattern:**
```typescript
const result = await sparkAgent.streamText(ctx, threadConfig, promptConfig, {
  onAbort: async ({ steps }) => {
    // Log abort with step count for debugging
    console.log(`[agents] Stream aborted after ${steps.length} steps`);
    // The Convex agent component should handle message finalization
    // But if it doesn't, recoverGenerationFailure is the fallback
  },
  onError: (error) => {
    console.error('[agents] Stream error:', error);
    // Error still propagates to consumeStream() catch block
  },
});
```

**Impact:** Proper distinction between abort (user-initiated or timeout) and error (provider failure).

### Priority 4: Stop-Send Mutex (fixes F-002)

**What:** Prevent concurrent stop and send operations on the same thread.

**Where:** `hooks/use-active-chat.tsx`

**Pattern:**
```typescript
const operationLockRef = useRef(false);

const stop = useCallback(async () => {
  if (operationLockRef.current) return;
  operationLockRef.current = true;
  try {
    await failGenerationMutation({ ... });
    // Wait for the message status to actually update before unlocking
    // This could be a subscription check or a brief delay
  } finally {
    operationLockRef.current = false;
  }
}, [...]);

const sendMessage = useCallback(async (message) => {
  if (operationLockRef.current) {
    // Queue the message to send after the lock releases, or show a toast
    return;
  }
  // ... existing logic
}, [...]);
```

**Alternative (better):** Use a state machine for chat operations:
```
ready → sending → streaming → ready
ready → sending → streaming → stopping → ready
ready → sending → error → ready
```

Each transition is guarded — you can't go from `stopping` to `sending` without passing through `ready` first.

### Priority 5: Widget Error States (client-side graceful degradation)

**What:** Create a `<WidgetError>` component. Update the widget dispatcher to handle error results.

**Where:** `components/observatory/WidgetError.tsx` + widget dispatcher

**Pattern:**
```tsx
function WidgetError({ title, message, errorType }) {
  return (
    <div className="border border-destructive/20 bg-destructive/5 rounded-lg p-4">
      <div className="flex items-center gap-2 text-destructive">
        <AlertCircle className="h-4 w-4" />
        <span className="font-medium">{title}</span>
      </div>
      <p className="text-sm text-muted-foreground mt-1">{message}</p>
      {errorType === 'transient' && (
        <button className="text-xs text-primary mt-2">Try again</button>
      )}
    </div>
  );
}
```

### Priority 6: Brain Prompt Error Instructions

**What:** Add error-handling guidance to the brain prompt so the model handles tool errors gracefully.

**Where:** Brain config seed or runtime prompt concatenation

**Addition:**
```
## Error Handling
When a tool call returns an error result ({ error: true }):
- Acknowledge the missing data explicitly to the user
- Continue with other available data — don't stop the report
- For transient errors, suggest the user can ask again
- Never retry the exact same failed tool call with identical parameters
- If all tool calls fail, explain what went wrong honestly
```

### Priority 7: Error Classification + Telemetry

**What:** Classify errors by type (transient, query, timeout, auth, unknown) and log them to a table.

**Where:** New `convex/agents/errorClassification.ts` utility

**Types:**
```typescript
type ErrorType = 
  | "transient"       // API 503, rate limit, network blip
  | "query_error"     // Bad SQL/query syntax, no results
  | "timeout"         // Exceeded time limit
  | "permission"      // Auth/org scope error
  | "model_refusal"   // Model refused the request
  | "unknown";        // Unclassified
```

**Value:** Enables dashboarding on error types, identifying systemic issues (e.g., "80% of errors this week are transient API failures — maybe switch providers").

---

## Summary: V5 → V6 Error Handling Delta

| Concern | V5 Behavior | V6 Target |
|---------|-------------|-----------|
| Tool call failure | Kills entire generation | Returns error result, model continues |
| Stream stall | 30s client timer auto-fails | Server-side `chunkMs: 60s`, client fallback at 120s |
| User stop | Direct mutation, race with send | State machine prevents concurrent stop+send |
| Backend crash | `recoverGenerationFailure` or orphaned pending msg | `onAbort` + `onError` + recovery mutation |
| Abort vs error | No distinction | `onAbort` for aborts, `onError` for errors |
| Partial results | Discarded on failure | Preserved — widgets render, failed one shows error |
| Retry | None | SDK `maxRetries: 2` for API calls; tool-level skip-and-continue |
| Timeout config | None on streamText | `totalMs`, `stepMs`, `chunkMs` |
| Error visibility | Console.error only | Classified, logged to table, dashboardable |
