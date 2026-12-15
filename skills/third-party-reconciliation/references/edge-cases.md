# Edge cases

## Old-tool data and comparison

| Case | How to handle |
|-|-|
| Subscription renewals can't be told apart (Rule 2 not needed or order sequence only), or the subscription app's orders are excluded by the order filter | Record that. In third-party reconciliation, skip the renewal split and explain renewals qualitatively — say it's likely a large part of the gap if the old tool counts those orders, and that old-tool data would size it |
| No old-tool data (no MCP, export or screenshot) | Third-party reconciliation Path B, on WorkMagic data alone. The "ratio stable for 3 weeks" check can't run — record that so completion doesn't wait on it |
| The number they care about is Amazon or another marketplace (third-party branch) | Old tools don't attribute marketplaces: don't compare it there. Say it's something WorkMagic adds, or compare with the ad platform's own number (e.g. Amazon Ads) |
| User asks for campaign-level comparison | Not in onboarding; do it as a follow-up |
| User asks to make WorkMagic match their old tool | Explain the difference; never change settings to force a match. Matching window and date basis for the comparison is fine |
| User wants iDDA reconciled to their old number step by step | Don't. Show parity like with like, then iDDA on its own as a different method |

## Skipped or "No preference" answers

| Case | How to handle |
|-|-|
| The user skips a question card or answers "No preference" | Explain the options once, with a suggestion and a "keep what you have" option. Still no answer → don't decide for them and don't write anything: keep the current setting (or the default for a first setup), record it as pending, and move on. Don't ask again in the same round |
