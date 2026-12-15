# Goal setup

`goal-get` first: if the account already has goals, start from them.

Goal setting starts from the metric type, as in the product's Create goal flow. So the first question is whether they have a business-level target.

### 3.1 Ask: is there a business-level target?

Triangulation only. MTA-only clients can't set financial metric goals (they need incrementality attribution and MMM): skip this question and go to §3.3.

*"Do you have a business-level target to hit — e.g. a MER of 3, or breaking even?"* An open question: let them answer in their own words.

| Answer | Then |
|-|-|
| They name a target | §3.2 Financial metric goal |
| No / not sure | §3.3 Attribution metric goal |

### 3.2 Financial metric goal

Business-level efficiency (e.g. MER), powered by incrementality attribution and MMM.

Fill each field from the answers so far (question 4, and what they said in §3.1 — "MER of 3", "we need to break even", "4x for Q1"); ask only for what's missing, one question at a time.

1. **Metric**: from question 4. Don't ask again. If their §3.1 answer names a different one (e.g. question 4 was ROAS but they say "CAC under $60"), go with what they just said.

| Question 4 | Metric |
|-|-|
| New-customer efficiency | New customer MER |
| Total efficiency | MER |
| Customer acquisition cost | Total CAC |
| Another goal set in the account | That goal's metric |
| Other (their own words) | The metric they typed, matched to the account's metric list and confirmed |

2. **Track against**: their daily model. *(Which sources the product offers for financial metrics — to confirm.)*
3. **Duration**: ongoing by default; a fixed period only if they mention one (a quarter, a season).
4. **By platform or by tactic** — ask once: *"Break the goal down per platform, or per tactic within a platform?"* By tactic only where the platform already has tactics (onboarding doesn't create them); platforms without stay by platform, and say so.
5. **Target**: one business-level target, from their §3.1 answer. If there's no number, ask for it in the metric (e.g. *"What MER do you need to hit?"*). Never derive a target for them. If they say "breakeven" without a number, ask for their breakeven MER, or their margin — then breakeven MER = 1 ÷ margin, shown for them to confirm.

The breakdown per platform or tactic is automatic.

Card: metric · target · model · duration · one row per platform or tactic with the target it has to hit. They can adjust rows before confirming. One confirm for the card.

### 3.3 Attribution metric goal

Channel-level efficiency (e.g. ROAS), measured by their daily model.

Fill each field from the answers so far; ask only for what's missing, one question at a time.

1. **Metric**: from question 4. Don't ask again.

| Question 4 | Metric |
|-|-|
| New-customer efficiency | New customer ROAS |
| Total efficiency | ROAS |
| Customer acquisition cost | Ads attributed CAC |
| Another goal set in the account | That goal's metric |
| Other (their own words) | The metric they typed, matched to the account's metric list and confirmed |

2. **Track against**: their daily model. Don't offer another model here.
3. **Duration**: ongoing by default; a fixed period only if they mention one.
4. **By platform or by tactic** — ask once: *"Set goals per platform, or per tactic within a platform?"* By tactic only where the platform already has tactics; platforms without stay by platform, and say so. Platforms: from question 2.
5. **Targets — one number first, rows only if they differ**: ask in business terms, never "what's your target in iDDA". For triangulation, the question is the breakeven goal — the return a platform has to really bring in to be worth the spend. Breakeven usually comes from margin, so ask once for all rows:

   *"What new-customer ROAS do you need to break even? If it's the same across platforms, one number is enough."* (or the CAC they can afford, for a CAC goal)

   If they say it differs by platform, then ask row by row: *"What ROAS does Meta need to break even for you?"*

   If they don't know the number but know their margin, breakeven ROAS = 1 ÷ margin — show it for them to confirm. Never pick a target for them.

   Enter their answer in the right place; the tool computes the target in the daily model:

| Row | Method | Their breakeven goal is entered as | The tool computes |
|-|-|-|-|
| Daily model is iDDA | Fixed goal (Set from test isn't available for iDDA: it's already calibrated by lift tests) | The target in iDDA | — |
| Triangulation, daily model isn't iDDA, the platform has a lift test | Set from test | The incremental goal | The target in the daily model, from the latest test on that platform |
| Triangulation, daily model isn't iDDA, no lift test on the platform | Set from model | The target in iDDA | The target in the daily model |
| MTA only | Fixed goal | The target in the daily model | — |

   MTA only: there's no incrementality basis yet, so ask for the ROAS (or CAC) they aim for as they'd read it in their daily model. Say on the card that it isn't a breakeven on real incremental return yet, and that a first lift test is what would change that.

   If the user only knows their target in another basis — their old tool, or the platform's own number — use Set from model with that as the source, and say what it was converted from. Never compute a target yourself.

Card: metric · model · duration · one row per platform or tactic: method · what the user entered · the computed target (for Set from test, also which test it's calibrated from). One confirm for the card.

### On every goal card

- Triangulation, daily model isn't iDDA: targets are converted so hitting them still means hitting the incremental target.
- Daily model provisional ("not sure yet" in Trust): mark the goal provisional too, and confirm it again when the user settles on a model.
- Show each row's observed value over the last 30 days in the daily model (`goal-observed`), for reference — not as a suggested target.
- A platform that isn't reconciled yet (not measurement ready, or tracking tags pending): keep its row and say its numbers will read more fully once that's fixed.
- **A platform with spend but an observed value of 0 or empty** (e.g. no sales channel for the orders it drives, so the daily model has nothing to credit it): don't put it on the card. Say in one line why it would always read 0, give the platform's own number for scale, and record it as pending until its sales are connected and reconciled in Trust. Add the row only if the user asks for it after reading that line.
- An existing goal with a different metric or tracking basis is a separate goal and stays as it is: say so in one line. Archive it only if the user asks.

### Writing the goal

Tool: `goal-set` (`goal-observed` for the observed values). Run `goal-observed` before drafting the card: the observed values decide which rows go on it.

- Merge by default — only the listed platforms or tactics change.
- An existing goal tracked against something else can't be merged into a new one: show both options (keep / replace) and replace only on explicit confirmation.
- If the observed base is below 0, that row can't be converted — say which; don't substitute.
