---
name: mbo-explain
description: "Internal only (WorkMagic CS / Strategy staff). Explain a saved WorkMagic MBO (Media Budget Optimizer) scenario, or compare two, for CS and Strategy review: resolve the exact saved run, pull its inputs and projections, diagnose the result, and explain the recommendation with supporting numbers (CS draft + internal diagnosis). Read-only; never creates, changes or re-runs a scenario. Use whenever someone asks to explain, justify or sanity-check a saved MBO scenario, its total result or a row move, even in the client's words: 'why is MBO cutting Pinterest?', 'why is Optimized sales lower at the same spend?', 'why does the 4x ROAS target need $40k more?', 'why is MBO's Meta ROAS different from attribution / the lift test?', 'compare these two scenarios', or a pasted scenario link. Not for building or re-running scenarios, standalone lift-test readouts, or general methodology questions (methodology-faq). A brand user asking about their own scenario goes to mbo-read-scenario."
category: mbo
requires: wm-join-as-admin
risk: R0
version: 2.0.0
last-updated: 2026-12-07

references:
  - references/data-map.md
  - references/queries.md
  - references/sop-detail.md
  - references/interpretation-playbook.md
  - references/output-templates.md
  - references/reconciliation.md
  - references/failure-modes.md
  - references/edge-cases.md

examples:
  - examples/example-fixed-budget-sales-drop.md
  - examples/example-large-gain.md
  - examples/example-orders-cost-per-order.md
---

# mbo-explain

## 1. Purpose

Given an MBO scenario ID or link, resolve the exact saved run, retrieve its inputs and projections, diagnose the result, then explain the recommendation with supporting numbers for CS and Strategy review. Every reason is backed by a figure from the scenario output; anything the data can't support is named as undiagnosed, not filled in. Read-only: the skill never creates, changes or re-runs a scenario.

## 2. When to trigger

**Trigger condition**: a request to explain, justify or sanity-check a saved MBO scenario, its total result, or one of its row moves.

**Examples that trigger this skill**:

- "Explain scenario 'Q4 max sales flat budget' for [client]"
- "Why is Optimized sales lower than Reference at the same spend?"
- "The 4x ROAS target needs $40k more than current spend — why?"
- "Why did MBO cut Meta Prospecting when its ROAS is the highest?"
- "Why is MBO's Meta ROAS different from the attribution dashboard / the lift test?"
- "This scenario changed since last month — what moved?"
- "Compare 'Q1 flat' with 'Q1 +20%'"

