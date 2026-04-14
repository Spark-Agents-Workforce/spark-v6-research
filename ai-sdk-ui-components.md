# AI SDK UI Components & AI Elements — V6 Chat Research

**Date:** 2026-04-11
**Context:** Researching what the Vercel AI SDK provides natively so Spark V6 doesn't rebuild what exists.
**SDK Versions:** AI SDK 5.x (stable) → AI SDK 6.x (latest, Dec 2025). AI Elements released Aug 2025.

---

## Executive Summary

The AI SDK ecosystem has matured dramatically since V5 was built. Two major developments:

1. **AI SDK 5.0+** redesigned `useChat` with a parts-based message model, transport architecture, typed tool invocations, and native reasoning/sources/file support.
2. **AI Elements** (Aug 2025) is an official component library — 40+ production-ready React components built on shadcn/ui specifically for AI interfaces.

**Bottom line:** V6 should adopt AI Elements as the component foundation and lean heavily on the SDK's native parts rendering. Most of V5's 14 custom AI Element components (Observatory widgets) can ride on top of AI Elements' primitives rather than rebuilding chat chrome from scratch.

---

## 1. useChat Hook — What's New Since V5

### Architecture Changes (SDK 5.0+)
- **Transport-based architecture** — `DefaultChatTransport`, `TextStreamChatTransport`, `DirectChatTransport` (agent ↔ UI without HTTP)
- **No longer manages input state** — you own `useState` for the input; `useChat` gives you `sendMessage()` instead of `handleSubmit` + `input`
- **Parts-based messages** — `message.parts[]` is the canonical way to render. Each part is typed: `text`, `reasoning`, `source-url`, `source-document`, `file`, `tool-{name}`, `dynamic-tool`, `step-start`
- **Typed tool parts** — tools are rendered as `case 'tool-getWeather':` with state machine: `input-streaming` → `input-available` → `output-available` / `output-error` / `approval-requested`

### Key Returns from useChat
| Return | Purpose |
|--------|---------|
| `messages` | `UIMessage[]` with `.parts`, `.status`, `.metadata` |
| `sendMessage` | Send message with text + optional files + metadata |
| `regenerate` | Regenerate last or specific message by ID |
| `stop` | Abort streaming |
| `status` | `'submitted' \| 'streaming' \| 'ready' \| 'error'` |
| `error` | Error object |
| `setMessages` | Local state manipulation |
| `addToolOutput` | Provide tool results (replaces old `addToolResult`) |
| `addToolApprovalResponse` | Approve/deny tool execution |
| `resumeStream` | Resume interrupted streams |
| `clearError` | Clear error state |

### Callbacks
- `onFinish` — message, all messages, isAbort, isDisconnect, isError, finishReason
- `onError` — error object
- `onData` — called when data parts arrive
- `onToolCall` — handle client-side tools

### Config Options
- `experimental_throttle` — throttle UI updates (ms)
- `sendAutomaticallyWhen` — auto-submit after tool results (with `lastAssistantMessageIsCompleteWithToolCalls` helper)
- `dataPartSchemas` — validate custom data parts
- `resume` — resume ongoing stream

### Message Metadata (NEW)
Server can attach metadata per message via `messageMetadata` in `toUIMessageStreamResponse()`. Supports `part.type === 'start'` and `part.type === 'finish'` hooks. Client accesses via `message.metadata`. Great for token usage, model info, timestamps.

### V6-Relevant: What Changed in SDK 6.0 (Dec 2025)
- **Agent abstraction** — `ToolLoopAgent` class, define once, use everywhere
- **`InferAgentUIMessage`** — type-safe tool UI from agent definitions
- **`createAgentUIStreamResponse`** — server route helper
- **Tool execution approval** — `needsApproval: true` on tools, `addToolApprovalResponse` in UI
- **Tool `toModelOutput`** — separate UI output from what model sees
- **DevTools middleware** — inspect LLM calls
- **Reranking** — native `rerank()` function
- **DirectChatTransport** — agent ↔ UI without HTTP

---

## 2. AI Elements — The Big One

**Released:** August 6, 2025
**Repo:** github.com/vercel/ai-elements
**Docs:** elements.ai-sdk.dev
**Install:** `npx ai-elements@latest`

### What It Is
A shadcn/ui-based component library specifically for AI interfaces. Not a dependency — installs source code into your project (`components/ai-elements/`). Fully customizable.

### Complete Component List (40+)

