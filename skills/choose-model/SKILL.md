---
name: choose-model
description: "Help a client pick one daily attribution model: start from their source of truth, compare like for like, let them choose, set iDDA calibration. Use for 'which model should we use?'. Not for methodology Q&A or fact numbers."
category: onboarding
requires: wm-skills-read
risk: R1
version: 0.1.0
last-updated: 2026-11-25
---

# Choose model

Ask what they treat as the source of truth when they optimize ads, branch on it, compare WorkMagic with it like for like, then the client chooses one daily model. **Parity before iDDA**: never reconcile a rule-based number to iDDA step by step.

Full method → references/choose-model.md. Cards 5 (questions 1–4), 7, 8, 9 → references/cards.md. Edge cases → references/edge-cases.md. Third-party branch → load the **third-party-reconciliation** skill.

## Two ways this runs

| | On its own | Inside onboarding |
|-|-|-|
| Started by | The user asks (see description) | The onboarding-trust skill, after fact reconciliation |
| Facts first | Read the reconciliation log in the account records. A platform in the comparison not reconciled (or disputed) → say so and offer to load **fact-reconciliation** for it first; don't explain model differences on unconfirmed facts | Already done in Trust part 1 |
| Client type | From the onboarding progress record if there is one; otherwise from the account: a completed lift test with iDDA available → triangulation, else MTA only (default DDA, or Last Paid Click without DDA). Say which you took | From the progress record |
| Previous tool | Account overview in the account records, or pixel landing-page parameters; confirm once, prefilled | Same (inferred in Setup) |
| Writes | Branch, daily model (or provisional), who chose it, old-tool metric mapping and ratio baseline, calibration settings → account records | The same, plus `trust.branch`, `old_tool_data`, `daily_model`, `calibration` in the progress record |
| When done | One line on the chosen model and what follows it (views, goals); offer onboarding-goal-setup or use-case-saved-view | Back to onboarding-trust → Trust complete check → Build routines |

"Inside onboarding" means an onboarding skill loaded this one in this round. Otherwise it runs on its own; what it writes to the account records is picked up by the next onboarding round.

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

Open with how this goes in three steps (understand their source of truth · compare WorkMagic with it · they choose), then one question per message, each with a line on why it's asked (card 5).

1. **Source of truth → branch**: no model / "go with WorkMagic's recommendation" · third-party MTA or GA · platform-reported.
2. **Pin 1–2 numbers** they check most, and the period.
3. **Pick the models**: the default (iDDA triangulation · DDA MTA only · Last Paid Click without DDA) and the closest WorkMagic model to how they work today. Check the closest model has data and is in both the dashboard and goal model lists.
4. **Compare**:
   - Platform-reported: parity (WorkMagic's synced platform number, confirmed by the user — never ask them to look it up), then the default model side by side, explained by how each gives credit, with their own latest lift test on that channel as evidence (card 7).
   - Third-party: load **third-party-reconciliation** (their model vs the closest WorkMagic model, same window and date basis; DTC only). It returns here for Step 6.
   - No model: no comparison; explain how the default works.
5. **Card 8 · they choose**: default (Recommended) / closest model / not sure yet — plus the attribution window (30 days recommended) and the date type (order date recommended) in the same card. Never choose for them.
6. **Act on it**: iDDA → card 9, calibration: ask how they report and how often they test, then recommend a combination with its business implication (defaults Automatic + Historical; both settings can be changed later). Another model → record it. Not sure yet → the closest model (or default), provisional; ask again at the next review.

## Tools

`attribution-model-comparison` (to confirm; else `database-query-run`) · `lift-test-list` · `lift-test-readout` (card 7 evidence) · `idda-calibration-settings-get` / `-set` · `measurement-readiness` · `product-article-search` · account records.

## Rules

- **One model, chosen by the client.** Recommend; never choose, and never tune a model, window or scope to match another tool.
- **Compare by path, never bridge to iDDA.** Ad platforms: the default model vs the platform's number, by mechanism. Third-party: their model vs the closest WorkMagic model.
- Calibration settings need an explicit confirm, after the card has said what the combination means for their reporting.
- No write without an explicit confirm; nothing preselected; a skipped card is never a yes.
- Business language in chat.

## Cards

Card numbers are shared across the onboarding skills: 3, 4a, 4b fact-reconciliation · 5 (questions 1–4), 7, 8, 9 **this skill** · 5 (third-party questions), 6, 6b third-party-reconciliation · 12 (branch question) onboarding-build-routines · 11 onboarding-goal-setup · 10, 12 (use cases) use-case-saved-view · 12 (old reports) legacy-report-migration · 1, 2, 13 mta-onboarding.
