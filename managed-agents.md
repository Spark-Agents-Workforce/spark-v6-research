# Claude Managed Agents — Where It Fits

## Overview

Claude Managed Agents (beta, `managed-agents-2026-04-01`) provides a pre-built, configurable agent harness running in managed infrastructure. Key properties:

- **Long-running sessions** — minutes to hours
- **Managed containers** — bash, file I/O, web search, web fetch
- **MCP support** — connect to external tool providers
- **Stateful** — files persist within a session
- **SSE streaming** — events streamed back to caller
- **Built-in caching + compaction** — efficient context management

## The Decision: Two AI Runtimes

### Interactive Layer → Stays on Convex (`@convex-dev/agent`)

The Spark chat agent runs INSIDE Convex as a Convex action. This is critical:

1. **Direct database access** — `runOneoffQuery` executes Convex queries against the DB. Moving outside means every data access becomes an API call.
2. **Real-time streaming** — UI gets instant token-by-token via Convex subscriptions. Managed Agents uses SSE — would need bridging.
3. **Thread management** — `@convex-dev/agent` already handles threads, messages, persistence, streaming.
4. **Latency** — interactive chat needs sub-5-second responses. Can't afford container startup + MCP round-trips.

### Computational Layer → Claude Managed Agents

When Spark needs to think deeply:
- **Notices an absence signal** — "Kevin hasn't committed in 3 days, usually ships daily"
- **Investigates** — browse recent PRs, check Asana tasks, cross-reference Slack
- **Multi-step reasoning** — update beliefs about team health, test hypotheses
- **Deep analysis** — takes minutes, reads files, browses the web

This is exactly what Managed Agents is designed for:
- Long-running execution (minutes to hours)
- Container with bash, files, web tools
- MCP connection back to Convex for data access
- Reports findings back → stored in Convex

### The Flow

```
Convex cron detects anomaly
    │
    ▼
Starts Claude Managed Agent session
  ├── Agent definition: investigator prompt + tools
  ├── Environment: packages + network access
  ├── MCP: connected to Convex (read org data)
  └── Web tools: browse PRs, issues, external context
    │
    ▼
Agent investigates (minutes)
    │
    ▼
Reports findings via API → Convex stores results
    │
    ▼
Spark surfaces findings in next chat or proactively
```

## Why NOT Managed Agents for Everything

| Concern | Detail |
|---------|--------|
| **Database access** | Agent runs outside Convex. Every query = API call through MCP. Latency on every tool call. |
| **Streaming bridge** | Managed Agents streams via SSE. Our frontend uses Convex subscriptions. Would need SSE → Convex → subscription bridge. |
| **Thread storage** | Would STILL need Convex tables for frontend to read from. Duplicates `@convex-dev/agent`. |
| **Scoring/synthesis** | Batch jobs (fire-and-forget `generateText`). Managed Agents is overkill. |
| **Beta status** | API may change. Not yet production-hardened. |
| **Cost** | Container time + model calls. Current Convex actions just pay for model tokens. |

## Implementation Plan

### Phase 1: Spike
1. Create a Managed Agent definition (investigator persona)
2. Set up an environment with network access
3. Connect MCP to Convex (use existing `packages/observatory-mcp/` as starting point)
4. Test: start session → agent queries Convex data → agent browses web → reports findings

### Phase 2: Anomaly Investigation
1. Define anomaly triggers (absence detection, velocity drops, etc.)
2. Convex cron detects anomaly → starts Managed Agent session
3. Agent investigates using MCP + web tools
4. Findings stored in Convex (new `investigations` table?)
5. Spark surfaces findings in chat

### Phase 3: Belief System
1. Agent maintains beliefs about team members, projects, momentum
2. Investigations update beliefs with evidence
3. Beliefs inform Spark's proactive suggestions
4. Progressive trust: observe → inform → advise → act

## Managed Agent Configuration

```typescript
// Agent definition
const agent = await client.beta.agents.create({
  name: "Spark Investigator",
  model: "claude-sonnet-4-6",  // Sonnet for investigations (cost-effective)
  system: investigatorPrompt,
  tools: [
    { type: "agent_toolset_20260401" },  // bash, files, web
    { type: "mcp_20250326", server_url: convexMcpUrl }  // Convex data access
  ]
});

// Environment
const env = await client.beta.environments.create({
  name: "spark-investigator",
  packages: ["node", "jq"],
  network: { outbound: "allow" }
});

// Start investigation
const session = await client.beta.sessions.create({
  agent_id: agent.id,
  environment_id: env.id
});

await client.beta.sessions.turn(session.id, {
  role: "user",
  content: `Investigate: Kevin's commit velocity dropped to 0 for 3 days. 
  His average is 4 commits/day. Check his recent PRs, Asana tasks, and 
  any Slack mentions. Report what you find.`
});
```
