# Document Editing Patterns — V5 → V6

*Research compiled 2026-04-11*

---

## Executive Summary

V5 Spark's artifact system is a near-exact fork of the Vercel `ai-chatbot` template's artifact system. The upstream template hasn't changed its artifact architecture since V5 forked — the patterns are identical. For V6, the artifact system ports forward with two key changes: (1) artifacts save to Convex knowledge pages instead of a Postgres `Document` table, and (2) the image and sheet artifact kinds are dropped per spec decisions U-25 and K-10.

**Recommendation:** Keep the V5/upstream `Artifact` class pattern. It's the right abstraction — extensible, streaming-aware, versioned. Adapt the storage layer from Postgres/SWR to Convex reactive queries. The rendering, versioning, and streaming infrastructure carries forward almost unchanged.

---

## How V5's Artifact System Works

### Architecture Overview

The artifact system has five layers:

```
1. AI Tools (server)          → createDocument, updateDocument, editDocument
2. Document Handlers (server) → createDocumentHandler({ onCreateDocument, onUpdateDocument })
3. Data Stream (protocol)     → UIMessageStreamWriter: data-kind, data-id, data-title, data-clear, data-*Delta, data-finish
4. Artifact State (client)    → useArtifact hook (SWR-based global state)
5. Artifact Renderers (client)→ Artifact class instances: textArtifact, codeArtifact, etc.
```

### Layer 1: AI Tools

Three tools let the LLM create and modify documents:

| Tool | Purpose | Mechanism |
|------|---------|-----------|
| `createDocument` | Create new artifact | Generates UUID → sends stream metadata (kind, id, title) → delegates to document handler → streams content |
| `updateDocument` | Full rewrite | Loads existing doc → clears content → delegates to handler → streams new content |
| `editDocument` | Targeted find-replace | Loads doc → string replace → saves → streams updated content. No LLM call needed. |

Key design: `createDocument` and `updateDocument` delegate to **document handlers** — kind-specific server components. `editDocument` operates directly on the content string.

### Layer 2: Document Handlers

`createDocumentHandler<T>()` wraps kind-specific logic:

```typescript
createDocumentHandler<"text">({
  kind: "text",
  onCreateDocument: async ({ title, dataStream, modelId }) => {
    // Use streamText to generate content
    // Write data-textDelta parts to dataStream
    // Return final content string
  },
  onUpdateDocument: async ({ document, description, dataStream, modelId }) => {
    // Use streamText with updateDocumentPrompt
    // Write data-textDelta parts to dataStream
    // Return final content string
  },
})
```

The wrapper automatically calls `saveDocument()` after the handler returns the final content. Each kind uses a different stream part type:
- Text: `data-textDelta` (appends)
- Code: `data-codeDelta` (replaces — sends full content each time)
- Sheet: `data-sheetDelta` (replaces)

### Layer 3: Data Stream Protocol

Tools communicate with the client via `UIMessageStreamWriter`, using **transient data parts** (not persisted to message history). The protocol is a sequence:

```
data-kind  → "text" | "code" | "sheet"     (tells client which renderer)
data-id    → UUID                           (document ID)
data-title → string                         (document title)
data-clear → null                           (reset content for updates)
data-*Delta → string                        (content chunks, repeated)
data-finish → null                          (streaming complete)
```

All parts marked `transient: true` — they drive the side panel UI but don't appear in `message.parts`. The client handles them via `onStreamPart` callbacks on the `Artifact` class.

**AI SDK 5.0 update:** The `onData` callback in `useChat` now receives transient data parts. Data parts can also use `id`-based reconciliation — writing to the same `id` updates an existing part rather than appending. This is used for progressive loading patterns (show skeleton → replace with content).

### Layer 4: Client State — `useArtifact`

```typescript
type UIArtifact = {
  title: string;
  documentId: string;
  kind: ArtifactKind;
  content: string;
  isVisible: boolean;
  status: "streaming" | "idle";
  boundingBox: { top, left, width, height };  // For open animation
};
```

State managed via SWR with `null` fetcher (pure client state, keyed as `"artifact"`). Metadata is separate SWR key (`artifact-metadata-{documentId}`).

The `Artifact` component:
- Fetches document versions via `GET /api/document?id={documentId}` (SWR with REST API)
- Manages version navigation (prev/next/diff toggle)
- Auto-saves on content change (2s debounce via `POST /api/document`)
- Distinguishes manual edits (`isManualEdit: true` → in-place update) vs AI edits (new version row)
- Shows streaming state, "Saving..." indicator, version counter

### Layer 5: Artifact Renderers

The `Artifact` class is a generic, typed container:

