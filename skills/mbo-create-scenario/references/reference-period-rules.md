## Reference period — default, and how to change it

The reference period is the historical stretch the model uses as the user's **current baseline**
(current spend and results per channel / tactic). The forecast compares the plan against it, so
different choices change the forecast. It is independent of the optimization period.

### 1. The default

Unless the user gives dates, omit `modelReferenceStartDate` / `modelReferenceEndDate`. The tools then
use the same default as the UI: the **last 7 available days** of model data (ending at the latest date
the model's data supports), extended back so the window is as long as the plan period. The dates used
come back in `resolvedInputs` (`budget-optimizer-reference-data`) and `derived`
(`budget-optimizer-create`). Show them in the preview, marked *(default)*. Don't ask the user for a
reference period they didn't mention.

### 2. When the user wants other dates

Use the user's dates. Pass both start and end; the tools reject one without the other. If they ask
how to choose, advise (advice, not dates):

- avoid stretches with big promotions (BFCM, sitewide sales), outages or tracking gaps;
- a stretch the same length as the plan period tends to work best;
- the model has no data after the end of its window, so when the plan is later than that, the
  stretch right before the plan isn't available.

<callout emoji="💡">
**"Intuitive" reference dates may not exist.** For an October plan the intuitive reference is
September, but if the model's data ends on 2026-06-13, September doesn't exist for the model. Say
that, and use dates inside the model window.
</callout>

### 3. Check the window

- **Outside the model window** → the tool rejects it and names the window; tell the user and ask for
  new dates. Don't move their dates yourself.
- **Shorter than the plan period** → on create, the optimizer extends the start back so the window is
  as long as the plan period (not earlier than the window start). Show the dates that will actually be
  used in the preview.
- **Plan period longer than the whole model window** → can't run; the user shortens the plan period.
- **Contains a known anomaly** (big promotion, outage, tracking gap) → say so and let the user decide
  whether to keep it or pick other dates.
