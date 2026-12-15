---
name: legacy-report-migration
description: "Rebuild a client's daily Northbeam or Triple Whale reports (share link or screenshots) as WorkMagic saved views, saying what didn't carry over. Not for GA, Amplitude or ad-platform reports."
category: onboarding
requires: wm-skills-read
risk: R1
version: 0.1.0
last-updated: 2026-11-25
---

# Legacy report migration

Rebuild the layout, not the old numbers: every rebuilt report uses the daily model. Only the 1–3 reports the user opens most.

Full method (getting the reports, Triple Whale MCP, Moby share pages, report spec, translation, metric map) → references/legacy-report-migration.md. Card 12 (old reports) → references/cards.md. Edge cases → references/edge-cases.md.

## Two ways this runs

| | On its own | Inside onboarding |
|-|-|-|
| Started by | The user asks, or pastes a Moby share link | The onboarding-build-routines skill (Saved views), when the user picks "Build from my old reports" |
| Old tool | Account records (account overview) or pixel parameters; confirm once | Known from choose-model Step 1 |
| Daily model | Account records. None → infer it (calibration saved → iDDA; else the model on existing goals and views), provisional, and say so next to the links | From the progress record |
| Groupings that need a naming dimension | Load the **use-case-saved-view** skill, references/naming-rules.md, for each grouping the report uses | Same |
| Reports waiting for a dimension | Record them in the account records; add the dimension the next time this skill or onboarding runs | `build_routines.views[].waiting_for` in the progress record |
| When done | One line per report with its link and "was in <old tool>"; then the naming rules the reports need | Same, then back to onboarding-build-routines |

## Where this runs

The same skill runs in Justin and in Claude. Everything else in this skill is the same on both; only these differ:

| | Justin | Claude |
|-|-|-|
| You are | Justin, WorkMagic's agent | Claude |
| WorkMagic tools | Built in | The WorkMagic platform connector. A tool that isn't there: make the full proposal, say where to save it in WorkMagic, and record it as pending |
| Triple Whale connector | Justin's Triple Whale connector | Claude's Triple Whale connector (Settings › Connectors). Never one from the other environment |
| Account records (progress record, reconciliation log, daily model, naming rules, account overview, views waiting for a dimension) | Team memory | A file, not Claude's memory: `workmagic-<tenant>-records.yaml`, in the record shapes of the mta-onboarding skill's references/trigger-and-state.md. Write it to the user's connected folder when there is one; otherwise to the session's working folder, and send it to the user at the end of each session so they can attach it next time (a sandbox file doesn't carry over to a new session). Read it first when the user attaches it or it's in their folder |
| Cards | Question card | Inline visual widget (references/cards.md, How cards work) |
| Work item rounds, statuses, held writes | Yes | No — conversation only; a write saves when the user confirms its card |
| Loading another skill | By name (`skills-read`) | By name with the Skill tool; the name may carry a prefix (e.g. `workmagic-skills:choose-model`) |
| Old reports rebuilt as | Saved view, or a Justin report for Summary / dashboards / Moby / Northbeam Overview | Saved view |

## Steps

1. *"Which 1–3 reports do you open most in <old tool>?"*
2. How to get each to you, by type: Moby report → paste the public share link (connected Triple Whale: look for the link first); everything else → screenshots of the report and its settings panel. No connector to set up.
3. Read each into a report spec; **ask for every field that couldn't be read** before going on. Nothing is built on a guess.
4. Translate (model and window from the daily model; metrics; breakdowns; filters). Say what can't be translated, and why.
5. **Card 12 · rebuild**: one line per report, "Rebuild '<name>' → <saved view / Justin report (Justin only)> · n of m columns"; one confirm.
6. Build (Northbeam Attribution view → saved view; Triple Whale Summary, custom dashboards, Moby reports and Northbeam Overview → a Justin report in Justin, a saved view in Claude), check, hand back links.

## Tools

Triple Whale connector — Justin's in Justin, Claude's in Claude (Moby share links, custom metric formulas; read-only) · web fetch (Moby share page) · `saved-view-list` / `-create` / `-update-or-delete` · `dashboard-metrics-list` · `custom-metric-create` (to confirm) · `naming-convention-list` (rules themselves: use-case-saved-view) · account records.

## Rules

- Never pick a model, window or metric to make numbers look closer to the old tool.
- Rebuild only the reports the user named; nothing is created before they confirm.
- Say what didn't carry over, with the reason. Never silently drop a column.
- Never ask for old-tool credentials; don't keep exports or share pages beyond the rebuild.

## Cards

Card numbers are shared across the onboarding skills: 3, 4a, 4b fact-reconciliation · 5 (questions 1–4), 7, 8, 9 choose-model · 5 (third-party questions), 6, 6b third-party-reconciliation · 12 (branch question) onboarding-build-routines · 11 onboarding-goal-setup · 10, 12 (use cases) use-case-saved-view · 12 (old reports) **this skill** · 1, 2, 13 mta-onboarding.