```typescript
class Artifact<T extends string, M = any> {
  kind: T;
  description: string;
  content: ComponentType<ArtifactContent<M>>;    // The editor component
  actions: ArtifactAction<M>[];                   // Toolbar buttons (undo, redo, copy, run)
  toolbar: ArtifactToolbarItem[];                 // Quick action buttons (polish, add comments)
  initialize?: (params) => void;                  // Fetch initial metadata (e.g., suggestions)
  onStreamPart: (args) => void;                   // Handle incoming stream deltas
}
```

**Text artifact (`textArtifact`):**
- Editor component: custom `<Editor>` (likely ProseMirror/TipTap)
- DiffView for version comparison
- Suggestions system (inline editing suggestions from AI)
- Actions: view changes, prev/next version, copy
- Toolbar: "Add final polish", "Request suggestions"

**Code artifact (`codeArtifact`):**
- Editor component: `<CodeEditor>` (likely CodeMirror)
- Console component for Python execution output (via Pyodide/WASM)
- Full content replacement on each delta (not appending)
- Actions: Run (Pyodide), prev/next version, copy
- Toolbar: "Add comments", "Add logs"

### Storage Model

Documents stored in Postgres via Drizzle ORM:

```typescript
// Schema (simplified)
Document = {
  id: uuid,
  createdAt: timestamp,  // Part of composite PK — enables versioning
  title: text,
  content: text,
  kind: varchar("text" | "code" | "image" | "sheet"),
  userId: uuid,
}
// Primary key: (id, createdAt)
```

Versioning is implicit: same `id`, different `createdAt`. `getDocumentsById` returns all versions sorted by `createdAt`. The latest version is `documents.at(-1)`. Manual edits update the latest version in-place (`updateDocumentContent`). AI edits create a new row (`saveDocument`).

---

## Upstream Vercel Chatbot Template (Current State)

The upstream `vercel/chatbot` (formerly `vercel/ai-chatbot`) template is **virtually identical** to V5's implementation. Key files match:

| File | V5 | Upstream | Identical? |
|------|----|---------|----|
| `lib/artifacts/server.ts` | ✅ | ✅ | ~99% (only diff: `Session` type from next-auth vs Clerk) |
| `lib/ai/tools/create-document.ts` | ✅ | ✅ | ~99% (same `Session` type diff) |
| `lib/ai/tools/update-document.ts` | ✅ | ✅ | ~99% |
| `artifacts/text/client.tsx` | ✅ | ✅ | Same pattern |
| `artifacts/code/client.tsx` | ✅ | ✅ | Same pattern |
| `components/chat/artifact.tsx` | ✅ | ✅ | Same pattern |
| `components/chat/create-artifact.tsx` | ✅ | ✅ | Same `Artifact` class |

V5 additions not in upstream:
- `editDocument` tool (targeted find-replace — V5 added this)
- Auth adapted from NextAuth to Clerk
- `editDocument` tool prompt guidance in `artifactsPrompt`
- Image artifact (upstream has it, V5 has it, V6 drops it)

**Conclusion:** There is no "new upstream pattern" to adopt. The artifact architecture is stable. The Vercel chatbot team hasn't introduced a fundamentally different document editing approach.

---

## AI SDK 5.0 Data Streaming — What Changed

The AI SDK 5.0 introduces improvements relevant to artifacts:

### 1. Typed Data Parts
```typescript
type MyUIMessage = UIMessage<never, {
  weather: { city: string; status: 'loading' | 'success' };
  notification: { message: string; level: 'info' | 'warning' };
}>;
```
Data parts are now type-safe. The `data-` prefix convention creates typed `DataUIPart` entries in `message.parts`.

### 2. Data Part Reconciliation
```typescript
// Write initial state
writer.write({ type: 'data-weather', id: 'weather-1', data: { city: 'SF', status: 'loading' } });
// Later: update same part
writer.write({ type: 'data-weather', id: 'weather-1', data: { city: 'SF', weather: 'sunny', status: 'success' } });
```
Same `id` = update in place. This enables progressive loading patterns without creating new parts.

### 3. Transient vs Persistent Parts
- `transient: true` → delivered via `onData` callback, not added to `message.parts`
- Without `transient` → added to `message.parts` and persisted in message history

### 4. `UIMessageStreamWriter` → `writer`
The API surface is slightly renamed but functionally equivalent. `dataStream.write()` pattern carries forward.

### Implications for V6 Artifacts

The reconciliation pattern could simplify artifact streaming. Instead of separate `data-kind`, `data-id`, `data-title`, `data-clear`, `data-*Delta`, `data-finish` messages, you could use a single `data-artifact` part with reconciliation:

