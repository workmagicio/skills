# Cards

Card numbers are shared across the onboarding skills (index in SKILL.md, Cards).

## How cards work

**Rendering by surface** (every checkpoint is a card, rendered, not described):

| Surface | Interactive element | How a card renders |
|-|-|-|
| Justin conversation | Question card (bt-question-ask) | Message above with the card's tables and data lines; then one question card with the card's decisions |
| Claude | An inline visual widget | The whole card drawn as the card itself: header, status pill, subline, opener, sections, per-line ✓ / ✗ with the edit field that opens on ✗, action buttons and footer. Buttons that move the flow on send the choice back into the chat. Don't split it into a summary plus tappable options. Use Claude's own connectors and memory (SKILL.md, Where this runs) |
| Justin work item round | Accept / Request changes on the work item | The card's content as the round output, decisions as Accept / Request changes (`in_review`) or a question (`needs_input`) |
| No interactive element (scheduled run, MCP client, card fails) | — | Markdown tables + numbered replies |

A card's decisions never appear as prose questions when the surface has an interactive element.

### Question cards today

Content (this file) is what a card says; interaction is how the user answers. Today the only interactive element is the question card (bt-question-ask): 1–10 questions, 2–4 options each, single or multi-select, free-text Other, Skip. Limits: question ≤ 500 characters, option description ≤ 200. No tables, ticks over a list, amounts or edit fields inside it — tables go in the message above.

**Text before a question card may not be shown** (Claude; check per surface). So: the opener, purpose line and any data lines the user must react to go **in the question text** (as plain lines, within 500 characters). Information that's too long for that — a comparison (card 6 / 7), a table — is sent as its own message, and the question card follows in the next message.

