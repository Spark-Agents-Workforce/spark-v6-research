# Composio Integration Plan

## The Pattern: Service Account Per Org

Instead of requiring each team member to connect their own accounts, one admin connects org-wide service accounts. Spark sees all team activity.

```
Composio user: "org-wayfx"
  └── Connected accounts:
      ├── GitHub (OAuth — org admin scope → sees all repos)
      ├── Asana (OAuth — workspace access → sees all projects/tasks)
      ├── Slack (OAuth — workspace access → sees all channels)
      └── Notion (OAuth — workspace access → sees all pages)

Composio user: "org-heartandsoil"
  └── Connected accounts:
      ├── GitHub (org admin → sees their repos)
      └── Asana (workspace → sees their tasks)
```

## Why Service Account Over Per-User

| | Service Account | Per-User |
|---|---|---|
| Setup friction | One admin, one time | Every team member must connect |
| Coverage | Sees ALL team activity | Only sees activity from connected users |
| Onboarding | 3 clicks in settings | Training + adoption campaign |
| How enterprise tools do it | ✅ (LinearB, Jellyfish, Waydev) | ❌ |

## What Composio Replaces in v5

| v5 Code | Lines | Replaced By |
|----------|-------|-------------|
| `convex/github.ts` (webhook handler) | 210 | Composio `GITHUB_COMMIT_EVENT` + other triggers |
| `convex/signals.ts` (cron pullers) | 554 | Composio Asana/Slack/Notion triggers |
| `pullSignals` cron (30-min polling) | — | Real-time trigger delivery |
| `pullTicketMovement` cron (30-min polling) | — | Real-time trigger delivery |
| Manual webhook configuration docs | — | Composio Connect Links |

## Trigger Architecture

```
Composio Triggers
  ├── GITHUB_COMMIT_EVENT (per repo or org-level)
  ├── GITHUB_PULL_REQUEST_EVENT
  ├── GITHUB_ISSUES_EVENT
  ├── ASANA_TASK_UPDATED (workspace-level)
  ├── SLACK_MESSAGE_RECEIVED (workspace-level)
  └── ... (1000+ apps available)
         │
         ▼
  Composio webhook POST → Convex HTTP endpoint
         │
         ▼
  Normalize payload → insert into `events` table
         │
         ▼
  Scoring pipeline picks up events (existing cron)
```

## Composio Auth Model

- **Auth configs** define how authentication works per toolkit (OAuth2, API key, etc.)
- **Connected accounts** store per-user credentials (tokens, refresh logic)
- Composio handles token refresh automatically
- Connect Links = hosted OAuth pages, embeddable in our settings UI
- Custom OAuth apps supported for white-labeling

## Implementation Plan

### Phase 1: GitHub triggers
1. Create Composio auth config for GitHub with org admin scopes
2. Connect WayFX GitHub org as service account
3. Set up triggers for push, PR, issue, review events
4. Build Convex HTTP endpoint to receive Composio trigger payloads
5. Normalize GitHub trigger payload → `events` table schema
6. Verify events flow through existing scoring pipeline
7. Delete `convex/github.ts` and org webhook

### Phase 2: Asana + Slack triggers
1. Connect WayFX Asana workspace + Slack workspace
2. Set up triggers for task updates, messages, etc.
3. Extend normalization endpoint for Asana/Slack payloads
4. Delete `convex/signals.ts` and polling crons

### Phase 3: Settings UI
1. Build "Connect your tools" page in settings
2. Embed Composio Connect Links for each toolkit
3. Show connection status per org
4. Allow admin to manage triggers

### Phase 4: Heart & Soil
1. Connect H&S org tools as separate Composio user
2. Same trigger setup, same pipeline
3. Multi-tenant: events route to correct org via Composio user ID mapping

## Open Questions

### ✅ RESOLVED: Trigger Granularity (S-10)

**Answer: No org-level GitHub triggers.** Composio has only 6 per-repo trigger types (commit, PR, issue, label, star, follower). Each requires `owner` + `repo` config. WayFX (58 repos) would need 232 triggers. No batch API. No GitHub App support.

**Decision: Hybrid ingestion.** Keep native GitHub org webhook for event ingestion (1 webhook, all repos, all events, free, unlimited). Use Composio for Asana/Slack/Notion where it adds real value (managed OAuth, trigger delivery, 250+ tool APIs).
- Composio free tier = 20K calls/mo. Is that enough for WayFX volume? What's the paid tier look like?
- Webhook payload format — how much normalization do we need vs. raw passthrough?
- Composio managed auth polling minimum = 15 min. For GitHub this doesn't matter (webhook triggers are real-time). For apps without webhooks, is 15 min acceptable?
