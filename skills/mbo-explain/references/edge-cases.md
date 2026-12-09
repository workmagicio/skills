# edge-cases

| Edge case | Handle |
|---|---|
| Only some channels in the scenario (partial-media run) | Full baseline may not exist; outputs don't describe the full portfolio (G-3) |
| Fixed budget differs from reference spend, sales lower | Trigger → OM-2. Budget below reference spend: split that budget effect out first (sop-detail §6.3). Budget above: paid shouldn't fall, so check paid, then bounds; paid lower with no verified cause → escalate |
| Locks / noChange cover most of the spend | Quantify movable spend first (G-1); then explain remaining moves |
| Reference violates this run's bounds | Reference isn't an available plan here; name the rows; not a model fault |
| Any row outside its bound | Bounds are never relaxed: a bug, escalate |
| Target already met at Reference, plan asks for more budget | No trigger; explain with TA-1 |
| Rows not optimized (zero response) | Held at reference spend, projected outcome 0; say so (R-5). |
| Insufficient data (Q6 label −1) | No budget change and no saturation curve; nothing in the result marks it, so check Q6 before reading it as an unconstrained no-change. Skip Q5; say so (R-5) |
| Rows not optimized (zero Reference spend) | Not part of the plan; say so before interpreting the rest |
| Maximum run with budget 0 | No budget entered, not $0; skip the clamp check. Several rows: no optimization, say so (B ≠ S → DS). One row: highest-ROAS spend (goal roas) or upper bound (other goals). data-map §Normalise |
| MER scenario (Goal Setting) | Not in budget-optimizer-list, no link (Q1b). Goal metric on blended totals; sales-outcome targets ≥ 1 have no confirmed definition: show both ratios, ledger, DS (data-map §1b) |
| goal = roas on an orders / profit outcome | Goal metric is CAC / POAS, not ROAS (data-map §1a) |
| Preset row with [0, 0] and Reference spend > 0 | Not seen since May: anomaly, ledger + DS; don't read it as a lock |
| Q3 returns no row after a success status | The row id lost digits: re-run Q2 and copy row_id as text |
| Forecast running or no result row | Status gate — sop-detail §Step 2 |
| Organic differs between Reference and Optimized | Expected by construction; label it, compare paid only (G-2). Periods differ in season → organic steps in sop-detail §6.1, G-4 |
| Optimization period covers BFCM / Prime / Christmas, reference period doesn't (or the reverse) | Q8 baseline ratio (vs recent window) + Q9 events; G-4 with the events by name and the promotion share; Part A names the three gap sources |
| Reference window far from the model date (e.g. Sep reference, Jan plan) | The window difference is a large part of the organic gap: say so in Part A; Part B keeps the qa_09 wording |
| Promotion 0 in a period with a retail event | Client never peaked on it, or a tier without peaks (copy last year, fallback): check the tier signs before saying which (data-map §3a) |
| A channel the client expects isn't in the scenario | 45-day readiness rule (data-map §4b): check the model's channel list at model_refresh_date and in later models; present → re-run on the latest model; never present → CS confirms readiness. Not the 15-day Insufficient-data rule |
| Scenario on a model refreshed before 2026-11-03 | Old baseline forecast, no documented rules: report the baseline ratio (and last year's same-period actuals if asked), no peak / tier / promotion explanation; how it treated a past spike → DS |
| Client says orders excluded in their settings still show up in MBO (e.g. Kickstarter, wholesale) | A data-scope question, not a scenario finding: show what the model's sales history contains for that period, say the data team is checking, and put it in the escalation package for the data team. Don't route it to another skill and don't guess the cause |
| A promotion the client runs for the first time | Not in the forecast (only recurring peaks are projected): say so; consider noting it as upside the plan doesn't include |
| Run before 2026-11-18, or no promotion fields | No promotion split: explain organic with the baseline ratio only |
| Scenario changed since last time | reconciliation §3; name confirmed changes only |
| CSM asks about one row only | Brief portfolio check first, then the row |
| "I thought the [month] lift test was in the curve" | reconciliation §2a: the test's calibration date (Q7) vs model_refresh_date, then the row's calibrated flag. General rule → methodology-faq |
| Client compares MBO ROAS to attribution or a lift test | reconciliation §1 / §2: not comparable; explain what each figure rests on, no gap |
| Orders outcome (Orders, Cost per order, New customer orders, CAC) | Marginal figures are costs per order: reverse every direction in the checks and patterns |
| Cut row the client sees as its best channel | Level check first (Q10); iDDA ≥ 1.5× MBO → R-6, not R-3; ≥ 2× → escalate |
| Most of the gain on uncalibrated rows | G-5; next step a lift test on the main row |
| Latest run still running, an earlier one succeeded | Stop; say an earlier run finished on [date]; don't use it |
| CSM asks to "fix" the scenario | Out of scope; suggest the what-if with its tradeoff; CSM runs it |
| The client's quoted figure isn't in the resolved scenario | Step 2b P5: look for copies and same-name scenarios around the message time (Q12); explain the one that holds the figure and name it. Found nowhere → say so and ask the CSM for a screenshot or link; never explain a figure that isn't in any run |
| A copied scenario whose name no longer matches its settings (e.g. "copy_…CAC…" set to a Sales target, locks reset to Moderate) | Lead Part B with what it's actually set to and what changed from the source; that change is often the answer (a row held at current spend in the source moves freely in the copy) |
| A channel is ready today but not in the run | Step 2b P1: the 45-day rule at model_refresh_date; re-run on the latest model. Readiness today doesn't prove readiness at run time |
| Data gap in the reference window | Step 2b P2: Reference for that platform is understated; data team, not DS; "as of today" wording |