#### Chatbot Components (directly relevant)
| Component | What It Does | V5 Equivalent? |
|-----------|-------------|----------------|
| **Conversation** | Chat container with auto-scrolling via `use-stick-to-bottom` | Custom scroll logic |
| **ConversationContent** | Message list area | Custom div |
| **ConversationEmptyState** | Empty chat placeholder | Custom |
| **ConversationScrollButton** | Scroll-to-bottom button | Custom |
| **Message** | Styled message bubble, role-based alignment | `message.tsx` |
| **MessageContent** | Message content wrapper | Part of `message.tsx` |
| **MessageResponse** | Streaming markdown renderer with syntax highlighting | Custom markdown |
| **MessageBranch** | Conversation branching/forking | Not in V5 |
| **Reasoning** | Collapsible reasoning/thinking display | `message-reasoning.tsx` |
| **ReasoningContent** | Reasoning text content | Part of above |
| **ReasoningTrigger** | Toggle to show/hide reasoning | Part of above |
| **Sources** | Source citations panel | Not in V5 |
| **SourcesContent** | Sources list | Not in V5 |
| **SourcesTrigger** | Toggle sources display | Not in V5 |
| **InlineCitation** | Inline citation markers | Not in V5 |
| **Suggestion** | Quick reply/suggestion chips | `suggested-actions.tsx` |
| **Suggestions** | Suggestion container | Part of above |
| **PromptInput** | Smart input with auto-resize | `multimodal-input.tsx` |
| **PromptInputTextarea** | The textarea itself | Part of above |
| **PromptInputSubmit** | Submit button | `submit-button.tsx` |
| **PromptInputButton** | Generic input action button | Custom buttons |
| **PromptInputFooter** | Footer area for input | Custom |
| **PromptInputTools** | Tool/attachment bar | Custom |
| **Attachments** | File attachment display | `preview-attachment.tsx` |
| **Tool** | Tool invocation display | Custom per-tool |
| **Confirmation** | Tool approval dialog | Not in V5 |
| **ChainOfThought** | Reasoning chain visualization | Not in V5 |
| **Checkpoint** | Progress checkpoint display | Not in V5 |
| **Context** | Context panel | Not in V5 |
| **ModelSelector** | Model picker dropdown | Not in V5 |
| **Plan** | Plan/step display with actions | Not in V5 |
| **Queue** | Task queue display | Not in V5 |
| **Task** | Task item display | Not in V5 |
| **Shimmer** | Loading shimmer effect | Not in V5 |

#### Code Components
| Component | What It Does |
|-----------|-------------|
| **CodeBlock** | Syntax-highlighted code with copy/download |
| **Agent** | Agent interaction display |
| **Artifact** | Artifact/document display |
| **Commit** | Git commit display |
| **FileTree** | File tree navigation |
| **Terminal** | Terminal output display |
| **JSXPreview** | Live JSX preview |
| **Sandbox** | Code sandbox |
| **WebPreview** | Web page preview |
| **StackTrace** | Error stack trace display |
| **TestResults** | Test results display |
| **SchemaDisplay** | Schema visualization |
| **Snippet** | Code snippet display |
| **EnvironmentVariables** | Env var display |
| **PackageInfo** | Package info display |

#### Voice Components
| Component | What It Does |
|-----------|-------------|
| **AudioPlayer** | Audio playback |
| **MicSelector** | Microphone selector |
| **Persona** | Voice persona display |
| **SpeechInput** | Speech input |
| **Transcription** | Transcription display |
| **VoiceSelector** | Voice selection |

#### Workflow Components
| Component | What It Does |
|-----------|-------------|
| **Canvas** | Workflow canvas |
| **Connection** | Node connections |
| **Edge** | Workflow edges |
| **Node** | Workflow nodes |
| **Panel** | Workflow panel |
| **Controls** | Workflow controls |
| **Toolbar** | Workflow toolbar |

---

## 3. Reasoning Display

### SDK Native Support
The SDK natively supports reasoning/thinking tokens from models like DeepSeek R1 and Claude 3.5 Sonnet:

**Server:**
```typescript
return result.toUIMessageStreamResponse({
  sendReasoning: true,
});
```

**Client (parts-based):**
```tsx
message.parts.map((part, index) => {
  if (part.type === 'reasoning') {
    return <pre key={index}>{part.text}</pre>;
  }
});
```

### AI Elements Reasoning Component
```tsx
import { Reasoning, ReasoningContent, ReasoningTrigger } from "@/components/ai-elements/reasoning";

<Reasoning>
  <ReasoningTrigger />
  <ReasoningContent>{reasoningText}</ReasoningContent>
</Reasoning>
```
- Collapsible panel
- Duration display
- Streaming-aware
- V5's `message-reasoning.tsx` can be replaced entirely

