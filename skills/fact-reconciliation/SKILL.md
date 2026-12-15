---
name: fact-reconciliation
description: "Check a client's orders, sales and spend against their own sources platform by platform, then confirm order, subscription and spend filters. Use for 'do the numbers match Shopify / Meta?'. Not for model differences (choose-model)."
category: onboarding
requires: wm-skills-read
risk: R1
version: 0.1.1
last-updated: 2026-12-04
---

# Fact reconciliation

Confirm the facts before anything model-related: orders (by payment status), sales and spend, one measurement-ready platform at a time, last 3 full months by month (the user ticks ✓ / ✗ per monthly line; the last 7 days are for reference only). Tolerance is 2% per monthly line. Once the numbers match, confirm the order filter, the subscription order definition and the spend filter.

Full method (base tables, queries, windows, diagnosis order, filters) → references/fact-reconciliation.md. Cards 3, 4a, 4b → references/cards.md. Edge cases → references/edge-cases.md.

## Two ways this runs

| | On its own | Inside onboarding |
|-|-|-|
| Started by | The user asks (see description) | The onboarding-trust skill, Trust part 1 — every ready platform, or one platform that became ready since the last round |
| Scope | The platform(s) the user asks about; offer the rest of the ready platforms after | Every measurement-ready sales and ad platform |
| Context | Read the reconciliation log and account overview in the account records; ask only what's missing | Same, plus the onboarding progress record |
| Writes | Reconciliation log per platform, valid-order definition, filters, subscription order definition → account records | The same, plus `trust.platforms`, `order_filter_confirmed`, `subscription`, `spend_filter_confirmed` in the progress record (mta-onboarding skill, references/trigger-and-state.md) |
| When done | One line per platform on where it stands; offer choose-model if they asked why numbers differ by model | Back to onboarding-trust → choose-model |

"Inside onboarding" means an onboarding skill loaded this one in this round (an MTA onboarding work item or an onboarding conversation). Otherwise it runs on its own, even in an account that's still onboarding: what it writes to the account records is picked up by the next onboarding round, so nothing is redone.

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

1. **Pull the fact numbers** for the platforms in scope (references/fact-reconciliation.md, Step 1). Run the sanity checks before showing anything.
2. **Card 3 · Check your numbers** — one platform at a time: sales platforms first, then ad platforms by spend. The user marks each monthly line; never mark one for them.
3. **Diagnose every ✗** as a number ("2.0% off"). Above 2%, check in order: TikTok orders excluded, sales definition, refund booking date. Unexplained → disputed (references/edge-cases.md). Never say "matched".
4. **Only after the numbers match: card 4a** — one per ready sales platform, Amazon and TikTok Shop included (order filter; on Shopify also the subscription order definition — Rule 1 and optional Rule 2) — **and card 4b** (spend filter). A platform whose order filter can't be saved from here still gets its card: record the choices as pending and say where to set them. Imported ad data isn't covered by the spend filter: say so.
5. Write the reconciliation log (and, inside onboarding, the progress record) after each confirmed card.

## Tools

`measurement-readiness` · `database-query-run` · `order-filter-settings-get` / `-set`, `order-filter-sources-list`, `order-filter-subscription-set` · `campaign-filter-list` / `-create-or-update` / `-delete` · `product-article-search` (product behaviour you mustn't guess) · account records.

## Rules

- **Facts before models.** Don't explain attribution model differences while a fact line is unresolved.
- **Never mark a line for the user**, never say "matched" — report the gap; 2% per monthly line.
- Every ready platform gets its own lines; a tenant total never stands in for them.
- No write without an explicit confirm; nothing preselected; a skipped card is never a yes.
- Never change settings to make WorkMagic match another tool.
- Business language in chat: no internal names, tool names or field keys.

## Cards

Card numbers are shared across the onboarding skills: 3, 4a, 4b **this skill** · 5 (questions 1–4), 7, 8, 9 choose-model · 5 (third-party questions), 6, 6b third-party-reconciliation · 12 (branch question) onboarding-build-routines · 11 onboarding-goal-setup · 10, 12 (use cases) use-case-saved-view · 12 (old reports) legacy-report-migration · 1, 2, 13 mta-onboarding.
