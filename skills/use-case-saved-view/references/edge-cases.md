# Edge cases

## Views

| Case | How to handle |
|-|-|
| The chosen model isn't available on the account (iDDA not calculated yet, DDA not on the plan) | Don't build views with it — the page would silently fall back to its default. Say so, and pick again |
| A new naming dimension hasn't shown up in reports yet | The view is already built without it. Check each round; once it shows, add it to the views waiting for it and tell the user |
| User wants a breakdown no picked view uses | Offer it as a view ("By <dimension>"); the naming rule follows from that view |
| User wants a view as their default | You can't set it for them; tell them to set it from the View menu |
| The team already has an equivalent view or dashboard | Link it instead of creating a duplicate |

## Naming rules

| Case | How to handle |
|-|-|
| User wants to change or create tactics | Explain existing tactics may underpin lift tests and calibration, and onboarding uses naming rules for breakdowns; propose a naming rule instead |
| Abbreviation in names can't be resolved | Ask; never guess |
| A dimension the user wants isn't in any name | Don't build a rule. Say it isn't in the names today; suggest adding it to names of new campaigns |
| A new naming dimension hasn't shown up in reports yet | The view is already built without it. Check each round; once it shows, add it to the views waiting for it and tell the user |
| User wants a breakdown no picked view uses | Offer it as a view ("By <dimension>"); the naming rule follows from that view |

## Skipped or "No preference" answers

| Case | How to handle |
|-|-|
| The user skips a question card or answers "No preference" | Explain the options once, with a suggestion and a "keep what you have" option. Still no answer → don't decide for them and don't write anything: keep the current setting (or the default for a first setup), record it as pending, and move on. Don't ask again in the same round |
