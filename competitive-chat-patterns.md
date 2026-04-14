# Competitive Chat Patterns Research

> How Perplexity, ChatGPT, Claude, and Gemini handle inline visuals and report-style output.
> Research date: April 11, 2026

---

## Executive Summary

The industry has converged on three distinct patterns for rich content in AI chat:

1. **Inline citations + structured prose** (Perplexity) — text is the primary medium, enriched with numbered source references, media cards, and follow-up chips
2. **Side panel artifacts/canvas** (Claude, ChatGPT) — substantial standalone content opens in a dedicated panel beside the chat, preserving the conversation flow
3. **Long-form report export** (Gemini Deep Research) — multi-step agentic research produces a comprehensive document exportable to Google Docs

No product has cracked **true inline interleaving** — rich widgets (charts, tables, interactive components) woven seamlessly into flowing text within the chat stream itself. This is the gap V6 can fill.

---

## 1. Perplexity — Inline Citations + Answer Cards

### How It Works

Perplexity's core UX is **answer-first with inline citations**. When you ask a question:

1. **Source pills appear first** — Before the answer streams, a horizontal row of source cards (favicon + domain + title) appears at the top. These are the sources Perplexity searched. Users can click to verify.

2. **Numbered inline citations** — The answer text contains superscript numbers `[1][2][3]` inline with the prose. Each number links to a specific source. This is the defining Perplexity pattern — every claim is traceable.

3. **Structured answer sections** — Answers use headers, bullet lists, bold text, and code blocks. Perplexity formats these automatically based on query type (comparison → table, how-to → numbered steps, factual → concise paragraph).

4. **Media cards inline** — For queries with visual answers (products, places, people), image cards and knowledge panels appear between text paragraphs. Video thumbnails also appear inline for relevant queries.

5. **Related questions / follow-up chips** — At the bottom, clickable suggestion pills invite deeper exploration. These are key for the "research" flow — each follow-up generates a new answer card in the same thread.

6. **"Pages" feature** — Perplexity Pages (launched 2024) lets users create shareable, article-style documents from search results. This is their report equivalent — a curated, multi-section document with sources, images, and structured narrative. But it's a separate creation flow, not inline in chat.

### API Pattern

The Perplexity API returns:
- `citations[]` — array of URLs referenced in the response
- `content` — markdown text with `[1]`, `[2]` citation markers
- Response text is plain markdown; the client renders citation numbers as interactive links

### What Perplexity Gets Right

- **Trust through transparency**: Every claim has a source. Users can verify without leaving the UI.
- **Answer density**: A single screen conveys the answer + evidence + next steps. No clicking through.
- **Progressive disclosure**: Source cards → answer → follow-ups creates a natural reading hierarchy.

### What Perplexity Doesn't Do

- No interactive charts or data visualizations inline
- No side panel — everything is in the linear chat flow
- No code execution or live previews
- Tables are basic markdown tables, not interactive
- No ability to edit or iterate on the answer (unlike Claude/ChatGPT artifacts)

---

## 2. ChatGPT — Canvas Side Panel + Search Inline

### Canvas (Side Panel Pattern)

Canvas is ChatGPT's answer to rich content editing. Key characteristics:

1. **Side panel, not inline** — Canvas opens in a separate window to the right of the chat. The conversation stays on the left. This is explicitly a two-panel layout, not inline.

2. **Trigger-based** — Canvas opens automatically when ChatGPT detects a writing or coding project (typically >10 lines of content). Users can also say "use canvas" to force it. OpenAI trained GPT-4o to decide when to trigger (83% accuracy for writing, 94% for code).

3. **Editing model** — Canvas supports direct text editing by the user, inline suggestions from ChatGPT, text highlighting for targeted edits, and shortcut tools (adjust length, reading level, add polish, fix bugs, port code). It also supports version history with diff view.

4. **React/HTML rendering** — Canvas can render React and HTML code in a sandbox, letting users see live previews of generated code. This is significant — it's the closest any product gets to "interactive widget in the conversation."

5. **Python execution** — Python code can execute directly in canvas with console output at the bottom.

### ChatGPT Search (Inline Pattern)

When ChatGPT searches the web (since late 2024), it renders results **inline in the chat**:

- Inline citations with linked source names
- Source cards similar to Perplexity's pattern
- No separate panel — search results flow within the text

### ChatGPT Data Analysis (Code Interpreter)

When ChatGPT analyzes data (CSV uploads, etc.):

- **Charts render inline** in the chat as images (matplotlib/plotly output)
- Tables render as formatted markdown
- The code execution happens in a sandbox, and visual output (charts, plots) is inserted directly into the message stream
- This is the closest any product gets to "inline charts in chat text"