---

## 4. Sources & Citations

### SDK Native Support
Sources are first-class in the SDK for providers like Perplexity and Google:

**Server:**
```typescript
return result.toUIMessageStreamResponse({
  sendSources: true,
});
```

**Client:**
Two part types: `source-url` (web pages) and `source-document` (documents).

### AI Elements Sources Components
- `Sources` / `SourcesContent` / `SourcesTrigger` — collapsible sources panel
- `InlineCitation` — inline citation markers in text
- `Source` — individual source link

**V5 has nothing for sources.** This is a free upgrade for V6 — especially relevant for Spark's tool results where we could cite the data source.

---

## 5. Smooth Text Streaming

### V5 Situation
V5 uses `useSmoothText` from `@convex-dev/agent`, not from the AI SDK.

### SDK Options

#### Option A: Server-side `smoothStream` transform
```typescript
import { smoothStream, streamText } from "ai";

const result = streamText({
  model,
  prompt,
  experimental_transform: smoothStream({
    delayInMs: 20,
    chunking: "line", // or 'word'
  }),
});
```
Still marked `experimental_transform`. Smooths at network level.

#### Option B: Client-side `experimental_throttle`
```typescript
const { messages } = useChat({
  experimental_throttle: 50, // ms between re-renders
});
```
Simple but coarse — throttles ALL updates, not just text.

#### Option C: Custom `useStream` hook (community pattern)
The Upstash pattern: buffer chunks, animate character-by-character with `requestAnimationFrame`. Most polished UX (used by Anthropic).

#### Option D: AI Elements `MessageResponse`
The `MessageResponse` component handles streaming markdown rendering with optimized incremental parsing. It doesn't do typewriter animation but handles the streaming ↔ render efficiently.

### Recommendation for V6
- Use **`MessageResponse`** from AI Elements for markdown rendering
- Keep `experimental_throttle: 50` for render batching
- If typewriter effect desired: use the `useStream` hook pattern on top of `MessageResponse`
- Drop `@convex-dev/agent`'s `useSmoothText` — it's a Convex-specific shim we don't need

---

## 6. File Attachments & Multimodal Input

### SDK Native Support
`sendMessage` natively accepts files:

```typescript
sendMessage({
  text: input,
  files: fileList,  // FileList from <input type="file">
});
```

Or as `FileUIPart[]`:
```typescript
sendMessage({
  text: input,
  files: [
    { type: 'file', mediaType: 'image/png', url: dataUrl }
  ],
});
```

Auto-converts `image/*` and `text/*` to multi-modal content parts. Other types need manual handling.

### Rendering file parts
```tsx
message.parts.map((part) => {
  if (part.type === 'file' && part.mediaType?.startsWith('image/')) {
    return <img src={part.url} alt={part.filename} />;
  }
});
```

### AI Elements Attachments Component
Handles file preview/display in the input area and message display.

### V5 Situation
V5 has `multimodal-input.tsx` and `preview-attachment.tsx`. These can be replaced by `PromptInput` + `Attachments` from AI Elements.

---

## 7. V5 → V6 Component Migration Map

