# Adversarial Spec Audit — 2026-04-12

Read all 15 spec files. Most of the spec is clean and internally consistent. Three real issues, a few minor things, and a bunch of stuff that checked out fine.

---

## Real Issues

### 1. Decision Number Collision: U-45 through U-52 (CRITICAL)

The README.md master decision list and agents.md assign **completely different meanings** to U-45 through U-52.

**README.md says:**
| # | Meaning |
|---|---------|
| U-45 | Findings are the output of the computational layer |
| U-46 | Seven Finding types |
| U-47 | Findings are knowledge pages (extra fields: severity, status, implication, findingType) |
| U-48 | Findings are atoms, Pulse is the narrative |
| U-49 | Findings delivery: surface + annotations + Pulse + Chat |
| U-50 | Knowledge surface is search-first |
| U-51 | Knowledge page view: Compiled Truth on top |
| U-52 | One page component, two modes |

**agents.md says:**
| # | Meaning |
|---|---------|
| U-45 | Agents 1.0: tools for the Spark user |
| U-46 | Agents page is a roster |
| U-47 | Agent creation on Agents page (templates + describe) |
| U-48 | Agent output delivery via Composio |
| U-49 | Default output: Findings feed + knowledge base |
| U-50 | Event triggers: schedule + event conditions |
| U-51 | Cost controls: per-agent monthly budget cap |
| U-52 | Multi-agent orchestration: not V6 |

**This causes real confusion.** U-36 in the README says "Superseded by U-47" — meaning the agents.md version (agent creation). But a reader of the README looks up U-47 and finds the Findings version. The `createAgent` tool in api.md and chat.md cites "(U-47)" meaning the agents version.

The README then *also* includes U-57 through U-60, which duplicate the Findings decisions:
- U-57 ≈ U-45 (but adds "Customer agents also write Findings")
- U-58 = U-46 (identical)
- U-59 ≈ U-47 (but adds `sourceAgent` to extra fields)
- U-60 ≈ U-48 (identical)

**Impact:** A coding agent told "implement U-47" gets the wrong spec depending on which file it reads. Cross-references between files are broken.

**Fix:** Renumber agents.md decisions to U-55 through U-62 (or whatever the next available block is), remove the duplicate U-45–U-48 from the README, and keep U-57–U-60 as the canonical Findings decisions.

---

### 2. System Agent Runtime Contradiction (MODERATE)

**ARCHITECTURE.md says:**
```
| Extractor   | Managed Agent |
| Synthesizer | Managed Agent |
| Linter      | Managed Agent |
```

**api.md and agents.md say:**
- Extractor → `generateText` from Convex action (Messages API)
- Synthesizer → `generateText` from Convex action (Messages API)
- Computational Layer → Managed Agents

This isn't a semantic quibble — these are fundamentally different runtimes. `generateText` runs inline in a Convex action (fast, cheap, no container). Managed Agents spin up a sandboxed session with bash, web, MCP (heavier, more capable, more expensive). api.md explicitly explains WHY extractor/synthesizer use the lighter runtime: "They're just `generateText` calls inside Convex actions. Fast, cheap, simple."

agents.md confirms api.md's version in its three-tier table:
```
| System agents        | Convex actions (generateText) | Extractor, Synthesizer |
| Computational layer  | Managed Agents                | Dream Cycle, investigations |
```

**ARCHITECTURE.md is the outlier.** Two spec files agree on `generateText`; ARCHITECTURE.md disagrees.

**Impact:** A coder reading ARCHITECTURE.md first would build the extractor as a Managed Agent session — wrong approach, wrong complexity, wrong cost.

**Fix:** Update ARCHITECTURE.md system agent table to show `generateText` for Extractor and Synthesizer.

---

### 3. ARCHITECTURE.md Undersells the Computational Layer (MODERATE)

ARCHITECTURE.md calls the third system agent "Linter" and describes it as:
> "Knowledge maintenance: contradictions, staleness, gaps, orphans"

But api.md, findings.md, and the narrative all describe it as the **Computational Layer** — a strategic reasoning engine that produces Findings:
> "Reason over the full knowledge base → produce Findings"
> "Not an absence detector. Not a work tracker. A strategic thinking partner."

