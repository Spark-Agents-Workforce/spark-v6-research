# Context7 Library Map — Spark v6 Stack

Quick-reference for pulling live docs during build. Use: `ctx7 docs <ID> "<query>"`

## Core Platforms

| Platform | Library ID | Snippets | Score | Notes |
|----------|-----------|----------|-------|-------|
| **Convex** (full docs) | `/websites/convex_dev` | 2,638 | 88.99 | Best overall Convex source |
| **Convex** (llms.txt) | `/llmstxt/convex_dev_llms-full_txt` | 5,340 | 84.65 | Highest snippet count |
| **Convex Agent** (`@convex-dev/agent`) | `/get-convex/agent` | 23 | 84.22 | Threads, streaming, tools |
| **Convex RAG** (`@convex-dev/rag`) | `/get-convex/rag` | 60 | 83.28 | Vector search, chunking, embeddings |
| **Anthropic TS SDK** | `/anthropics/anthropic-sdk-typescript` | 152 | 80.03 | Claude API, streaming, tool use |
| **Claude Managed Agents** | `/websites/platform_claude_en_managed-agents` | 616 | 82.10 | Sessions, turns, MCP, long-running |
| **Composio** (SDK) | `/composiohq/composio` | 3,011 | 84.50 | TS/Python SDK |
| **Composio** (full docs) | `/websites/composio_dev` | 42,263 | 80.72 | Triggers, auth, tools — most comprehensive |
| **Clerk** (docs) | `/clerk/clerk-docs` | 4,874 | 90.37 | Auth, orgs, JWT, multi-tenant — highest quality |
| **Clerk** (skills) | `/clerk/skills` | 344 | 87.00 | Framework-specific integration guides |
| **Vercel AI SDK** | `/vercel/ai` | 5,472 | 90.45 | streamText, useChat, tools, agents — v6 available |
| **Next.js** | `/vercel/next.js` | 2,505 | 87.79 | App Router, v16 available |
| **Next.js** (full docs) | `/llmstxt/nextjs_llms-full_txt` | 40,721 | 78.02 | Highest snippet count |
| **Vercel** (platform) | `/websites/vercel` | 11,897 | 78.62 | Deployment, edge, config |

## Version-Specific IDs

| Library | Version ID |
|---------|-----------|
| Next.js 16.2 | `/vercel/next.js/v16.2.2` |
| Vercel AI SDK v6 | `/vercel/ai/ai_6.0.0-beta.128` |
| Composio v0.10 | `/composiohq/composio/v0.10.2` |

## Usage Pattern

```bash
# Example: How does @convex-dev/agent handle streaming?
ctx7 docs /get-convex/agent "streaming messages thread subscriptions"

# Example: Composio trigger setup for GitHub events
ctx7 docs /websites/composio_dev "triggers GitHub webhook events service account"

# Example: Clerk org-scoped JWT in Next.js
ctx7 docs /clerk/clerk-docs "organization JWT claims multi-tenant nextjs"

# Example: Claude Managed Agents MCP connection
ctx7 docs /websites/platform_claude_en_managed-agents "MCP server connection sessions"

# Example: AI SDK v6 streamText with tools
ctx7 docs /vercel/ai "streamText tool calling streaming UIMessage parts"
```
