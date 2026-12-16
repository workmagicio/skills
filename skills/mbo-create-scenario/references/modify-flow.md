## § 4.7 — Modify existing scenario

If user wants to change an existing scenario instead of creating new:

1. **Locate the scenario** via `budget-optimizer-list`. Use scenario name in conversation, never scenario_id.
2. **Identify what field changes**: rename / budget / channels / strategy / outcome / level / period / goal / constraints / etc.
3. **Rename only** → do **not** trigger forecast re-run. Just update the name.
4. **Any other field change** → triggers re-run. Tell user: "This change will recompute the recommendations, takes a few minutes."
5. **If reference period or optimization period changes**, re-check that the reference period is inside the model window and point out if it is now shorter than the plan (on update the optimizer does not extend it for you). **If the outcome changes** and the user gives no reference dates, the old window is kept when it still fits the new model, otherwise it resets to the default — the update response says so; show the dates used. See references/reference-period-rules.md.
6. **Show preview + confirm** (same diff-card pattern as create).
7. **Apply via `budget-optimizer-update-or-delete`**.
8. **For delete** → require **explicit second confirmation** with consequences ("this will delete the scenario and its history; cannot be undone").
