# Observatory QA System — Max Power Automated Testing

## Why

We shipped 13 commits in one morning. Users hit broken sidebar navigation, stuck UI states, dead messages, and disappearing animations. We caught them through manual investigation — JD clicking around and reporting bugs, then hours of browser debugging and code auditing.

That's not sustainable. Every deploy should be verified by machines before a human ever sees it.

## What

A fully automated QA system that spins up 20 parallel cloud browsers, tests every critical user flow, collects errors from Sentry, and delivers a go/no-go report — all triggered by a single command or automatically on every deploy.

## How It Works

```
Deploy lands on Vercel
        │
        ▼
Observatory QA Command fires
        │
        ├── 1. BASELINE
        │     Query Sentry MCP for current unresolved errors
        │     Record error count + IDs as baseline
        │
        ├── 2. SPIN UP
        │     Create 20 Browserbase cloud browser sessions
        │     Each session inherits a shared Context (Clerk auth
        │     cookies — logged in once, reused forever)
        │
        ├── 3. DISPATCH
        │     Spawn 20 OpenClaw subagents in parallel
        │     Each agent invokes one Browserbase Function:
        │
        │     ┌─────────────────────────────────────────────┐
        │     │  Agent 1:  Send a message, verify response  │
        │     │  Agent 2:  Click sidebar, verify navigation │
        │     │  Agent 3:  Delete a thread                  │
        │     │  Agent 4:  Create new chat                  │
        │     │  Agent 5:  Stop button during generation    │
        │     │  Agent 6:  Timeout recovery (wait 60s)      │
        │     │  Agent 7:  Tool cards render + collapse     │
        │     │  Agent 8:  Leaderboard loads real data      │
        │     │  Agent 9:  Quick prompts work               │
        │     │  Agent 10: Thinking shimmer appears          │
        │     │  Agent 11: Text streams (not dumps)         │
        │     │  Agent 12: Org switcher works               │
        │     │  Agent 13: Mobile viewport layout           │
        │     │  Agent 14: Thread history pagination        │
        │     │  Agent 15: Error state displays correctly   │
        │     │  Agent 16: Empty state / greeting page      │
        │     │  Agent 17: Auth redirect (logged out)       │
        │     │  Agent 18: Console errors = 0               │
        │     │  Agent 19: Page load < 3 seconds            │
        │     │  Agent 20: Full happy path end-to-end       │
        │     └─────────────────────────────────────────────┘
        │
        ├── 4. EXECUTE
        │     Each Browserbase Function runs a Playwright script
        │     in an isolated cloud Chromium browser:
        │
        │       const browser = chromium.connectOverCDP(ctx.session.connectUrl)
        │       → Navigate to app.sparkagents.com
        │       → Already logged in (Context has Clerk cookies)
        │       → Run test steps
        │       → Capture console errors
        │       → Return { passed: bool, details: string, errors: [] }
        │
        │     Every session is auto-recorded (video replay on failure)
        │
        ├── 5. COLLECT
        │     All 20 agents report back structured results
        │     Observatory aggregates: passed / failed / errors
        │
        ├── 6. SENTRY DIFF
        │     Query Sentry MCP again
        │     Compare against baseline
        │     New errors = regressions introduced by this deploy
        │     Cross-reference: which test triggered which new error
        │
        └── 7. REPORT
              ┌──────────────────────────────────────┐
              │  🔭 QA REPORT — Deploy aae8633       │
              │                                      │
              │  ✅ 18/20 tests passed               │
              │  ❌ 2 failures:                      │
              │     • Thinking shimmer (flash <1s)    │
              │     • Text streaming (dumps at once)  │
              │                                      │
              │  🔴 1 new Sentry error:              │
              │     NEXTJS-R: Hooks violation         │
              │     Triggered by: Test 4 (new chat)   │
              │     Video: browserbase.com/session/…  │
              │                                      │
              │  ⏱ Total time: 3m 42s                │
              │  🌐 20 parallel browsers              │
              └──────────────────────────────────────┘
              │
              ├── If critical failures → block + alert JD via iMessage
              └── If all pass → ✅ deploy confirmed clean
```

## The Stack

| Layer | Tool | Role |
|-------|------|------|
| **Cloud Browsers** | Browserbase | 20 parallel isolated Chromium sessions in the cloud. No local machine limits. Auto-recorded with video replay. |
| **Auth Persistence** | Browserbase Contexts | Log into Clerk once. Save cookies/localStorage as a Context. Every new session starts already authenticated. |
| **Test Scripts** | Browserbase Functions + Playwright | Serverless browser automation. Each test is a deployed function. Invoke via API, get JSON results. |
| **Orchestration** | OpenClaw Subagents | `sessions_spawn` 20 agents in parallel. Each agent invokes one test function and reports back. |
| **Error Collection** | Sentry MCP | Official Sentry MCP server. Agents query issues, stack traces, Seer AI analysis. Baseline → diff → new regressions. |
| **Reporting** | Observatory | Aggregates all results. Generates report. Sends to JD via iMessage. Optionally blocks deploy. |

## Auth Solution

The hardest part of automated browser testing is authentication. Browserbase Contexts solve this completely:

1. **Once:** Create a Context, open a session, log into Clerk manually or via Playwright
2. **Save:** The Context persists cookies, localStorage, session tokens — encrypted at rest
3. **Reuse:** Every test session passes `contextId` — starts already logged in
4. **Refresh:** If Clerk tokens expire, one session re-authenticates and updates the Context

No test accounts. No auth bypass. No token injection. Real production auth, persisted.

## Build Plan

| Phase | Time | What | Value |
|-------|------|------|-------|
| **1** | 30 min | Wire Sentry MCP to OpenClaw | Instant automated error triage on demand |
| **2** | 2 hrs | Browserbase account + first test function deployed | Proof of concept: one cloud browser, one test, result back |
| **3** | 3 hrs | 10 core test functions + Context auth setup | Core test suite running in parallel cloud browsers |
| **4** | 2 hrs | Full 20-test orchestration via OpenClaw subagents | "Run QA" command spawns 20 parallel tests, aggregated report |
| **5** | 1 hr | Vercel deploy hook + iMessage alerts | Automatic QA on every production deploy |

## Cost

| Item | Monthly |
|------|---------|
| Browserbase (Startup plan, 10 concurrent) | ~$100 |
| Anthropic (20 subagents × Sonnet per QA run, ~5 runs/day) | ~$30 |
| Sentry | Already paying |
| OpenClaw | Already running |
| **Total** | **~$130/mo** |

## What This Replaces

| Before | After |
|--------|-------|
| JD clicks around and finds bugs | 20 browsers click around simultaneously |
| Observatory manually investigates via browser tool | Automated scripts with video replay |
| Check Sentry CLI manually | Sentry MCP auto-diffs before/after deploy |
| Hours of debugging | 4-minute automated report |
| Bugs reach production | Bugs caught before JD ever sees them |