### What ChatGPT Gets Right

- **Canvas for iteration**: Great for documents/code that need refinement. The side panel preserves chat context while giving the artifact space.
- **Data analysis visuals inline**: Charts from Code Interpreter appear naturally in the conversation flow.
- **Code preview**: Live rendering of React/HTML in canvas is powerful for prototyping.

### What ChatGPT Doesn't Do

- Canvas is either open or closed — no "partial" inline embedding of rich content
- Charts from data analysis are static images, not interactive
- No structured report format — it's still conversational prose
- Canvas only supports basic markdown formatting (bold, italic, headers, bullets)
- No widget registry or custom component rendering

---

## 3. Claude — Artifacts Side Panel

### How Artifacts Work

Claude's Artifacts are the most mature side-panel implementation:

1. **Dedicated side panel** — Artifacts appear in a window to the right of the chat. The conversation continues on the left. The artifact is the *product*, the chat is the *process*.

2. **Content types** — Artifacts support:
   - Code (with syntax highlighting)
   - Documents (markdown)
   - HTML/CSS/JS (rendered live in a sandbox)
   - SVG graphics (rendered visually)
   - React components (rendered with a React runtime)
   - Mermaid diagrams (rendered as visuals)
   - Interactive dashboards (full React apps with state)

3. **AI-powered artifacts** — Artifacts can embed Claude's intelligence via a text-based API, creating mini AI-powered apps. Users can share these, and usage counts against each viewer's subscription.

4. **MCP integration** — Artifacts can connect to external services (Asana, Google Calendar, Slack) through Model Context Protocol, enabling interactive read/write applications.

5. **Persistent storage** — Artifacts can store data across sessions, enabling stateful apps like journals and trackers. Storage can be personal or shared.

6. **Publishing + sharing** — Artifacts can be published publicly, embedded on websites, and discovered by other users. This makes them more like mini-apps than chat attachments.

7. **Iteration flow** — Users can ask Claude to modify an artifact through chat. Claude shows edits. The "Try fixing with Claude" button on errors auto-copies error details for debugging.

### What Claude Gets Right

- **Richest content types**: React components, interactive dashboards, SVG, Mermaid — nothing else comes close to the range.
- **App-like artifacts**: With MCP + persistent storage + AI embedding, artifacts are becoming a low-code app platform.
- **Shareability**: Published artifacts create a distribution channel.

### What Claude Doesn't Do

- **No inline rendering**: Artifacts are always in the side panel. Text in the chat references artifacts but doesn't embed them.
- **No inline citations**: Claude doesn't do Perplexity-style source linking (even with web search via MCP).
- **No streaming charts**: No equivalent to ChatGPT's data analysis chart inline output.
- **Side panel or nothing**: There's no lightweight inline widget — it's either full artifact or plain text.

---

## 4. Gemini — Deep Research Reports

### Deep Research Pattern

Google's approach differs fundamentally:

1. **Multi-step research plan** — User asks a question → Gemini creates a research plan → User approves or revises → Gemini executes.

2. **Agentic browsing** — Over several minutes, Gemini browses the web repeatedly: search → find → refine → search again. Uses the 1M token context window.

3. **Comprehensive report** — The output is a structured document:
   - Organized sections with headers
   - Key findings highlighted
   - Links to original sources
   - Exportable to Google Docs

4. **Follow-up refinement** — Users can ask follow-up questions to refine the report.

### What Gemini Gets Right

- **Report-as-product**: The explicit framing of output as a "report" with sections and structure, not just a chat message.
- **Google Docs export**: The report leaves the chat and becomes a real document. This is the only product that fully bridges chat → document.
- **Research transparency**: The multi-step plan lets users shape the research before it runs.

### What Gemini Doesn't Do

- Reports are static text — no interactive elements
- No inline charts, tables, or widgets
- No side panel editing (unlike Canvas/Artifacts)
- Slow — takes minutes, not seconds

---

## 5. Vercel AI SDK — The Framework Layer

The Vercel AI SDK (v5, released July 2025) provides the technical primitives for building these patterns:

### Key Patterns

1. **Tool Parts in Message Stream** — AI SDK 5 introduced typed "parts" within messages. A message isn't just text — it's an array of parts that can be `text`, `tool-getWeather`, `tool-showChart`, `data-weather`, etc. Each part has its own type and renders via a switch statement in the UI.

2. **Data Parts** — First-class typed data streaming from server to client. The server can `writer.write({ type: 'data-weather', data: { city, status } })` and the client renders it type-safely. Data parts can be updated by ID (e.g., send loading state, then replace with result).

