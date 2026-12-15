---
name: onboarding-goal-setup
description: "Set a client's goals in their daily model during onboarding: financial goals (MER, NC MER, total CAC; triangulation only) or ROAS / CAC per platform, asked in business terms. A brand setting a goal on its own uses goal-setup."
category: onboarding
requires: wm-skills-read
risk: R1
version: 0.1.0
last-updated: 2026-11-25
---

# Goal setup

One goal, tracked in the client's daily model. Triangulation: first ask whether there's a business-level target → financial metric goal; otherwise (and always for MTA only) → attribution metric goal. Targets are asked in business terms; the tool computes the target in the daily model. Never pick a target for them.

Full method → references/goal-setup.md. Card 11 → references/cards.md. Edge cases → references/edge-cases.md.

## Two ways this runs

| | On its own | Inside onboarding |
|-|-|-|
| Started by | The user asks (see description) | The onboarding-build-routines skill, after its questions |
| Daily model | Account records. None recorded → infer it (calibration settings saved → iDDA; else the model on existing goals and views), mark it provisional and say so on the card | From the progress record |
| Client type | Progress record if any; else a completed lift test with iDDA → triangulation, else MTA only | From the progress record |
| What the references call "question 2" (platforms they manage) and "question 4" (outcome that matters most) | Ask them first, one per message, each with one line on why — unless the user's request already says (e.g. "a ROAS goal for Meta") | Answered in onboarding-build-routines (Questions) |
| Writes | The goal (`goal-set`) | The same, plus `build_routines.goal_set` in the progress record |
| When done | One line on the goal; offer a saved view that shows it (use-case-saved-view) | Back to onboarding-build-routines → saved views |

"Inside onboarding" means an onboarding skill loaded this one in this round.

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

1. `goal-get`: start from existing goals.
2. Triangulation only: *"Do you have a business-level target to hit — e.g. a MER of 3, or breaking even?"* → financial metric goal (§3.2) or attribution metric goal (§3.3).
3. Fill metric, model, duration from what's known; ask once per platform or per tactic (tactic only where tactics already exist).
4. Target: one number first, rows only if they differ. Breakeven without a number → their breakeven ROAS / MER, or margin (1 ÷ margin, shown to confirm).
5. `goal-observed` before drafting the card: a platform with spend but nothing credited in the daily model stays off the goal (pending — in onboarding it goes back to Trust).
6. **Card 11** with the rows and their observed values; one confirm; `goal-set`.

## Tools

`goal-get` · `goal-observed` · `goal-set` · `lift-test-list` (Set from test) · account records.

## Rules

- **Never choose a target for the user** and never compute one yourself — the tool converts.
- Set from test isn't available for iDDA. MTA only: no financial metric goals; say targets aren't incrementality-adjusted yet.
- No goal row that can only read 0.
- Never create or change tactics.
- No write without an explicit confirm; a skipped card is never a yes.

## Cards

Card numbers are shared across the onboarding skills: 3, 4a, 4b fact-reconciliation · 5 (questions 1–4), 7, 8, 9 choose-model · 5 (third-party questions), 6, 6b third-party-reconciliation · 12 (branch question) onboarding-build-routines · 11 **this skill** · 10, 12 (use cases) use-case-saved-view · 12 (old reports) legacy-report-migration · 1, 2, 13 mta-onboarding.
