## Reference period — the user chooses it

The reference period is the historical stretch the model uses as the user's **current baseline**
(current spend and results per channel / tactic). The forecast compares the plan against it, so
different choices change the forecast. It is independent of the optimization period. There is **no
default**, and the optimizer never picks one — neither may you.

### 1. Learn the allowed range

Call `budget-optimizer-reference-data` (same scope / outcome as the scenario) **without**
`modelReferenceStartDate` / `modelReferenceEndDate`. It answers with an error naming the allowed
range `[start, end]` — the dates the calibrated model covers. That is the expected way to learn the
range, not a failure: don't show the error to the user. (`budget-optimizer-create` without dates
answers with the same range.)

### 2. Ask the user — explain, advise, don't propose

In one message, in plain words:

- what it is: *"The reference period is the stretch of past data the model treats as your current
  baseline. Different choices change the forecast."*
- the range: *"You can pick any dates from {start} to {end}."*
- how to choose (advice, not dates):
  - avoid stretches with big promotions (BFCM, sitewide sales), outages or tracking gaps;
  - a stretch the same length as the plan period tends to work best;
  - the model has no data after {end}, so when the plan is later than that, the stretch right
    before the plan isn't available.

Then the user supplies the dates. **Never propose specific dates** ("last 30 days", "the prior
month", "May 14 → June 13") and never reuse a window from an earlier scenario without asking.

<callout emoji="💡">
**Don't take the bait — "intuitive" reference dates.** For an October plan the intuitive reference
is September, but if the range ends on 2026-06-13, September doesn't exist for the model. Say that,
show the range, and let the user pick inside it.
</callout>

### 3. Check what the user picked

- **Outside the range** → the tool rejects it; repeat the allowed range and ask for new dates. Don't
  move their dates yourself.
- **Shorter than the plan period** → on create, the optimizer extends the start back so the window is
  as long as the plan period (not earlier than {start}). Tell the user the dates that will actually
  be used before the preview.
- **Plan period longer than the whole range** → can't run; the user shortens the plan period.
- **Contains a known anomaly** (big promotion, outage, tracking gap) → say so and let the user decide
  whether to keep it or pick other dates.