3. **Transient vs. Persistent Parts** — Some data parts persist in message history, others are transient (status updates, progress indicators) and don't get saved.

4. **UIMessage vs. ModelMessage** — Explicit separation between what the user sees (UIMessage with all rich parts) and what the LLM receives (ModelMessage, streamlined for inference).

5. **Client-side tool rendering** — Tools can be defined as "user interaction required" — the AI suggests the tool call, but the client renders a UI component (confirmation dialog, form, picker) and sends the result back.

### Implications for V6

The AI SDK already supports the technical architecture for inline widgets:
- Messages are arrays of typed parts
- Any part type can map to a React component
- Data can stream progressively (loading → result)
- Parts can be tools (AI-initiated) or data (server-pushed)

**This is the building block.** The question isn't "can we technically render widgets inline?" — it's "what's the right UX pattern?"

---

## 6. NN/g Generative UI Research

Nielsen Norman Group's research on Generative UI (GenUI) provides the theoretical framework:

### Key Insights

1. **From one-size-fits-all to personalized** — GenUI shifts from designing interfaces for the average user to generating interfaces tailored to each individual. The AI decides what components to show based on user context.

2. **Outcome-oriented design** — Instead of designing specific components (filters, tables, charts), designers define *constraints* and *outcomes*. The AI picks the right presentation.

3. **The Delta Airlines example** — A personalized flight search where:
   - Results are ranked by the user's actual preferences (cost vs. time)
   - Warnings are contextual (no window seats left)
   - Red-eye flights are auto-collapsed based on history
   - Font and contrast adapt to accessibility needs

4. **Designer role shift** — From "design the interface" to "design the guardrails within which the AI generates the interface."

### Implications for V6

This maps directly to Spark's widget system:
- Don't predefine a fixed set of charts/tables
- Let the AI choose the right visualization based on the question and data
- Define the widget *library* and *constraints*, not the exact layout
- The "report" is a dynamically composed arrangement of text + widgets

---

## 7. Synthesis: What V6 Should Learn

### The Gap in the Market

| Product | Inline text | Citations | Side panel | Interactive widgets | Report export |
|---------|------------|-----------|------------|-------------------|---------------|
| Perplexity | ✅ Rich | ✅ Numbered | ❌ | ❌ | ❌ (Pages separate) |
| ChatGPT | ✅ Basic | ✅ Search only | ✅ Canvas | ⚠️ Static charts only | ❌ |
| Claude | ✅ Basic | ❌ | ✅ Artifacts | ✅ In side panel | ❌ |
| Gemini | ✅ Rich | ✅ In reports | ❌ | ❌ | ✅ Google Docs |
| **V6 Target** | **✅ Rich** | **✅** | **Optional** | **✅ Inline + interactive** | **✅** |

**The gap: No product does inline, interactive, data-rich widgets woven into flowing text within the chat stream.**

- Perplexity does inline text well but has no widgets.
- ChatGPT has static chart images inline but everything interactive is in Canvas.
- Claude has the richest interactive content but it's all in the side panel.
- Gemini produces reports but they're static text.

### Recommended V6 Patterns

#### Pattern 1: Inline Widget Islands

Text flows normally in the chat. When the AI needs to show data, a **widget island** appears inline — a bounded, interactive component embedded in the message stream.

```
Here's how your team performed this sprint:

┌─────────────────────────────────────────┐
│  [Sprint Velocity Chart — interactive]  │
│  ▪ 42 points completed (↑ 12%)         │
│  ▪ Hover for daily breakdown            │
└─────────────────────────────────────────┘

The velocity increase came primarily from the backend
team, which closed 18 points — their highest ever.
```

**Why this works:**
- Preserves reading flow (unlike side panel which splits attention)
- Each widget is self-contained (unlike Canvas which replaces the whole view)
- Progressive disclosure — widget shows summary, interaction reveals detail
- Matches how humans read reports (text → chart → text → table → text)

#### Pattern 2: Citation-Enriched Prose (Perplexity model)

For claims backed by data, use Perplexity-style inline citations that link not to web sources but to internal data:

```
Sprint velocity is up 12%[1], driven by backend performance[2].
However, frontend cycle time increased by 0.8 days[3], suggesting
a bottleneck in code review.

[1] Sprint velocity: 42 points (prev: 37.5) — click to see trend
[2] Backend team: 18 points closed — click to see breakdown  
[3] Frontend cycle time: 3.2 days (prev: 2.4) — click to see PR data
```

