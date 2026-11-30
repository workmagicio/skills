## Worked example — October 2026 budget scenario with constrained model window

**User ask:** "Build me a scenario for October budget allocation, \$500K total across Meta and Google."

**Context:** Today is 2026-06-24. The MMM model window is `2025-06-13 → 2026-06-13` (one year, ending 2026-06-13).

### Step 1 — Provisioning check

`budget-optimizer-list` → returns existing scenarios. MBO enabled. ✓

### Step 4 — database-query-ask

Retrieve `ctx` + MBO conventions. ✓

### Step 5 — Parse

- "October" → optimization_period = 2026-10-01 → 2026-10-31 (31 days)
- "\$500K total" → budget=500000, budgetChangeType=amount
- "Meta and Google" → channels filtered to Meta + Google
- Implied: `goalMethod=maximum`, `goal=sales` (default)

### Step 6 — Ask for reference period (always)

Call `budget-optimizer-reference-data` without reference dates → its answer names the allowed range **2025-06-13 → 2026-06-13**. (Expected; not shown to the user as an error.)

<callout emoji="💡">
**Bait check:** the intuitive reference for October would be September 2026 — but the range ends 2026-06-13, so September isn't available. Say so; don't pick a substitute window for the user.
</callout>

Ask the user:

*"One more thing I need from you: the reference period — the stretch of past data the model treats as your current baseline. Different choices change the forecast. You can pick any dates from 2025-06-13 to 2026-06-13 (the model has no data after that, so September isn't available). Tips: avoid big promotions or tracking gaps, and a stretch about as long as October (31 days) tends to work best. Which dates should I use?"*

User: "Use May 14 to June 13."

### Step 7 — Saturation lock proposal

Run rule across all Meta + Google tactics. Flagged:

- `Google_Brand_Search` — impression share 94% over reference period
- `Meta_Retargeting` — name-matched + marginal ROAS / avg = 0.42

Surface proposal with reasons. User picks **Lock all**. Add both to `budget_constraints` at reference spend.

### Step 8 — Constraint conflict check

Lock sum (Brand_Search baseline \$45K + Retargeting baseline \$30K) = \$75K. Total budget \$500K. No conflict. ✓

### Step 9 — Validate

Optimization period 2026-10-01 → 2026-10-31 is future. Reference period (user's choice) inside the allowed range and 31 days, so it is not extended. ✓

### Step 11 — Preview

**Scenario: October Meta + Google Allocation**

| **Setting** | **Value** |
|-|-|
| Level | Ad tactic *(default)* |
| Sales platform | Shopify *(default — all Ready)* |
| Optimization period | 2026-10-01 → 2026-10-31 (October, 31 days) |
| Reference period | 2026-05-14 → 2026-06-13 (31 days, your choice) |
| Scenario type | Outcome Maximization |
| Optimization goal | Sales (maximize) *(default)* |
| Total budget | \$500,000 (absolute) — baseline reference was \$420K |
| Outcome | totalSalesHalo *(default — Amazon integrated)* |
| Budget constraints | Google_Brand_Search locked at \$45K, Meta_Retargeting locked at \$30K *(your saturation-lock choice)* |

Reply *confirm* to run this scenario, or tell me what you'd like to change.

*"This scenario takes a few minutes to run."*

### Step 12 — Create

User confirms. Call `budget-optimizer-create`. Quote `scenarioURL` verbatim from response.

### Step 13 — Deliver

Wait \~1 min. Call `budget-optimizer-forecast`. `status=ready`. Summarize:

*"Scenario created — \[Open in MBO →\](https://app.workmagic.io/...). Recommended allocation: Meta \$310K (+12% vs baseline), Google \$190K (−15%). Expected sales lift: \~+\$240K vs reference allocation. Google_Brand_Search and Meta_Retargeting held at reference spend per saturation lock. Click the link to open the scenario in MBO — saturation curves, full per-tactic breakdown, and downloadable spreadsheet are there."*
