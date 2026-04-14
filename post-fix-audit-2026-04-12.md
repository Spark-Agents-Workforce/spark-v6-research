# Post-Fix Audit — 2026-04-12

Auditor: Observatory (subagent)
Files reviewed: `spec/api.md`, `spec/ux/agents.md`, `spec/ux/chat.md`, `spec/ux/pulse.md`, `spec/ux/findings.md`, `spec/knowledge.md`, `spec/stack.md`

---

## Fix Verification

### 1. System Agent Runtime ✅ PASS

**Requirement:** Extractor/Synthesizer run on Convex `generateText`, NOT Managed Agents. Only Dream Cycle and Customer Agents use Managed Agents.

| File | Location | Status |
|------|----------|--------|
| `agents.md` | Three-Tier table | ✅ System agents → "Convex actions (`generateText`)" |
| `agents.md` | Three-Tier table | ✅ Computational layer → "Managed Agents" |
| `agents.md` | Three-Tier table | ✅ Customer agents → "Managed Agents" |
| `api.md` | Pipe 3 table | ✅ Extractor → "Messages API (`generateText` from Convex action)" |
| `api.md` | Pipe 3 table | ✅ Synthesizer → "Messages API (`generateText` from Convex action)" |
| `api.md` | Pipe 3 table | ✅ Computational Layer → "Managed Agents" |
| `api.md` | "Why two runtimes" section | ✅ Clearly distinguishes the two runtimes |
| `api.md` | Decision A-4 | ✅ "Messages API for extraction/synthesis (batch generateText), Managed Agents for computational layer" |
| `stack.md` | Anthropic row | ✅ "Computational layer via Managed Agents" — doesn't specify system agent runtime but doesn't contradict |
| `knowledge.md` | Dream Cycle section | ✅ "runs overnight via Claude Managed Agents" (only refers to Dream Cycle, not extraction/synthesis) |

