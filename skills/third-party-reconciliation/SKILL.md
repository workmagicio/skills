---
name: third-party-reconciliation
description: "Explain with numbers why Northbeam, Triple Whale, GA4, Amplitude or Converge differ from WorkMagic: map models, compare like for like, bridge the gap, plan fixes. Not for ad-platform numbers or fact numbers."
category: onboarding
requires: wm-skills-read
risk: R1
version: 0.1.0
last-updated: 2026-11-25
---

# Third-party reconciliation

Their tool's model vs the closest WorkMagic model — never the default model's number against the old tool's. Path A with order-level old-tool data (the Triple Whale connector or an order export), Path B with channel-level numbers or none. DTC only. Every gap explained with a number and labelled Measured / Estimated / Residual.

Full method (model mapping, Path A SQL, Path B bridge, gap diagnosis) → references/third-party-reconciliation.md. Card 5 third-party questions, cards 6 and 6b → references/cards.md. Edge cases → references/edge-cases.md.

## Two ways this runs

| | On its own | Inside choose-model |
|-|-|-|
| Started by | The user asks (see description) | choose-model Step 4, third-party branch, after it pinned the numbers and period and picked the default model |
| Before the comparison | Facts first: read the reconciliation log; the sales platform and the pinned channels must be reconciled — else offer **fact-reconciliation** first. Then ask the old tool (prefilled from account records or pixel parameters), the 1–2 numbers and the period (as in choose-model Steps 1–2, card 5 questions 1–2) | Already known |
| Context | Subscription rules and order filter from the reconciliation log in the account records | Same |
| Writes | Old-tool metric mapping and ratio baseline, how old-tool data is available, action-plan owners → account records | The same; choose-model writes `old_tool_data` to the progress record |
| When done | The comparison and action plan; offer to choose a daily model (load **choose-model**) — don't ask for the choice here | Short word on how the default model works (Stage 2), then back to choose-model Step 6 |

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

1. **Ask once for old-tool data of the same period** (card 5, third-party questions): connect Triple Whale in this environment — Justin's connector in Justin, Claude's in Claude (already connected → read from it, read-only) · an order-level export · channel-level numbers · Not now.
2. **Closest WorkMagic model** from their model, window and date basis (Model mapping).
3. **Compare**: Path A (order level) or Path B (channel level); Not now → card 6b, no bridge.
4. **Bridge and diagnose** (card 6): subscription orders, double counting, window, then Other differences with a fix and owner for what's fixable.
5. Inside choose-model: Stage 2, then hand back. On its own: end with the comparison and offer the model choice.

## Tools

Triple Whale connector — Justin's in Justin, Claude's in Claude (read-only; check before asking for data) · `database-query-run` · `attribution-model-comparison` (to confirm) · `tracking-status` · `product-article-search` · account records.

## Rules

- Compare their model with the closest WorkMagic model only; never reconcile a rule-based number to iDDA step by step.
- Same window and date basis as the old tool for the comparison; never change WorkMagic's settings to force a match.
- Old tools don't attribute marketplaces: DTC only.
- Never ask for the client's old-tool password or a seat.
- Business language; client-facing copy says "recurring subscription orders", never "renewals".

## Cards

Card numbers are shared across the onboarding skills: 3, 4a, 4b fact-reconciliation · 5 (questions 1–4), 7, 8, 9 choose-model · 5 (third-party questions), 6, 6b **this skill** · 12 (branch question) onboarding-build-routines · 11 onboarding-goal-setup · 10, 12 (use cases) use-case-saved-view · 12 (old reports) legacy-report-migration · 1, 2, 13 mta-onboarding.
