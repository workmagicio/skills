# Edge cases

## Model

| Case | How to handle |
|-|-|
| Previous tool can't be inferred | Ask once: "Where do you look at channel performance today?" |
| They look at more than one source | The one whose numbers drive budget is primary; the rest are context |
| No old-tool data (no MCP, export or screenshot) | Third-party reconciliation Path B, on WorkMagic data alone. The "ratio stable for 3 weeks" check can't run — record that so completion doesn't wait on it |
| The number they care about is Amazon or another marketplace (third-party branch) | Old tools don't attribute marketplaces: don't compare it there. Say it's something WorkMagic adds, or compare with the ad platform's own number (e.g. Amazon Ads) |
| User asks for campaign-level comparison | Not in onboarding; do it as a follow-up |
| User asks to make WorkMagic match their old tool | Explain the difference; never change settings to force a match. Matching window and date basis for the comparison is fine |
| User wants iDDA reconciled to their old number step by step | Don't. Show parity like with like, then iDDA on its own as a different method |
| A channel drops near zero under iDDA | Don't explain why until the algorithm team confirms it |
| User picks "not sure yet" for the model | Use the closest model (or the default if there's none), marked provisional, and ask again at the next review. Mark goals provisional too |

## Client type

| Case | How to handle |
|-|-|
| MTA-only client | Default model is DDA; iDDA isn't offered and there are no calibration settings. Ad platforms branch: parity, then Stage 2 with the platform's number and DDA side by side, explained by how each gives credit (no lift test evidence yet). Third-party branch: parity only — DDA is itself rule-based. No financial metric goals; attribution metric goals are set directly in the daily model and aren't incrementality-adjusted — say so, and that a first lift test changes that |
| Plan without DDA | Default model is Last Paid Click |
| The chosen model isn't available on the account (iDDA not calculated yet, DDA not on the plan) | Don't build views with it — the page would silently fall back to its default. Say so, and pick again |

## Skipped or "No preference" answers

| Case | How to handle |
|-|-|
| The user skips a question card or answers "No preference" | Explain the options once, with a suggestion and a "keep what you have" option. Still no answer → don't decide for them and don't write anything: keep the current setting (or the default for a first setup), record it as pending, and move on. Don't ask again in the same round |