**Minor note:** `agents.md` says "Convex actions (`generateText`)" while `api.md` says "Messages API (`generateText` from Convex action)". Both are correct (AI SDK's `generateText` calls the Messages API under the hood), but the terminology differs. Not a blocker — `agents.md` emphasizes the Convex execution context, `api.md` emphasizes the Anthropic API being called.

---

### 2. Archived Status ✅ PASS

**Requirement:** `status` enum should include "archived" (5 states: draft, active, paused, errored, archived). Both Data from DB and Agent Lifecycle.

| File | Location | Status |
|------|----------|--------|
| `agents.md` | Data from DB → status | ✅ `"draft" \| "active" \| "paused" \| "errored" \| "archived"` — all 5 |
| `agents.md` | Agent Lifecycle diagram | ✅ All 5 states present with descriptions |
| `agents.md` | Agent Lifecycle descriptions | ✅ "Archived — soft delete. Run history preserved. Can restore." |

**⚠️ Lifecycle diagram transition gap (pre-existing, not introduced by fix):**

The lifecycle diagram shows:
```
draft → active ↔ paused
                ↘ errored → active (fix + resume)
                          → archived
```

This implies `archived` is only reachable from `errored`. But the detail view header says "edit / pause / **archive**" — implying archive is available from any state (active, paused). The diagram should probably show `active → archived` and `paused → archived` transitions too.

---

### 3. Tool Count (8 tools) ✅ PASS

**Requirement:** ALL specs should say 8 tools, not 7.

| File | Location | Status |
|------|----------|--------|
| `chat.md` | Section header | ✅ "## 8 Spark Tools" |
| `chat.md` | Tool table | ✅ 8 rows listed |
| `pulse.md` | Architecture section | ✅ "Same 8 tools (7 query/knowledge + `createAgent`)" |
| `api.md` | Pipe 2 section | ✅ "**8 Tools:**" |
| `api.md` | Pipe 2 tool table | ✅ 8 rows listed |
| `api.md` | Decision A-3 | ✅ "8 tools" |

No file contains "7 tools" or "seven tools" anywhere.

---

### 4. Findings Reference ✅ PASS

**Requirement:** Every spec should reference findings as `knowledgePages (type: "finding")`, NOT as a separate `findings` table.

| File | Location | Status |
|------|----------|--------|
| `agents.md` | Data from DB | ✅ `knowledgePages` (type: `"finding"`) |
| `pulse.md` | Data from DB | ✅ `knowledgePages` (type: `"finding"`) |
| `findings.md` | Data Architecture | ✅ "Findings are knowledge pages (`knowledgePages` table, `type: "finding"`)" |
| `findings.md` | Decision U-55 | ✅ "Findings are knowledge pages (`knowledgePages` table, `type: "finding"`)" |
| `api.md` | Pipe 3 flow | ✅ "write to knowledgePages (type: "finding")" |
| `api.md` | Pipe 4 flow | ✅ "Write Finding → knowledgePages (type: "finding")" |
| `api.md` | Pipe 7 table | ✅ "Findings \| `knowledgePages` (type: finding)" |

No spec references a standalone `findings` table. Grep confirmed zero matches.

---

### 5. Goals Reference ⚠️ PARTIAL PASS

**Requirement:** `pulse.md` should reference goals as `knowledgePages (type: "goal")`. No spec should reference a standalone `goals` table.

| File | Location | Status |
|------|----------|--------|
| `pulse.md` | Data from DB | ✅ `knowledgePages` (type: `"goal"`) |
| All other specs | Everywhere | ✅ No standalone `goals` table referenced |
| `settings.md` | Goals section | ✅ "likely as knowledge pages (`type: "goal"`)" |

**⚠️ NEW INCONSISTENCY:** `knowledge.md` does not list `"goal"` as a knowledge type. The Knowledge Types table and decision K-6 say "Six knowledge types: fact, pattern, decision, entity, project, question" — `goal` is missing. If goals live in `knowledgePages (type: "goal")`, then `goal` must be a knowledge type. See Issue #1 below.

---

### 6. Pulse Thread Identification ✅ PASS

**Requirement:** `chat.md` should document `threadOrgs.purpose` and `lastVisitAt`. `pulse.md` should reference `threadOrgs.purpose = "pulse"`.

| File | Location | Status |
|------|----------|--------|
| `chat.md` | Auth + Threads section | ✅ `threadOrgs` mapping: `threadId + orgId + userId + purpose + lastVisitAt` |
| `chat.md` | Auth + Threads section | ✅ `purpose`: `"chat"` (default) \| `"pulse"` |
| `chat.md` | Auth + Threads section | ✅ `lastVisitAt`: timestamp updated on page load |
| `chat.md` | Auth + Threads section | ✅ Pulse thread lookup: `threadOrgs.byOrgAndPurpose(orgId, "pulse", userId)` |
| `pulse.md` | Architecture section | ✅ `threadOrgs.purpose = "pulse"` |
| `pulse.md` | Briefing prompt | ✅ Uses `{lastVisitAt}` in the prompt template |

---

### 7. Description Field ✅ PASS

**Requirement:** `agents.md` Data from DB should include `description` in the agentDefinitions schema.

| File | Location | Status |
|------|----------|--------|
| `agents.md` | Data from DB → agentDefinitions | ✅ `name`, `description` (short summary) |
| `api.md` | Pipe 4 mapping table | ✅ `description` → `description` (Direct) |

---

## New / Remaining Inconsistencies

### Issue #1: K-6 Knowledge Types Count Is Stale ⚠️ HIGH

**Location:** `knowledge.md`, decision K-6 and Knowledge Types table

**Problem:** K-6 says "Six knowledge types: fact, pattern, decision, entity, project, question." But `knowledgePages` now stores at least 8 types:

| # | Type | Where referenced |
|---|------|-----------------|
| 1 | fact | knowledge.md |
| 2 | pattern | knowledge.md |
| 3 | decision | knowledge.md |
| 4 | entity | knowledge.md |
| 5 | project | knowledge.md |
| 6 | question | knowledge.md |
| 7 | **finding** | agents.md, pulse.md, findings.md, api.md |
| 8 | **goal** | pulse.md, settings.md |

**Fix needed:** Update knowledge.md Knowledge Types table to include `finding` and `goal`. Update K-6 to say "Eight knowledge types." Add rows for both types with descriptions and frontmatter details.

---

### Issue #2: U-53 Decision Number Collision ⚠️ HIGH

**Problem:** Three different specs use U-53 for three different decisions:

| File | U-53 Means |
|------|-----------|
| `findings.md` | "Findings are the output of the computational layer" |
| `settings.md` | "Settings is minimal. Customer sees connected tools, team, org basics." |
| `api.md` A-15 | References U-53 for Composio whitelabeling |

Additionally, U-54 has a collision:

| File | U-54 Means |
|------|-----------|
| `findings.md` | "Seven Finding types: contradiction, strategic gap, ..." |
| `settings.md` | "Three roles: Admin, Member, Viewer. Clerk-managed." |

**Fix needed:** Renumber decisions to eliminate collisions. Settings decisions should get unique numbers (e.g., U-57, U-58).

---

### Issue #3: Lifecycle Diagram Missing Transitions ⚠️ MEDIUM

**Location:** `agents.md`, Agent Lifecycle section

**Problem:** The ASCII lifecycle diagram shows `archived` only reachable from `errored`:
```
draft → active ↔ paused
                ↘ errored → active (fix + resume)
                          → archived
```

But the detail view section says the header has "edit / pause / **archive**" — implying any active or paused agent can be archived directly, not just errored ones.

**Fix needed:** Either update the diagram to show `active → archived` and `paused → archived` transitions, or clarify that archiving is only for errored agents (and change the detail view description accordingly).

---

### Issue #4: `inputTokens` in Usage Table — No Issue ✅

**Location:** `api.md`, Usage table schema

**Status:** The usage table uses camelCase (`inputTokens`, `outputTokens`, `cacheReadTokens`, `cacheWriteTokens`). This is correct — it's a Convex/JS table, and the code processing Managed Agents SSE events (`model_usage.input_tokens`) would naturally map snake_case to camelCase on write. No fix needed.

---

### Issue #5: No Remaining `beliefs` or `investigations` Table References ✅

**Status:** Grep found:
- `belief` appears only as a **widget type** in chat.md ("belief" in the widget catalog) and as a concept in U-43 ("belief states"). No `beliefs` table referenced.
- `investigation` appears only as a **concept** (Dream Cycle + investigations) and a **widget type** ("investigation-timeline"). No `investigations` table referenced.

Both are used correctly as concepts/widgets, not as standalone database tables.

---

### Issue #6: Minor Runtime Terminology Divergence ℹ️ LOW

**Location:** `agents.md` Three-Tier table vs `api.md` Pipe 3 table

| Spec | Term for system agent runtime |
|------|------------------------------|
| `agents.md` | "Convex actions (`generateText`)" |
| `api.md` | "Messages API (`generateText` from Convex action)" |

Both are correct (AI SDK's `generateText` calls the Messages API), but a reader cross-referencing could be confused. Consider aligning on one phrasing — "Convex actions (`generateText`)" is cleaner since the Messages API is an implementation detail.

---

## Summary

| Fix | Status | Notes |
|-----|--------|-------|
| 1. System agent runtime | ✅ PASS | Correctly applied everywhere |
| 2. Archived status | ✅ PASS | Both sections correct; lifecycle diagram transitions could be richer |
| 3. Tool count (8) | ✅ PASS | All specs say 8 |
| 4. Findings as knowledgePages | ✅ PASS | Consistent everywhere |
| 5. Goals as knowledgePages | ⚠️ PARTIAL | pulse.md correct, but knowledge.md K-6 doesn't list "goal" or "finding" as types |
| 6. Pulse thread ID | ✅ PASS | Both specs aligned |
| 7. Description field | ✅ PASS | Present in agentDefinitions schema |

| New Issue | Severity | Summary |
|-----------|----------|---------|
| #1 K-6 type count stale | ⚠️ HIGH | Says 6 types, should be 8 (missing finding + goal) |
| #2 U-53/U-54 collision | ⚠️ HIGH | Same decision numbers used for different things across specs |
| #3 Lifecycle diagram gaps | ⚠️ MEDIUM | archived only from errored, but UI implies from any state |
| #6 Runtime term divergence | ℹ️ LOW | Different phrasing for same concept across agents.md/api.md |

**Bottom line:** 6 of 7 fixes fully verified. Fix #5 (goals) is correct where applied but exposed a pre-existing gap in `knowledge.md`. Two decision number collisions (U-53, U-54) need renumbering. Knowledge type count (K-6) needs updating to reflect finding + goal types.