**Why this works:**
- Every claim is verifiable (same trust model as Perplexity)
- Citations link to the underlying data, not just a source
- Clicking a citation could expand into a mini-widget or navigate to detail

#### Pattern 3: Expandable Sections (Progressive Report)

For longer analysis, use collapsible sections that default to summary view:

```
## Sprint 47 Report

### 🟢 Velocity (42 pts, ↑12%)
The team exceeded the sprint goal by 5 points...
▸ [Expand for detailed breakdown]

### 🟡 Quality (2 bugs escaped)
Two P2 bugs reached production this sprint...
▸ [Expand for incident details]

### 🔴 Blocked Items (3 stalled)
Three stories are blocked on API dependencies...
▸ [Expand for dependency graph]
```

**Why this works:**
- Report structure without overwhelming the chat
- Summary is readable without interaction
- Each section can expand to reveal widgets, tables, or detailed narrative
- Natural for the "CEO reads headline, digs in where interested" use case

#### Pattern 4: Hybrid — Side Panel for Deep Dive

Keep a side panel available for *deep exploration*, not as the default. The inline widget shows the summary; clicking "Explore" opens a full interactive dashboard in a side panel.

```
Chat (main):                          Side Panel (on demand):
  "Here's your sprint report"         [Full interactive dashboard]
  [Inline velocity chart]    →click→  [Drill-down charts]
  [Inline quality table]              [Filterable tables]
  "Key risk: frontend bottleneck"     [Full incident timeline]
```

**Why this works:**
- Default is inline (fast, readable, in context)
- Power users can go deeper without losing chat context
- Matches the Claude Artifact UX but inverts the default (inline first, panel second)

### Implementation Principles

1. **Messages are arrays of typed parts** — Adopt AI SDK 5's part model. Text part, widget part, citation part, expandable-section part. Each renders via its own component.

2. **Tools return structured data, not prose** — Spark tools should return typed JSON (velocityData, riskAssessment, etc.). The frontend maps data shapes to widget components. The AI generates the surrounding narrative.

3. **Widget registry** — Define a registry of widget types (chart, table, metric-card, risk-badge, timeline, dependency-graph). Each maps tool-result-type → React component. New widgets are just new registry entries.

4. **Streaming-aware widgets** — Widgets should handle loading states (skeleton → data). AI SDK data parts support progressive updates via ID-based replacement.

5. **Mobile-first inline** — Inline widgets must work on mobile (iPhone viewport). Side panel is desktop-only. Design widgets as full-width blocks on mobile.

6. **Export** — Gemini's Google Docs export is the right instinct. V6 reports should be exportable (PDF, Markdown, shareable link). The inline widgets render as static charts in exports.

---

## 8. Anti-Patterns to Avoid

1. **Don't make the side panel the default** — Claude and ChatGPT's side panel pattern splits attention. Use it as an escape hatch, not the primary pattern.

2. **Don't generate charts as images** — ChatGPT's Code Interpreter renders matplotlib PNGs. These aren't interactive, can't be resized, and look different on every run. Use real chart components (Recharts, Nivo, etc.).

3. **Don't over-widget** — Not every response needs a chart. Text is the default. Widgets appear when they convey information better than prose. Let the AI judge this (like ChatGPT's canvas trigger training).

4. **Don't make widgets full-page** — Keep inline widgets compact (max ~300px height). Full dashboards go in the side panel.

5. **Don't couple widget rendering to model output** — The model should not generate React code or chart configs. It should return structured data, and the client maps it to components. This decouples AI capability from rendering.

---

## Sources

- OpenAI, "Introducing Canvas" (Oct 2024): https://openai.com/index/introducing-canvas/
- OpenAI Help, "Canvas Feature in ChatGPT": https://help.openai.com/en/articles/9930697
- OpenAI, "Introducing ChatGPT Search" (Oct 2024): https://openai.com/index/introducing-chatgpt-search/
- Anthropic, "Artifacts are now generally available" (Aug 2024): https://claude.com/blog/artifacts
- Claude Support, "What are artifacts and how do I use them": https://support.claude.com/en/articles/9487310
- Google, "Deep Research in Gemini" (Dec 2024): https://blog.google/products/gemini/google-gemini-deep-research/
- Vercel, "AI SDK 5" (Jul 2025): https://vercel.com/blog/ai-sdk-5
- Vercel AI SDK Docs, "Chatbot Tool Usage": https://ai-sdk.dev/docs/ai-sdk-ui/chatbot-tool-usage
- NN/g, "Generative UI and Outcome-Oriented Design": https://www.nngroup.com/articles/generative-ui/
- Perplexity API Docs: https://docs.perplexity.ai