**Fallback** (scheduled runs, MCP clients, or a card can't render): numbered options ("Reply 1 / 2 / 3") and a markdown table.

**Work item round:** no question card. A decision is a draft to Accept / Request changes (`in_review`) or a question in the fallback format (`needs_input`).

**Held writes:** in a Justin conversation, "You'll see one more confirmation from WorkMagic — that's the actual save." In a work item, "Approve it on the work item to save it." In Claude the platform tools save straight away: the card's confirm button is the save, so say "Set it saves it to the account" and don't promise another confirmation.

**No preselected writes.** No write option on a card is preselected. A skipped card ("proceed with defaults") is not a confirmation: re-ask once in one line; still no answer → record the item as pending and move on.

One card per decision. Each card names its **Interaction**: Question card (works today), Information (no card), or New card type needed (Justin), with the workaround until it exists.

### Shared parts

- Inferred lines are tagged Inferred / Please confirm; facts read from data have no tag.
- Every proposal shows its impact: orders, spend or ad sets touched, with the period.
- Gaps as numbers: "2.0% off (WorkMagic 4,812 vs Shopify 4,910)".
- Business language only: no internal names, tool names, field keys or raw IDs.
- Run on its own (not inside onboarding): leave the "Step N of 3" part out of the header subline, and the work item statuses don't apply.

## 5. Choosing your daily model: the questions (Trust, part 2)

Not a card. A short conversation: **one question per message**, each opened with one or two plain sentences on why it's asked. Never list the questions together.

**Interaction:** a question with fixed options → a question card holding that one question; a question whose answer is a number or free text → asked in chat. Several settings of one tool may share one question card (up to three questions), as they're one topic.

**Opener — once, before question 1.** What this is for and how it goes, as three numbered steps, then question 1 in the same message. Inside onboarding, use the Part 2 opener in the onboarding-trust skill (references/cards.md) instead. On its own:

> "Let's choose the attribution model you'll use day to day. Here's how we'll get there:
> 1. Understand your current source of truth
> 2. Compare WorkMagic with what you use today
> 3. You choose the model"

Use this wording as is, every time. Don't expand the steps; what step 2 means on their path is said after question 1.

**After question 1**, one or two sentences on what step 2 means on their path, then the next question:

- Ad platforms: "Got it. I'll put the ad platform's own number next to our recommended model, <default model>, and explain why they differ." Nothing more here — how the model works is explained with the comparison (card 7).
- Third-party: "I'll put your <tool> number next to the closest WorkMagic model, using the same rules, and explain any gap. Before you choose, I'll also explain how our recommended model, <default model>, works."
- Shopify / blended only, or "I'll go with WorkMagic's recommendation": skip step 2 — explain how the recommended model works (card 8, no model branch).

**The questions, in order** (each with its purpose line; skip what the branch doesn't need):

| # | Purpose line (adapt, don't read out) | Question | Answer |
|-|-|-|-|
| 1 | Covered by the opener | When you optimize your ads today, which numbers do you treat as the source of truth? | Question card: <known tool> / Ad platforms (Ads Manager, Google Ads) / Shopify or blended numbers only / I'll go with WorkMagic's recommendation (<default model>). Other tools come through the card's free-text answer. No inferred tool: Another tool (Triple Whale, Northbeam, GA…) as the last option, with a field for the name |
| 2 | Start with the 1–2 numbers they act on, not everything | Which numbers do you check most? Pick up to two. | Question card, multi-select: platform + metric pairs that are valid for the branch and whose platforms are reconciled (third-party: DTC only; platform-reported: each ad platform with the sales platform it reports on), up to three, ranked by spend (choose-model Step 2) / Something else |
| 3 | Platform-reported: WorkMagic already syncs it, so they only confirm | Does <metric> of <value> for <period> match what you see in <dashboard>? | One question card; the question text holds the synced row as lines (spend, conversion value, conversions, metric) → Yes, that's what I see / No, <dashboard> shows something different / Not sure. Period: the last 30 days whose end + the source's default window ≤ today |
| 4 | Platform-reported, only after "No": the setting is the usual cause of a gap | Which attribution setting is <dashboard> on, and what does it show? | Question card: 7-day click + 1-day view / 7-day click / 1-day click / Not sure, then their number in chat |


Third-party branch: questions 3–5 and the request message are in the third-party-reconciliation skill (references/cards.md, card 5).

Shopify or blended only, or "go with WorkMagic's recommendation" → no questions after 1; go to card 8. After the last answer, run the comparison (card 6, 6b or 7).

## 7. Platform-reported comparison (Trust, part 2)

**Interaction:** Information in chat, then card 8. Two parts, in order.

**Part 1 — parity** (card 5, question 3): once the user confirms, one sentence — "That confirms WorkMagic reads your <platform> results exactly as <dashboard> does."

**Part 2 — the default model, side by side.** In chat, in this wording (fill the <…>; drop a sentence only where noted):

> Now let's compare it with the model we recommend you use day to day, **<iDDA>**.
>
> | <Platform>, <period> | <Metric> |
> |-|-|
> | <Dashboard> (<Platform>'s own count) | <value> |
> | WorkMagic <iDDA> | <value> |
>
> **Why they differ: two ways of giving credit.**
>
> - **<Dashboard>** credits <Platform> with the full sale whenever someone clicked a <Platform> ad in the last <click window> or saw one in the last <view window>. It can't see your other channels, so it takes full credit even when <2–3 other channels in the account> was part of the same purchase. It also counts sales that would have happened anyway, from customers who were already going to buy.
> - **iDDA** starts from your actual <sales platform> orders and follows each customer's whole path across every channel, so each order is counted once and the credit is shared. Then it's adjusted using your own lift tests, so <Platform>'s credit reflects the sales it actually caused, not just the ones it was present for.
>
> **What your own test showed.** In your <Platform> test from <start> to <end>, pausing <Platform> in a set of test regions showed it drove <incremental DTC sales> in additional DTC sales on <test spend> of spend: an incremental ROAS of <iROAS>, at <confidence>% confidence. That's the kind of evidence iDDA is built on, and it's why iDDA is the better number to set budgets on: it's anchored to what <Platform> actually adds to your business, measured in your own data.

Fill-in rules:

- Windows: the platform's attribution setting confirmed in card 5 (default Meta: 7 days click / 1 day view). A platform without view-through: drop "or saw one in the last …".
- Test: the channel's most recent completed test, DTC row, from `lift-test-readout`. Launch-to-measure tests: "turning on" instead of "pausing". Not significant: say so with its confidence score and drop "That's the kind of evidence…" down to "budgets on", keeping only "iDDA is calibrated with your lift tests". No completed test on that channel: replace the paragraph with "There's no lift test on <Platform> yet, so iDDA's credit for it rests on your tests on other channels. A <Platform> test would anchor it directly."
- MTA only (default DDA): table row "WorkMagic DDA"; the second bullet ends after "the credit is shared"; no test paragraph — instead "DDA shows what's associated with your sales; a lift test would show what <Platform> actually caused."

No breakdown into views, clicks and a remainder. Then card 8.

## 8. Daily model choice (Trust, part 2)

**Interaction:** Question card.

**Before the card:** run the closest-model checks in choose-model Step 3 (has data on this tenant; in both the dashboard and goal model lists). A model that fails isn't offered.

**Card** — three questions in one question card: the model, then the attribution window and the date type (choose-model Step 6). The lines go in the question text:

> "Which model do you want to use day to day? Any choice works: your saved views and goals will follow it.
> • <Default> (Recommended): <one line — iDDA: every channel on each order, calibrated with your lift tests; DDA: every channel on each order, credit shared>.
> • <Closest model>: <one line — Platform-reported: each ad platform's own numbers, as in <dashboard>. Closest to how you work today.>
> • Not sure yet: we'll use <closest model, or the default if there's none> for now and ask again at your next review."

Options: <Default> (Recommended) / <Closest model> / Not sure yet. Drop the closest model if it's the default. No model branch: default / Not sure yet.

> "How far back should a touch get credit for an order?" → 30 days (Recommended) / 7 days / 1 day. The option the comparison used is marked "same as <tool / dashboard>".

> "Which date should sales land on?" → Order date (Recommended): "the day the order was placed, so totals match <sales platform>" / Click date: "the day of the ad touch, the way <tool / dashboard> reports". Mark "same as <tool / dashboard>" where it applies.

**After the choice**, two sentences: what it means for their views and goals ("Your saved views and goals will use <model>…"), and what's next. Inside onboarding: the "After the choice" wording in the onboarding-trust skill (references/cards.md). On its own: offer a goal or views in that model ("Want me to set a goal or build your views in <model>?"). Don't re-argue the default or remind them they can switch. iDDA → card 9 before "what's next".

Not sure yet → closest model (or default), provisional; ask again at the next review.
**Fallback:** "Reply with the model (1, 2 or 3), the window (30 / 7 / 1 days) and the date (order or click)."

## 9. Calibration settings (Trust, part 2 — iDDA only)

**Interaction:** Question card; the explanation goes in the question text.

**Settings already saved:** "<Default> is set as your daily model. Your account already has calibration settings, which decide when lift test results update <default>:" + one line each for apply method (with next batch date) and time coverage + results waiting for the next batch, if any + one line on why the combination fits or doesn't. → Keep these settings / Review them.
**Card 1 (first setup, or Review):** one line first — "<Model> is set as your daily model. One last setting: when your lift test results update it." Then "How do you report numbers to stakeholders?" → On a fixed cycle / Ad hoc. "How often do you run lift tests? You've completed <n> since <month>." → Continuously / Now and then.
**Card 2:** "You <their reporting answer> and <their testing answer> (<n> tests since <month>), so I'd recommend <apply method> + <time coverage>:" ("I'd keep what you have" when it matches what's saved), then three short lines in business terms (choose-model Step 7, iDDA):
- **What it means:** when a new result updates iDDA, and whether numbers already reported change, and when.
- **For your reporting:** what this combination does for how they report, and its trade-off.
- **vs the default (Automatic + Historical):** what the default would do differently. Recommending the default → "vs <closest alternative>" instead.

One muted line: "Both settings can be changed later. Keeping each big channel's test fresh is what keeps iDDA current." → Use this / Use the default (Automatic + Historical) / Something else.
**Batch → Automatic with results waiting:** "<tests> are waiting for the <date> batch. When we switch, they can be applied right away, or skipped, which means they won't be applied at all." → Apply them now / Skip them. No answer → once more with a suggestion and "Keep the monthly batch instead"; then leave everything as it is.