### Chat Chrome (replace with AI Elements)
| V5 Component | → V6 (AI Elements) |
|---|---|
| `message.tsx` | `Message` + `MessageContent` + `MessageResponse` |
| `messages.tsx` | `Conversation` + `ConversationContent` |
| `message-reasoning.tsx` | `Reasoning` + `ReasoningContent` + `ReasoningTrigger` |
| `message-actions.tsx` | Custom (keep — AI Elements doesn't have copy/retry actions) |
| `message-editor.tsx` | Custom (keep — inline editing is app-specific) |
| `multimodal-input.tsx` | `PromptInput` + `PromptInputTextarea` + `PromptInputTools` |
| `submit-button.tsx` | `PromptInputSubmit` |
| `preview-attachment.tsx` | `Attachments` |
| `suggested-actions.tsx` | `Suggestion` + `Suggestions` |
| `greeting.tsx` | `ConversationEmptyState` |
| Custom scroll logic | `Conversation` (built-in `use-stick-to-bottom`) |

### Observatory Widgets (KEEP — these are Spark-specific)
| V5 Widget | V6 Plan |
|---|---|
| `KpiStripWidget` | Keep — custom data viz |
| `EventFeedWidget` | Keep — custom data viz |
| `GoalTrackerWidget` | Keep — custom data viz |
| `SessionListWidget` | Keep — custom data viz |
| `LeaderboardWidget` | Keep — custom data viz |
| `PersonProfileWidget` | Keep — custom data viz |
| `SynthesisWidget` | Keep — custom data viz |
| `SignalFeedWidget` | Keep — custom data viz |
| `LiveSessionsWidget` | Keep — custom data viz |
| `ProjectFeedWidget` | Keep — custom data viz |
| `CodeGodWidget` | Keep — custom data viz |
| `TapWidget` | Keep — custom data viz |

### New in V6 (free from AI Elements)
- **Sources/Citations** — cite Spark data sources in responses
- **ChainOfThought** — show Spark's reasoning chain
- **Confirmation** — tool approval for dangerous actions
- **ModelSelector** — if we expose model choice
- **Shimmer** — loading states
- **Plan** — display action plans

---

## 8. Architecture Recommendations for V6

### Transport Layer
Use `DefaultChatTransport` with Convex HTTP actions as the API endpoint. The transport supports:
- Custom headers (Clerk JWT)
- `prepareSendMessagesRequest` for request transformation
- `prepareReconnectToStreamRequest` for stream resumption

If we move to Convex Agents fully, `DirectChatTransport` could talk to the agent directly (no HTTP roundtrip), but this requires the agent to run in the same process.

### Tool Rendering Pattern
SDK 6 introduces `InferAgentUIMessage` for type-safe tool rendering:

```tsx
// Define agent with tools → get typed message type
type SparkUIMessage = InferAgentUIMessage<typeof sparkAgent>;

// Use in component
const { messages } = useChat<SparkUIMessage>();

// Render with full type safety
message.parts.map(part => {
  switch (part.type) {
    case 'tool-runOneoffQuery': return <RunOneoffQueryWidget part={part} />;
    case 'tool-getKpis': return <KpiStripWidget part={part} />;
    // etc.
  }
});
```

This replaces V5's string-matching dispatch in `run-oneoff-query-widget.tsx`.

### Message Parts Rendering
V6 should iterate `message.parts` as the primary render loop:

```tsx
message.parts.map((part, i) => {
  switch (part.type) {
    case 'text': return <MessageResponse key={i}>{part.text}</MessageResponse>;
    case 'reasoning': return <Reasoning key={i}>...</Reasoning>;
    case 'source-url': return <Source key={i} href={part.url} title={part.title} />;
    case 'file': return <FilePreview key={i} part={part} />;
    case 'step-start': return <StepDivider key={i} />;
    case 'tool-runOneoffQuery': return <RunOneoffQueryWidget key={i} part={part} />;
    // ... other Spark tools
    case 'dynamic-tool': return <GenericToolView key={i} part={part} />;
  }
});
```

### What NOT to Use from AI Elements
- **Code/IDE components** (Agent, Artifact, Terminal, FileTree, etc.) — not relevant for Spark
- **Voice components** — not in V6 scope
- **Workflow components** — not in V6 scope (though Canvas could be interesting later)

---

## 9. Key Decisions for V6

1. **Adopt AI Elements** for all chat chrome. Install via `npx ai-elements@latest`, customize in `components/ai-elements/`.

2. **Keep Observatory widgets** as custom components that render inside `MessageContent` as tool result views.

3. **Use SDK 6's Agent abstraction** (`ToolLoopAgent` or custom `Agent` interface) for Spark agent definition with typed tools.

4. **Use parts-based rendering** everywhere. No more `content` string parsing.

5. **Drop `useSmoothText`** from `@convex-dev/agent`. Use `MessageResponse` + `experimental_throttle` instead.

6. **Add Sources support** — cite Spark's data sources (Convex queries, GitHub, etc.) using SDK's native source parts.

7. **Add tool approval** for destructive Spark actions using `needsApproval` + `Confirmation` component.

8. **Transport:** `DefaultChatTransport` with Clerk JWT headers targeting Convex HTTP endpoint.

---

## 10. Links

- AI SDK Docs: https://ai-sdk.dev
- AI Elements: https://elements.ai-sdk.dev
- AI Elements GitHub: https://github.com/vercel/ai-elements
- AI SDK 6 Blog: https://vercel.com/blog/ai-sdk-6
- AI Elements Changelog: https://vercel.com/changelog/introducing-ai-elements
- Chatbot Template: https://github.com/vercel/chatbot
- useChat Reference: https://ai-sdk.dev/docs/reference/ai-sdk-ui/use-chat
- Chatbot Guide: https://ai-sdk.dev/docs/ai-sdk-ui/chatbot
- Tool Usage Guide: https://ai-sdk.dev/docs/ai-sdk-ui/chatbot-tool-usage
- Transport Guide: https://ai-sdk.dev/docs/ai-sdk-ui/transport