The "Linter" name and "knowledge maintenance" description capture maybe 30% of what this agent does. The Dream Cycle isn't just fixing broken links — it's producing strategic intelligence ("60% maintenance for 3 months — nobody named it a choice").

**Impact:** A coder building the "Linter" from ARCHITECTURE.md would build a maintenance bot, not the strategic reasoning engine described everywhere else.

**Fix:** Rename to "Computational Layer" in ARCHITECTURE.md. Update description to match api.md/findings.md.

---

## Minor Issues

### 4. Decision Gap: U-55 and U-56 Missing

U-54 jumps to U-57 in the README. These numbers are unassigned. Not wrong — probably decisions that were absorbed or superseded — but unexplained. If agents.md gets renumbered (fix for #1), these slots could absorb some of those.

### 5. Knowledge Type Count: 8 vs 7 in UX Spec

spec/knowledge.md and K-6 declare **8 types**: fact, pattern, decision, entity, project, question, finding, goal.

ux/knowledge.md "Data from DB" section lists only **7 types** — `goal` is missing:
> **Type**: fact, pattern, decision, entity, project, question, finding

The UI tab mock also shows 7 filter categories (no Goals tab). Settings says goals placement is "TBD — likely as knowledge pages (type: 'goal') or a dedicated section on Pulse."

This is probably intentional design ambiguity (goals exist as a type but the browse UX isn't resolved). But the Data from DB section should list all 8 types to match the spec, with a note that the Goals tab is TBD.

### 6. Finding Extra Fields: Three Different Listings

| Source | Fields listed |
|--------|-------------|
| README U-47 | severity, status, implication, findingType |
| README U-59 | severity, status, implication, findingType, sourceAgent |
| findings.md body | severity, status, implication, findingType, sourceAgent, sourceRun |

`sourceRun` (Managed Agent session ID for traceability) only appears in the findings.md body. The decisions don't mention it. Minor — the body text is more detailed than the summary — but a coder implementing the schema from the decision table alone would miss `sourceRun`.

---

## Clean (Checked and Verified)

| Check | Status |
|-------|--------|
| v4/v5 references | ✅ None found. One intentional backward ref in chat.md ("Replaces v5 bugs B1/F-002") — context, not leftover. |
| Tool count | ✅ 8 everywhere (api.md, chat.md, README U-24). |
| Table names | ✅ `knowledgePages` used consistently. Findings and goals correctly described as types within that table. |
| Knowledge types (spec level) | ✅ 8 types listed consistently in spec/knowledge.md and K-6. |
| Agent status enum | ✅ 5 states (draft, active, paused, errored, archived) consistent across agents.md lifecycle diagram and field definition. |
| threadOrgs fields | ✅ `purpose` and `lastVisitAt` present in chat.md. Pulse correctly references both. |
| Model names | ✅ `claude-sonnet-4-6` and `claude-opus-4-6` everywhere. |
| Narrative consistency | ✅ vision.md, narrative.md, NARRATIVE.md, and language.md all tell the same story without contradictions. |
| NARRATIVE.md vs spec/narrative.md | ✅ Identical content (the root NARRATIVE.md is a copy of spec/narrative.md). |
| MCP tools | ✅ 4 tools consistently: spark_search, spark_ask, spark_entity, spark_push. |
| Widget count | ✅ 24 types referenced consistently. |
| Composio user model | ✅ `user_id = orgId` consistent across api.md, stack.md, settings.md. |
| Auth model | ✅ Consistent across all files. orgQuery/orgMutation pattern, Clerk JWT, API keys org-scoped. |
| Brain config location | ✅ `brainConfigs` table for Spark Chat, `agentDefinitions` table for system agents. Consistent. |

---

## Summary

The spec is in good shape. The narrative, knowledge architecture, UX specs, and API design are internally consistent. The three issues above are real but contained:

1. **Decision collision (U-45–U-52)** — needs renumbering. This is the only one that could cause a coder to implement the wrong thing.
2. **ARCHITECTURE.md runtime mismatch** — needs a one-line fix in a table.
3. **ARCHITECTURE.md naming** — "Linter" → "Computational Layer", description update.

Everything else checked out.
