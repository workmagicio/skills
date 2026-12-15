# Edge cases

## Facts and filters

| Case | How to handle |
|-|-|
| User reports a different number (✗) | Report the gap as a number. Within 2%: within tolerance. Above 2%: check TikTok orders excluded, sales definition, refund booking date — in that order. Don't move to model explanation for that platform until it's resolved |
| Gap still unexplained after the three checks | Log it as disputed with period, figures and what was ruled out; tell the user it's being looked into; reconcile the other platforms meanwhile |
| The client counts only some order statuses as valid | Compare against the payment statuses they count (the orders line is broken down by payment status); record their definition. If they exclude cancelled or test orders, say these can't be split out today and are in WorkMagic's total |
| Subscription renewals can't be told apart (Rule 2 not needed or order sequence only), or the subscription app's orders are excluded by the order filter | Record that. In third-party reconciliation, skip the renewal split and explain renewals qualitatively — say it's likely a large part of the gap if the old tool counts those orders, and that old-tool data would size it |
| Client has imported ad data | Say the spend filter doesn't cover it; anything to exclude there has to be removed from the import itself |
| User changes the spend filter | Spend updates for the full history in about an hour, but attributed orders only for the last 30 days — warn before comparing older periods |
| Ad account currency differs from the store currency | Compare spend in the account's currency (original-currency spend); no FX gap |

## Skipped or "No preference" answers

| Case | How to handle |
|-|-|
| The user skips a question card or answers "No preference" | Explain the options once, with a suggestion and a "keep what you have" option. Still no answer → don't decide for them and don't write anything: keep the current setting (or the default for a first setup), record it as pending, and move on. Don't ask again in the same round |