**Client-voice examples** (a CSM pasting the client's words, or the client asking):

- "Why is MBO cutting Pinterest?"
- "Why does MBO want to put so much more into Meta?"
- "Why is my projected sales lower than last month if I'm spending the same?"
- "Why can't I hit a 3x ROAS?"
- "The lift test said TikTok works — why is MBO giving it less?"
- "What's the difference between these two plans?"

**Do NOT trigger — route out**:

| Input pattern | Route to |
|---|---|
| Build / edit / re-run a scenario, "how much should I spend on X?" | MBO create flow (CSM runs it in product or via budget-optimizer-create) |
| Lift-test result on its own | lift-test-readout / wm-cs:2-cell-lift-deck |
| Any general measurement-methodology question not tied to a specific saved scenario: how MMM / MBO, saturation, response curves, marginal vs average ROAS, calibration, lift tests, attribution models (DDA / iDDA), incrementality, halo, new-customer, organic baseline, or metric definitions (ROAS, POAS, CAC, MER) work | methodology-faq |
| "When can we use MBO?", "how many lift tests do we need before MBO is reliable?" | methodology-faq |
| "Is the MMM model wrong?" with no specific scenario | DS |

## 3. Inputs

| Field | Required? | Notes |
|---|---|---|
| Tenant | Required | ID, or client name resolved with tenant-list |
| Scenario reference | Required | ID, link, or name. A link is matched against each scenario's url, never parsed by guesswork |
| Question focus | Has default | Default: full explanation. Or one question (a row, a number). One-question runs still do the portfolio check briefly |
| Comparison target | Optional | Another saved scenario, an attribution period, a lift test, actual results → references/reconciliation.md |

Everything else (goal, outcome, sales scope, level, dates, budget, strategy, locks, bounds) comes from the scenario itself — never asked. Field-to-tool map → references/data-map.md.

## 4. SOP

1. **Resolve the scenario.** budget-optimizer-list for the tenant to match by id, url or name; then read the scenario row from platform.ads_budget_optimizer_scenario. Goal-generated (MER) scenarios aren't in the list: find them in the table (queries.md Q1b); they have no link. Write the echo as visible text in the reply. First line: the scenario link, the url field from budget-optimizer-list quoted verbatim (every saved scenario has one; never build a link yourself). Then name, period dates, goal and target, outcome and sales scope, level, budget input in dollars, number of rows), then ask. Never send the confirmation question on its own: the CSM can't confirm what they can't see. Exception: if the request already contains the scenario link and it matches a url exactly, show the echo and go straight to Step 2 without asking. Detail → references/sop-detail.md §Step 1.
2. **Pull the forecast.** Latest row in the result table for this forecast_id (= scenario id), by update_date. Carry its id as text (19 digits; as a number it loses the last digits and later queries return nothing). Proceed only on status: success. Surface rows the optimizer didn't optimize (zero reference spend or zero response) and Insufficient-data rows (unchanged spend, Q6 label) before anything else. → references/sop-detail.md §Step 2.
2b. **Data prerequisite check.** Before reading any move, check that the run stands on the data and settings the question assumes: (P1) channel coverage — readiness today (measurement-readiness, product mmm) against the model's channel list at model_refresh_date and the scenario rows; (P2) data gaps in the reference window (data-health-check, urgent); (P3) Insufficient-data rows (Q6); (P4) model freshness — a newer model at the time of the question; (P5) the scenario matches what the client saw — quoted figure found in this run, settings match the name, copies compared with their source. Findings always go in Part A; Part B carries one only when it changes the answer to the question asked. → references/sop-detail.md §Step 2b.
3. **Pull constraints and evidence.** Row bounds from budget_detail spendBound for every strategy, presets included: it's the bound the run used. Never swap in live reference-data bounds. Curves and calibrated from the result rows; is_constraints_satisfied from the result. → references/data-map.md.
4. **Normalise.** Goal metric from goal × outcome (data-map §1a; MER §1b). Budget and bounds to dollars for the period (budget 0 = not entered, never $0; target runs take no budget); deltas from raw values; metric type (total / ratio / unit cost); same window and scope. Start the missing-field ledger. → references/data-map.md §Normalise.
5. **Sanity-check goal vs projection.** Classify Outcome Maximization or Target Achievement and test its trigger. A trigger is a prompt to check, not a finding. → references/sop-detail.md §Step 5.
6. **Diagnose in order:** paid vs organic (only paid is comparable; then what moved organic: seasonality between the two periods and promotion peaks, sop-detail §6.1) → bounds and feasibility → total spend and paid allocation. No trigger → light pass for the top moves only. → references/sop-detail.md §Step 6.
7. **Escalate or select patterns.** Equal spend + feasible Reference + Reference paid outcome still better → DS, no cause offered. Otherwise pick 2–4 patterns whose evidence was checked. → references/interpretation-playbook.md.
8. **Write the output.** Part B CS explanation first (shorter, supported facts only), then Part A diagnosis (internal), marked *Draft for CS review*. → references/output-templates.md.

### 4.5 Validation checkpoints

| After step | Pause and surface |
|---|---|
| Step 1 | Scenario scope echo. Nothing else is pulled until the CSM confirms the right scenario, unless the request carried the scenario link (exact url match): then echo and continue. |
| Step 2 | Status ≠ success → stop and report status. Rows not optimized listed before interpretation. |
| Step 2b | Prerequisite finding that changes the answer (quoted figure not in this run, a copy whose settings differ from its name, a channel missing, a data gap in the reference window) → say so before the explanation, not after it. |
| Step 4 | Environment spot-check: total Reference spend + one row's Optimized spend, confirmed against the scenario page. Unconfirmed → all figures marked unverified. |
| Step 7 | Escalation: say it plainly, attach the package, no likely cause. |
| Step 8 | Draft for CS review. Never a client-ready verdict. |

### 4.6 Input-quality routing

| User provided | Path |
|---|---|
| Scenario ID or link + tenant | Link matching a url exactly: echo, no confirmation, straight to Step 2. ID + tenant: Step 1 confirm |
| "What's my budget?", "show me my budget", "check my budget for Q3" | Ambiguous: don't pick. Ask once, 2–3 options: an existing saved scenario (continue here) · a new scenario for [period] (MBO create flow) · actual spend so far (attribution-data-query / the dashboard) |
| Two scenarios, "compare X and Y", "what changed since last month" | Steps 1–4 for both, then reconciliation §4; at most two |
| MER / goal-generated scenario | Not in budget-optimizer-list: Q1b in the scenario table; no link; always confirm |
| Scenario name only | List matches by name, each with its link (url, verbatim), period / goal / strategy and last run time; ask which. One exact match still gets the link in the Step 1 echo and a confirmation |
| Client only ("explain the MBO for Acme") | List the tenant's saved scenarios by name, each with its link (url, verbatim); ask which |
| A question with no scenario ("why does MBO hate Meta?") | General methodology (how MBO decides, why marginal return matters) → methodology-faq. If they want it explained for their client's plan, ask for the scenario; never answer a client-specific question from general MBO behaviour |
| "Orders I excluded still show up in MBO" (a data-scope question) | Show what the model's sales history holds for that period; Part B: "we're checking with our data team"; escalate to the data team. Not another skill, no guessed cause |
| Methodology question in the middle of a scenario run ("how does calibration work in general?") | Hand that question to methodology-faq and quote it at the confidence it gives; keep this skill to what the scenario's own figures show |
| Comparison question | Steps 1–4, then references/reconciliation.md |
| "Is the [month] lift test in this plan's curve?" | Steps 1–4, then reconciliation §2a (the test's calibration date vs this scenario's model_refresh_date, and the row's calibrated flag). "Which tests go into MBO in general?" → methodology-faq |
| The client quotes a figure ("+65% on Google Search") | Step 2b P5 first: find the figure in the resolved run. Not there → check copies and same-name scenarios created around the message time (Q12) before explaining anything; explain the scenario the figure actually comes from, and say which one |
| Build / what-if request | Out of scope — suggest the what-if; the CSM runs it |

## 5. Tools

| Tool | Used by | Risk | Purpose |
|---|---|---|---|
| tenant-list | Step 1 | R0 | Resolve tenant |
| budget-optimizer-list | Step 1 | R0 | Match the scenario by id, url or name; url for output. Doesn't return goal-generated (MER) scenarios |
| WorkMagic-data-query → workmagic_query | Steps 1–4 | R0 | Scenario row (platform.ads_budget_optimizer_scenario) and latest result row (result table, response_json): the same reads as optimizer_ai db/snapshot_builder.py; exact SQL in references/queries.md |
| measurement-readiness (product mmm) | Step 2b | R0 | Per-platform MBO readiness today, failed rules and their display text. Current state only: the model's channel list is the evidence for what the run used |
| data-health-check (alertLevel urgent) | Step 2b | R0 | Data gaps on sales and ads platforms that would understate the reference window |
| budget-optimizer-compare | Reconciliation | R0 | Side-by-side of 2–5 saved scenarios |
| lift-test-list, lift-test-get, lift-test-readout | Step 3, reconciliation | R0 | Calibration evidence; lift-test figures |
| database-query-run | Reconciliation | R0 | Attribution figures (attr_model_name required) |

Scenario figures come from those two tables, read and derived exactly as db/snapshot_builder.py does. Use the prod result table. Never call budget-optimizer-create or -update-or-delete.

## 6. Output rules

- Every MBO figure is a projection: "the model projects / estimates", never "will deliver" or "achieved".
- Refer to scenarios by **name**, never numeric ID. Quote url verbatim; never construct a link.
- Name the goal metric by its dropdown label from data-map §1a ("Cost per order", "New customer POAS", "CAC"), with its value read from that row's *Metric to read* field. Never the raw goal value ("roas", "sales"), never the field name, and never a generic "ROAS" / "sales" when the label says otherwise. Format follows the metric: currency for sales, profit, Cost per order and CAC; one-decimal multiple for ROAS / POAS; count for orders.
- Every move: Reference → Optimized and %, computed from raw values — "$50.0k → $80.0k (+60.0%)".
- First use of *Reference*, *marginal ROAS*, *saturation* gets a one-line gloss.
- Next steps use "Consider …" with the tradeoff; never an unconditional instruction.
- Marginal return is in the outcome's own unit (data-map §4): marginal ROAS for sales, marginal net profit per $1 for profit (break-even 0), marginal cost per order for orders (lower is better). Never call an orders row's figure a "return per dollar".
- In a sales-goal scenario, the orders, profit and CAC figures are converted from sales at fixed ratios: never present them as a second piece of evidence, and never report "sales up and CAC down" as two separate gains.
- Always end Part B with the scenario link (url verbatim from budget-optimizer-list); two links in a comparison. Part A carries none.
- Terms follow the term policy in output-templates: product-UI terms explained on first use, DS-internal terms never, and the marginal figure named by outcome (marginal ROAS for sales only).
- Never mention model confidence (the confidence labels in the result), in Part A or Part B. The only certainty signal used is whether a row is calibrated by a lift test.
- Business language only — no budget_detail, spendBound, baseline_1, response_json, table or tool names, tenant IDs.
- In Part B, name a row's limit by its setting: the Aggressive / Moderate / Conservative strategy, or the manual range the client set. Never quote a computed bound for a preset; the dollar figure shown is the recommended spend. Part A keeps the bounds.

Templates, glossary and say / don't-say → references/output-templates.md.

## 7. CRITICAL rules (top 8)

1. **Projection, not result.** An unmet Target Achievement projection is never described as met, close, or on track. State P vs T and the gap every time.
2. **Configured is not binding.** A bound or lock explains a move only if the recommended spend sits at it (within max($1, 0.5% of the bound)). Never say what a row "would have" received without its bound.
3. **No evidence, no reason.** Each reason names a marginal-return figure, saturation point, binding bound, lock, or data flag from the output. Never invent curve shape or calibration effects; no change alone doesn't prove saturation.
4. **Reference spend = baseline_1[0] per row, result_overall.spend for the portfolio.** Optimized = baseline_1r[0] / result_overall.spend_r. Never take Reference spend from any other layer.
5. **Compute from raw values, same basis.** Check currency, units, window, sales scope (Halo vs DTC) and metric type before comparing. Percentage-mode budget 100 = equal spend; budget 0 = no budget entered, never $0. The goal metric is goal + outcome, named by its dropdown label (data-map §1a): roas on orders = Cost per order / CAC, sales on profit = Profit.
6. **Only paid is comparable.** Reference and Optimized organic are computed differently (actual site-wide KPI × period factor vs a prophet-based remainder), so their difference comes from construction and from the season of each period: never a finding, never an effect of reallocation. Compare paid components; the organic gap has three sources (different windows, seasonal scaling on the Optimized side, fitted Reference paid; data-map §3), named in Part A, never read as one of them. When the plan's period is seasonally different, Part B explains the baseline with the engine's ratio against recent weeks, the events and the promotion split (G-4), never with a dollar attribution.
7. **Never interpret a non-ready forecast** (running or no result row).
8. **Escalate without a cause.** Every case in sop-detail §Step 7 goes to DS with the evidence package. Never “the model is wrong”, never a guessed cause.

Full failure-modes catalog → references/failure-modes.md.

## 8. Edge cases

See references/edge-cases.md — partial-media runs, budget below / above reference, locks covering most spend, Reference infeasible under this run's bounds, rows outside bounds in a target run, rows not optimized, non-ready forecasts, changed results between runs.

## 9. Related skills

- **Upstream — methodology-faq**: every general methodology question (MMM / MBO mechanics, saturation, calibration, lift tests, attribution models, incrementality, metric definitions), before, during or after a scenario run. This skill doesn't answer them from its own knowledge; quote methodology-faq at the confidence it gives.
- **Upstream — wm-cs:product-faq**: how an MBO setting behaves in the product (strategy presets, locks, percentage budgets).
- **Sibling — lift-test-readout**: lift-test results; MBO only uses them as calibration evidence.
- **Sibling — data-trust / wm-cs:measurement-audit**: attribution trust and discrepancies without a scenario.
- **Logging — wm-cs:skill-run-log / wm-cs:skill-feedback**: start after preflight, update at Step 1 confirm, finish at hand-over; any CSM correction → feedback. Logging never blocks the run.
- **Routes out to DS**: escalations from Step 7; non-ready forecasts that persist.
