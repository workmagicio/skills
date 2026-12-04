# reconciliation

§1 and §2: MBO isn't comparable with the attribution dashboard or with lift tests. Explain what each figure rests on; don't reconcile the numbers or show a gap.

§3: align → explain the methodological difference → show the gap. Neither figure is universally "right".

## §1 MBO vs Attribution Dashboard

MBO and the dashboard share a source: MBO's media curves are fitted to each tactic's iDDA-attributed sales (data-map §4a). The difference is what each shows: MBO is the fitted curve projected to a planned spend level and period; the dashboard is attributed history for a window.

|  | MBO | Attribution |
|---|---|---|
| Answers | Where the next dollar goes best, for a planned spend level and window | Who got credit for past sales |
| Built from | Curves fitted to iDDA-attributed sales, projected forward | iDDA (or the chosen model) applied to past orders |
| Typical figure | Projected sales, average ROAS at scenario spend, marginal return | Attributed sales and ROAS |

**What should match**: Reference spend, per row and in total, matches actual spend in the reference window; the Reference total (the scenario's Reference sales, profit or orders for the portfolio) matches the dashboard's store-wide actual for the same window and sales scope, scaled to the period length (data-map §3). **What needn't match**: a row's Reference sales or ROAS. It's the curve's value at reference spend, not the observed figure (methodology-faq calls the difference the row's in-sample level gap). Don't reconcile row figures with the client and don't show them a gap; if they quote a dashboard figure, say which sales scope and window it covers. Internally, the gap is a measure of fit: Part A shows it for material rows (Q10), and it changes the explanation of a cut row (R-6). Attribution figures come from database-query-run on the production platform MCP with attr_model_name set, never computed.

## §2 MBO vs lift tests

MBO and lift-test figures aren't comparable. Treat this like §1: explain what each figure rests on, without reconciling numbers or showing a gap. Keep three numbers separate: **lift-test incremental ROAS** over the tested spend band and window (from lift-test-readout, always with confidence score and significance); **MBO channel average ROAS** at the scenario spend level; **MBO marginal ROAS** at a point on the curve. They differ because spend bands, levels and windows differ. Confirm the calibration was applied to this model (§2a) before attributing a curve change to a test.

Part B: use methodology-faq's approved answer on which figure better represents the future, quoted at its confidence; don't restate it. Part A: compare MBO's channel ROAS with the lift test's iROAS over the **test's own spend band** (read the curve at those spend levels, Q5): that's what calibration should have achieved. A large difference there goes in the escalation package; it isn't shown to the client.

### §2a Which lift tests are in this scenario's curves

For "I thought the June test was reflected in the curve", "which tests are in this MBO?". The general rule (concluded tests are included in the curves; how calibration works) belongs to methodology-faq: quote it from there, don't restate it here. This section only checks the scenario in hand.

A scenario is fixed to the model it was saved with (model_refresh_date). The model records whether each row is calibrated, not which tests calibrated it, so the answer comes from each test's **calibration date** (queries.md Q7): the time the calibration workflow ran, which the lift-test detail page shows as "Calibrated [date]". Not the test end date (calibration follows it by days to weeks: one test ended Nov 4 and was calibrated Nov 13), and not the forward-calibration effective date.

1. **Calibration date** vs the scenario's model_refresh_date, per test (Q7).
2. **Row flag**: that test's platform / tactic row in this scenario, calibrated in the result row (Q4) and the Q6 label.

| Calibration date | Row flag | Say |
|---|---|---|
| Before model_refresh_date | calibrated | "This plan uses the model from [model_refresh_date]; [test] was calibrated into the model on [date], so its result is reflected for [row]." |
| After model_refresh_date | any | "This plan was built on the model from [model_refresh_date]; [test] was calibrated on [date], after that, so it isn't reflected here. Consider re-running the scenario on the latest model." Not a fault. |
| None (no calibration record) | any | "[test] hasn't been calibrated into the model yet, so no plan reflects it so far." Ended tests waiting for calibration are normal. |
| Same day as model_refresh_date | any | Dates can't settle it: ledger, ask DS |
| Before model_refresh_date | not calibrated (0) | Don't explain: escalate to DS with the test, the row, both dates and the flag |
| No calibrated test for that row | not calibrated | "No lift test has calibrated [row] yet; its curve rests on the model alone." |

Rows with Insufficient data (Q6 −1) have no curve to calibrate: say so, not "not calibrated". Name tests by name with their calibration date, never by id.

## §3 MBO vs actual results or earlier runs

Compare in order: scope, dates, actual vs planned spend, constraints, data freshness, model version (modelRefreshDate), calibration changes.

**Earlier run, or another saved scenario** → §4.

**Actual results** → the forecast was conditional on its inputs. If actual spend differed from plan, say so before comparing outcomes.

Don't assign the difference to one cause without checking it; nothing confirmed → escalate.


## §4 Comparing two scenarios

For "compare X and Y", "why does this scenario differ from last month's", "which plan should we use". At most two per comparison; asked for more → offer them pairwise. Scenarios are named, never numbered.

**Pull**: Steps 1–4 for each (status gate on both), plus budget-optimizer-compare for the row diff.

**1. Inputs first** (table): optimization period, goal (dropdown label, data-map §1a), method, budget input or target, sales scope, level, strategies / locks that differ, model date (model_refresh_date), reference window.

**2. Outputs side by side** (one table, not A then B): total spend, total of the goal's outcome, paid media, baseline sales, the goal metric, then the rows that differ most ("Meta: $50.0k → $80.0k (+60.0%)"). Highlight what differs; one line for what's the same. If the periods differ, mark baseline sales as not comparable across the two (each is built for its own period, data-map §3).

**3. Why they differ**:
- **Inputs differ** → explain how that input carries through (e.g. Target Achievement reframes the question; a wider strategy lets rows move further).
- **Inputs the same, outputs differ** → expected drift: the model refreshes daily, a new lift test calibrated a row (check its calibration date against both model dates, §2a), or the reference window moved. Name the one the data shows.
- **Same inputs and a row moves more than 30%** with no model or calibration change → escalate to DS (possible data issue); still write the rest.

**4. What each suits** — one line per scenario, in business terms ("more concentrated on Meta", "holds current spend on retention"). Never pick a winner unless the CSM asks which is better, and even then state the tradeoff, not a verdict.

Part B: inputs table, outputs table, the drift or input explanation, what each suits, both links (last line). Part A: both scenarios' diagnoses in short (Part A of each, findings 0–3), plus the drift checks.
