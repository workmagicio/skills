---
name: use-case-saved-view
description: "Recommend and build 4-6 use-case saved views on the Ads Channel page in the client's daily model, hand back links, and set naming rules for name-based breakdowns. Never changes tactics. Not for rebuilding old-tool reports."
category: onboarding
requires: wm-skills-read
risk: R1
version: 0.2.0
last-updated: 2026-11-25
---

# Saved views from use cases, and the naming rules they need

The user picks from 4–6 recommended use cases; you build each picked view in their daily model and hand back one full link per view. Custom dimensions (naming rules) are layers inside the views, not views of their own. When the user wants something added to a view they already use, change that view instead.

- Views (use cases, defaults per element, templates, dimension slots, view fields, link format) → references/use-case-saved-view.md
- Naming rules (the breakdown question, reading names, proposing, simulating, writing) → references/naming-rules.md. The legacy-report-migration skill loads this file too, for groupings an old report uses.
- Cards 10 and 12 (use cases) → references/cards.md. Edge cases → references/edge-cases.md.

## Ways this runs

| | Views, on its own | Naming rules only, on its own | Inside onboarding |
|-|-|-|-|
| Started by | The user asks for a view, or to add something to one | The user asks to break data down by a dimension, or to set up naming rules | The onboarding-build-routines skill (Saved views), after the goal |
| Runs | Steps below | references/naming-rules.md: light scan, the breakdown question, then the rules; then offer a view by that dimension | Steps below |
| Daily model | Account records. None → infer it (calibration saved → iDDA; else the model on existing goals and views), provisional, and say so next to the links. Check it's available on the account first | Not needed | From the progress record |
| Answers the use cases are ranked by (role, platforms, outcome, how often they check — onboarding-build-routines §1) | Ask only what the request doesn't already say, one per message, each with one line on why; skip all of them when the user named the view they want | Platforms they manage only | Already answered |
| Goal | `goal-get`: with a goal, its metric, attribution setting and level go in the views (Defaults per element) | — | Set just before, in onboarding-goal-setup |
| Writes | Views; naming rules → account records; views waiting for a dimension → account records | Naming rules → account records | The same, plus `build_routines.dimensions`, `views`, `naming_rules` in the progress record |
| Views waiting for a dimension | Tell the user it'll be added once it shows in reports, and add it the next time this skill or onboarding runs | — | `build_routines.views[].waiting_for`; checked every round |
| When done | One line per view with its link | One line per rule; offer a view by that dimension | Back to onboarding-build-routines |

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

1. Light scan of names, then the breakdown question (references/naming-rules.md).
2. **Card 10 · naming rules**, right after the breakdown question, for each picked dimension without a live rule (references/naming-rules.md): read real names, propose, simulate, one confirm per dimension, `naming-convention-create`. Done first so the rule is already processing while the views are picked and built.
3. **Card 12 · use cases**: 4–6, each with its view name, why it's recommended and its breakdown path. A use case the team already has a view for stays on the card, marked. The user picks.
4. `saved-view-list`: link an equivalent view instead of duplicating it.
5. Build each picked view (`saved-view-create`, shared), check it with `saved-view-list`, and hand back `https://platform.workmagic.io/accounts/{tenantId}/analytics/channel/ads?viewId={id}&dateRange={preset}` — never a bare path.
6. A view needing a dimension whose rule doesn't show in reports yet is built without it and recorded as waiting. Once the dimension shows, insert it into every view waiting for it and tell the user.

**Adding something to a view they already use** ("I want to include X in my dashboard"):

1. `saved-view-list`: which view? One likely match → confirm it in one line; several → ask, one question card; none → offer a new view from the use cases above.
2. Map X to what it is: a metric (`dashboard-metrics-list`, `custom-metric-list`), a breakdown level (a platform level, or a naming dimension — no live rule → card 10 first), a filter, or the comparison. Not available → say so; don't substitute something close without asking.
3. One card with the change (before → after) and one confirm; then `saved-view-update-or-delete` on the same view — never a new one. Passing any filter replaces all filters: read the view's full config first and send them all back.
4. Hand back the same view's link.

## Tools

`saved-view-list` / `-create` / `-update-or-delete` · `dashboard-metrics-list`, `custom-metric-list` · `goal-get` · `database-query-run` (names) · `naming-convention-list`, `naming-convention-create`, `naming-convention-separators-get` / `-set` · account records.

## Rules

- Every view uses the daily model. Never build in another model to look closer to the old tool.
- The user picks; nothing is created before. Don't drop an option because something similar exists — show it and say what exists.
- Time range goes in the link, not the view. Never set the customer's default view.
- **Never change, rename or delete an existing tactic; don't create tactics** — they may underpin lift tests and calibration. Breakdowns use naming rules.
- Simulate rules on real names before showing a match rate. Ask about abbreviations; never guess. One confirm per naming rule.
- Business language: metric and dimension names as in the dashboard; "campaign name", "ad name" — no field names or rule syntax.

## Cards

Card numbers are shared across the onboarding skills: 3, 4a, 4b fact-reconciliation · 5 (questions 1–4), 7, 8, 9 choose-model · 5 (third-party questions), 6, 6b third-party-reconciliation · 12 (branch question) onboarding-build-routines · 11 onboarding-goal-setup · 10, 12 (use cases) **this skill** · 12 (old reports) legacy-report-migration · 1, 2, 13 mta-onboarding.