```typescript
// Option A: current pattern (many transient parts)
writer.write({ type: 'data-kind', data: 'text', transient: true });
writer.write({ type: 'data-id', data: id, transient: true });
// ...many deltas...

// Option B: reconciliation pattern (one persistent part, updated)
writer.write({ type: 'data-artifact', id: artifactId, data: { 
  kind: 'text', title, content: '', status: 'streaming' 
}});
// ...later...
writer.write({ type: 'data-artifact', id: artifactId, data: { 
  kind: 'text', title, content: fullContent, status: 'complete' 
}});
```

**Recommendation:** Don't adopt Option B yet. The current pattern works, is battle-tested, and maps cleanly to the existing `onStreamPart` callbacks. Refactoring the streaming protocol is pure risk with no user-visible benefit. Adopt reconciliation for new V6 features (e.g., knowledge page preview cards in chat) but keep the artifact streaming protocol as-is.

---

## V6 Adaptation Plan

### What Carries Forward (Port As-Is)

1. **`Artifact` class pattern** — `create-artifact.tsx` with `kind`, `description`, `content`, `actions`, `toolbar`, `initialize`, `onStreamPart`. This is the right abstraction.

2. **Text artifact renderer** — `<Editor>` component, `<DiffView>` component, version navigation, suggestions system. The editor and diff viewer are pure UI — no coupling to Postgres.

3. **Code artifact renderer** — `<CodeEditor>`, version navigation. Drop Pyodide execution (not relevant for knowledge pages).

4. **AI tools** — `createDocument`, `updateDocument`, `editDocument`. Adapt to Convex mutations instead of Postgres queries.

5. **Document handler pattern** — `createDocumentHandler` with `onCreateDocument`/`onUpdateDocument`. Adapt the `saveDocument` call to Convex.

6. **Streaming protocol** — `data-kind`, `data-id`, `data-title`, `data-clear`, `data-*Delta`, `data-finish` via transient data parts. No change needed.

7. **Artifact component** — Side panel with title bar, version indicator, streaming state, close button. Port the layout.

### What Changes (Adapt for V6)

#### Storage: Postgres → Convex

**V5:** Postgres `Document` table via Drizzle + REST API (`/api/document`)
**V6:** Convex `knowledgePages` table via Convex queries/mutations

| V5 Pattern | V6 Equivalent |
|------------|---------------|
| `getDocumentsById({ id })` | `ctx.db.query("knowledgePages").withIndex("by_id", q => q.eq("_id", id))` |
| `saveDocument({ id, title, content, kind, userId })` | `ctx.db.insert("knowledgePages", { ... })` or `ctx.db.patch(id, { content })` |
| `updateDocumentContent({ id, content })` | `ctx.db.patch(id, { content, updatedAt: Date.now() })` |
| `deleteDocumentsByIdAfterTimestamp` | `ctx.db.delete(versionId)` |
| REST API `/api/document` | Convex query/mutation (reactive!) |
| SWR for version fetching | `useQuery(api.knowledge.getPageVersions, { pageId })` — reactive, real-time |

**Key win:** Convex makes document state reactive. No polling, no SWR revalidation. When Spark writes a page, the editor updates in real-time. When a user edits content, other tabs see it immediately.

#### Versioning: Composite PK → Convex Documents

V5 versions are rows with the same `id` but different `createdAt` (composite primary key). Convex doesn't support composite keys.

**Options:**
1. **Separate `pageVersions` table** — `{ pageId, content, createdAt, createdBy }`. The `knowledgePages` table holds current content. Versions are a separate history. This is cleaner and already implied by the knowledge architecture spec (K-2: Compiled Truth is rewritable, Evidence Timeline is append-only).
2. **Store versions as array field** — Convex supports arrays, but large content arrays get expensive to read.

**Recommendation:** Option 1. `knowledgePages` holds current compiled truth. `pageVersions` holds edit history. The `editDocument` tool patches `knowledgePages.content` directly and creates a `pageVersions` entry. The `updateDocument` tool does the same but via LLM rewrite.

#### Client State: SWR → Convex `useQuery`

V5's `useArtifact` hook uses SWR with null fetcher for client-only state. This stays — it's a UI state pattern (which artifact is visible, its bounding box for animation). But the **data fetching** changes:

```typescript
// V5: REST + SWR
const { data: documents } = useSWR<Document[]>(
  `/api/document?id=${artifact.documentId}`, fetcher
);

// V6: Convex reactive query
const versions = useQuery(api.knowledge.getPageVersions, { pageId: artifact.documentId });
const currentPage = useQuery(api.knowledge.getPage, { pageId: artifact.documentId });
```

#### Auto-Save: REST POST → Convex Mutation

