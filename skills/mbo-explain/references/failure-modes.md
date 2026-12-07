# failure-modes

Complete catalog. Top 8 are inline in SKILL.md §7 CRITICAL; the rest are here.

## On resolving the scenario

- ❌ Parsing an ID out of a link by guesswork instead of matching url.
- ❌ Pulling figures before the CSM confirms the scenario.
- ❌ Referring to the scenario by numeric ID in output.
- ❌ Constructing a scenario URL.

## On data

- ❌ Taking Reference spend from anywhere but baseline_1 / result_overall.spend.
- ❌ Reading a result row other than the latest by update_date.
- ❌ Copying displayed percentages instead of computing from raw values.
- ❌ Reading percentage-mode budget 100 as "+100%".
- ❌ Quoting budget_detail bounds as the model's feasible range.
- ❌ Replacing a row's stored spendBound with live budget-optimizer-reference-data bounds (it recomputes from today's history and flags correct rows as out of bounds).
- ❌ Reading [0, 0] on a row with no Reference spend as a lock: it's a row that wasn't optimized.
- ❌ Passing a result row id as a JSON number or a quoted string: 19 digits lose their tail and the query returns nothing.
- ❌ Normalising budget 0 to $0, or running the clamp check on it: 0 means no budget was entered.
- ❌ Explaining row moves in a multi-row Outcome Max run with budget 0: it doesn't optimize.
- ❌ Reading goal = sales on an orders or profit outcome as a sales goal, or goal = roas on an orders outcome as ROAS (it's CAC).
- ❌ Building a link for a goal-generated (MER) scenario, or reporting it as missing because budget-optimizer-list doesn't return it.
- ❌ Classifying a MER target as met / not met when its definition is unresolved, or citing is_constraints_satisfied for it.
- ❌ Comparing Halo figures with DTC figures, or different windows, side by side.
- ❌ Deriving figures differently from db/snapshot_builder.py.
- ❌ Reading percentage-mode bounds as dollars.

## On diagnosis order

- ❌ Explaining a total-sales drop by row moves before comparing paid components.
- ❌ Treating the organic difference as a finding or as an effect of reallocation.
- ❌ Explaining an organic gap between periods of different seasons without checking the baseline ratio and the events in each window (Q8, Q9).
- ❌ Using the reference window as the ratio's denominator: the engine scales against the recent window (model date − 7 days, same length as the period).
- ❌ Reading the whole organic gap as seasonality: windows and fitted Reference paid are in it too.
- ❌ Recomputing organic_r from the ratio, or saying how many dollars of the gap seasonality explains.
- ❌ Quoting a promotion share from the forecast that doesn't match result_overall.promotion_share (wrong model row), or reading the forecast by array position instead of by date.
- ❌ Saying a client has no BFCM / Prime peak because promotion is 0, without checking its tier (copy last year and fallback tiers model no peaks at all).
- ❌ Splitting promotion by event: only the total is stored.
- ❌ Mixing up the two data rules: a channel missing from the scenario is the 45-day readiness rule; a row in the scenario with its budget unchanged is the 15-day Insufficient-data rule.
- ❌ Applying the peak / tier / promotion rules to a model refreshed before 2026-11-03, or saying whether its forecast removed a one-off spike.
- ❌ Explaining why excluded orders appear in MBO's data, or routing it elsewhere: it's a data-scope check for the data team.
- ❌ Flagging lower sales as a problem when the budget is below reference.
- ❌ Explaining "Optimized worse than Reference" without testing whether Reference is feasible under this run's bounds.
- ❌ Attributing the whole outcome change to reallocation when total spend changed.

## On reasons

- ❌ Citing a configured bound the row didn't reach.
- ❌ Inferring an unconstrained amount for a bound-limited row.
- ❌ Saying "saturated" for a row that didn't move, without curve evidence.
- ❌ Comparing average ROAS with marginal ROAS as if they were the same thing.
- ❌ Calling a profit or orders scenario's marginal figure "marginal ROAS".
- ❌ Using a DS-internal term (MMM parameters, iROAS posterior, calibration weight, log-saturation, counterfactual model, lift coefficient, prophet, R²) in Part B.
- ❌ Answering "what's my budget?" without asking whether it means a saved scenario, a new one, or actual spend.
- ❌ Comparing more than two scenarios at once, listing one scenario then the other instead of side by side, or naming a winner unprompted.
- ❌ Ending Part B without the scenario link.
- ❌ Reading an orders row's marginal figure as a return per dollar: it's a marginal cost per order, lower is better; profit's is net of the dollar (break-even 0).
- ❌ Explaining a cut with R-3 before the level check: if attribution is ≥ 1.5× the model's level, the cause is the model's level, not average vs marginal.
- ❌ Presenting orders / profit / CAC in a sales-goal scenario as separate evidence.
- ❌ Treating calibrated = 1 as proof the curve matches the test.
- ❌ Saying a failed target run returns the highest-ROAS plan: it returns the best on the goal metric.
- ❌ Ignoring is_constraints_satisfied on a fixed-budget Outcome Max run.
- ❌ Falling back to an older success row when the latest run is still running.
- ❌ Explaining a row move by comparing marginal ROAS at Reference spend.
- ❌ Assigning portfolio impact to one row by subtraction.
- ❌ Calling a reduced channel ineffective, wasted or underperforming.
- ❌ Describing locks as a fault.
- ❌ Linking a curve change to a lift test without confirming the calibration was applied.
- ❌ Telling a client a test is in a scenario's curve from the general rule alone, without checking the test's calibration date against that scenario's model_refresh_date (§2a).
- ❌ Using the test end date, or the forward-calibration effective date, as the date a test entered the curves: it's the calibration date (Q7).

## On targets

- ❌ Describing a missed target as met, close or on track.
- ❌ Omitting the target gap.
- ❌ Explaining an out-of-bound row instead of escalating it as a bug.
- ❌ Explaining a gap between input budget and Optimized spend as an optimization result when the budget is outside Σ row bounds, or describing how the engine resolves it (to confirm with DS).

## On output

- ❌ CS explanation longer than the diagnosis, or containing unsupported claims.
- ❌ "Will deliver" / "achieves" for a projection.
- ❌ Unconditional instructions instead of "Consider …" with a tradeoff.
- ❌ Internal field or tool names in Part B.
- ❌ Calling the goal "ROAS" or "sales" from the raw goal value when the dropdown label is Cost per order, CAC, Profit, POAS or Orders (data-map §1a).
- ❌ Offering a likely cause for an escalated gap.
- ❌ Creating, updating or re-running a scenario to "check".
- ❌ Explaining a move the client quoted without first finding it in the run (Step 2b P5). The client may be looking at a copy with different settings.
- ❌ Reading the goal from the scenario name ("CAC_Optimized") instead of goal + outcome.
- ❌ Treating today's readiness or data-health state as the state at run time.
- ❌ Putting a clean prerequisite check in Part B ("all channels are ready…"): Part B mentions a prerequisite only when it changes the answer.

