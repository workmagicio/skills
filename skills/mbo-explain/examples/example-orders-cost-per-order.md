# Example — orders outcome, marginal cost per order

**Scenario**: CSM asks why MBO cut Snapchat in "Q1 NC orders max" when Snapchat has the lowest CAC on the dashboard. Figures below are illustrative; the unit behaviour is from a real orders run (a row's marginal figure rose from $151 to $288 as its spend went up, against an average cost per order of $65).

**Step 1 — Resolve**

Echo: Outcome Maximization, Jan 1–31, goal **New customer orders** (goal sales + newCustomerOrdersHalo), all sales platforms, tactic level, budget 100% of reference ($600.0k). CSM confirms.

**Steps 2–4 — Pull and normalise**

Status success; constraints satisfied. The marginal figure on every row is a **marginal cost per new-customer order** (lower is better), not a return per dollar.

**Step 6 — Diagnose**

Direction check (reversed for orders): unconstrained rows sit at about $95 per extra order; Meta Retention is at its lower bound at $140 (higher cost, as expected for a lower bound); Google Search Branded at its upper bound at $60 (lower cost). Pass.

Level check (Q10), Snapchat Prospecting: MBO Reference $50.0k / 610 orders = $82 per order; iDDA $50.0k / 1,250 orders = $40. Attribution shows about 2.0× the orders the model fits at the same spend → R-6, not R-3, and the gap is 2× → escalate with the package. Snapchat is calibrated = 0.

Moves: Snapchat Prospecting $50.0k → $32.0k (−36.0%), next order at $95 on the curve; Meta Prospecting $210.0k → $228.0k (+8.6%), next order about $95.

**Part B (excerpt)**

At the same $600.0k, the model projects 6,420 new customer orders for January, versus 6,180 at reference spend. $18.0k moves from Snapchat Prospecting to Meta Prospecting, where the next order is projected to cost about $95, the same as on every other tactic not held by a setting, so moving more wouldn't lower the cost per order. The model projects fewer orders from Snapchat Prospecting than its recent attributed results show, so the plan moves budget away from it. We're checking that with our data team; consider a lift test on Snapchat Prospecting, which hasn't been tested yet, before acting on this part.

**What this example demonstrates**

- **Orders unit**: marginal figures are costs per order; every comparison reverses.
- **Level check before R-3**: the dashboard-vs-model gap, not average vs marginal, explains the cut.
- **2× gap escalates**, and Part B never shows the two numbers side by side.
- **Uncalibrated row**: the next step is a lift test.