```typescript
// V5: POST to REST API
await fetch(`/api/document?id=${id}`, {
  method: "POST",
  body: JSON.stringify({ title, content, kind, isManualEdit: true }),
});

// V6: Convex mutation
await updatePageContent({ pageId: id, content: updatedContent });
```

The 2-second debounce pattern carries forward — don't mutation-spam Convex.

#### Artifact Kinds: Narrowed Scope

| Kind | V5 | V6 | Notes |
|------|----|----|-------|
| `text` | ✅ | ✅ | Primary — knowledge page editing |
| `code` | ✅ | ✅ | Code snippets in knowledge pages |
| `image` | ✅ | ❌ | Dropped (spec N-3) |
| `sheet` | ✅ | ❌ | Dropped (spec N-4) |

#### Knowledge Page Integration

V5 artifacts are standalone documents — created in chat, edited in the side panel, no connection to the knowledge base.

V6 wires artifacts to the knowledge system:

1. **`createDocument` → creates a knowledge page.** When Spark drafts content, it creates a `knowledgePages` entry with type, frontmatter, and initial compiled truth.

2. **`editDocument` → patches knowledge page content.** Direct string replacement on the compiled truth section.

3. **`updateDocument` → rewrites compiled truth.** LLM regenerates the compiled truth while preserving the evidence timeline.

4. **Opening a knowledge page from the Knowledge surface → opens in the artifact editor.** Same editor, same version navigation, same diff view. Just opened from a different entry point.

5. **Source attribution.** When the artifact saves, the pageVersion entry includes `createdBy: "user"` or `createdBy: "spark"` + the source context.

### What Gets Rebuilt

1. **Convex document handler wrapper** — new `createDocumentHandler` that uses Convex mutations instead of `saveDocument`. ~30 lines of adapter code.

2. **Convex API routes** — replace `/api/document` REST routes with Convex query/mutation for page versions. ~50 lines.

3. **Client data fetching** — replace SWR document fetching with `useQuery`. ~20 lines in `artifact.tsx`.

4. **Knowledge page frontmatter** — when creating a document, generate typed YAML frontmatter (type, entity, tags, confidence, sources). The createDocument tool takes additional parameters or infers them.

### What Stays Exactly The Same

1. `Artifact` class and the `ArtifactConfig` type
2. `textArtifact` and `codeArtifact` client definitions (renderers, actions, toolbar)
3. `<Editor>` and `<CodeEditor>` components
4. `<DiffView>` component
5. `useArtifact` hook (UI state management)
6. Streaming protocol (transient data parts)
7. Side panel layout, animations, toolbar
8. The prompt engineering in `artifactsPrompt`

---

## Decision Matrix

| Question | Answer | Rationale |
|----------|--------|-----------|
| Use AI SDK's approach or custom? | **Use AI SDK's approach** (it IS V5's approach) | V5 forked the upstream pattern. They're the same thing. No divergence to resolve. |
| Keep `Artifact` class pattern? | **Yes** | Clean abstraction. Kind-specific renderers, typed metadata, streaming callbacks. Extensible for future kinds. |
| Keep three tools (create/update/edit)? | **Yes** | `editDocument` (targeted replace) is a V5 addition not in upstream — it's valuable. Reduces unnecessary LLM calls for small changes. |
| Adopt data part reconciliation? | **Not for artifacts** | Current transient stream protocol works. Use reconciliation for new V6 patterns (e.g., knowledge preview cards). |
| Port Pyodide code execution? | **No** | Not relevant for knowledge page editing. Code artifacts in V6 are for viewing/editing code snippets, not executing them. |
| Storage migration? | **Postgres → Convex** | Aligns with V6 architecture. Reactive queries, real-time sync, no REST API layer. |
| Versioning model? | **Separate `pageVersions` table** | Cleaner than composite PK. Aligns with Compiled Truth + Timeline pattern. |

---

## Migration Effort Estimate

| Component | Effort | Risk |
|-----------|--------|------|
| Port `Artifact` class + types | Trivial (copy) | None |
| Port text/code artifact clients | Trivial (copy) | None |
| Port Editor + DiffView components | Trivial (copy) | Low — check dependencies |
| Adapt document handlers for Convex | Small (~2h) | Low |
| Replace REST API with Convex queries/mutations | Small (~2h) | Low |
| Replace SWR data fetching with useQuery | Small (~1h) | Low |
| Wire to knowledge page schema (frontmatter, types) | Medium (~4h) | Medium — schema design needed |
| Drop image/sheet artifacts | Trivial (delete) | None |
| Drop Pyodide execution | Trivial (delete) | None |
| **Total** | **~1 day** | **Low-Medium** |

The artifact system is one of the cleanest parts of the V5 codebase. It ports to V6 with minimal surgery.
