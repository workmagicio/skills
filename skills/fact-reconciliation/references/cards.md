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

## 3. Check your numbers (Trust, part 1)

One card per measurement-ready platform, one at a time: sales platforms first, then ad platforms by spend.

**Interaction:** New card type (per-line ✓ / ✗ with a field, upload button). Workaround below.

**Header:** "Check your numbers · <platform>" · Needs your check (`needs_input`) · "<Client> · Step 2 of 3: Trust · Platform N of M".
**Opener:** (inside onboarding, the Part 1 opener in the onboarding-trust skill comes first) "Let's check the numbers against your sources. Mark each month ✓ if it matches <source>, or ✗ and type your number." (Drop the first sentence after the first platform.)

| Section | Sales platform | Ad platform |
|-|-|-|
| **By month** (last 3 full) — confirmed | Orders, with the breakdown below it, one row per item; Sales. ✓ / ✗ per month | Spend. ✓ / ✗ per month |
| **Last 7 days** — for reference, not confirmed | Orders and sales per day. Imported weekly data: **Latest weeks** instead, one row per week, with the date the latest data ends | Spend per day |
| Upload | "Or attach a <source> export and I'll check every line." | Same |

- **Breakdown under each Orders line**: one row per item (label left, count right), never a run-on list. Only items in the data.
  - Shopify: payment status (Paid, Partially refunded, Refunded, Pending, Voided, Partially paid, …), largest first; they add up to the total. Cut months by order date in the tenant timezone — the order-level create time is UTC.
  - Amazon: "Not included: Canceled" and "Not included: Pending" rows (not in the total, so the client can add them back); leave out a row that's 0.
  - TikTok Shop (no payment status): "With a sales value" and "$0 or fully refunded"; they add up to the total.
- **Muted note per metric — one line**: basis · where to check. Nothing else.
  - Shopify orders: "By created date, <timezone> · Shopify Admin › Orders"
  - Shopify sales: "USD, before refunds · sum of order Total, not Analytics › Total sales"
  - Amazon orders: "By order date, <timezone> · Seller Central reports (Pacific time, so days can shift by one)"
  - TikTok Shop orders: "By order date, <timezone>, sample orders <left out | included> · Seller Center › Orders" — from the tenant's free-sample filter setting; never assume it's on
  - Imported platforms: "As imported · your <platform> report"
- **Explanations move to ✗.** Don't put these on the card; give them in the diagnosis when a line is ✗: cancelled and test orders are in the total and can't be split out; add up the statuses you count as valid; TikTok Shop orders synced into Shopify are on the TikTok Shop card.
- **Imported weekly data**: one line under the opener — "<Platform> data arrives as weekly totals, split evenly across the days of each week, so a week that spans two months is split between them."
- **Flags**: a warning on the line, one short sentence. Partial or full month above the month before: "Higher than last month, mostly <dates>. Check <source> first." A few days inside a month far above normal: "<dates> runs about N× a normal day. If this month is off, check that week first." A missing day: "No data for <date>". Flag what the data shows; don't name a cause (Prime Day, a sale) you can't confirm.

**Footer:** "Next: <platform>" · Send <platform> answers.

**After:** each ✗ as a number. Within 2%: "within tolerance". Above: the gap, the cause found (TikTok orders, sales definition, refund date) with its size; ask to re-check. Platform done when every monthly line is ✓ or within 2%. Never "matched".

**Claude:** no upload control in the card — the upload line reads "Or attach a <source> export in the chat and I'll check every line."
**Workaround:** tables above; one card per platform, one question per monthly line (sales platform 6, ad platform 3): "<metric> · <month>: WorkMagic <value> — matches <source>?" → ✓ / ✗ (Other = their number).
**Fallback:** "Reply ✓ or ✗ per month (e.g. 'all ✓ except Oct sales: 11,602,410'), or attach an export."

## 4. Which orders count / which spend counts (Trust, part 1)

After every platform is reconciled: 4a, then 4b. Same 3 months as card 3.

**Interaction:** New card type (pre-checked checkboxes per row, per-rule ✓ / ✗ with a field). Workaround below.

### 4a. Check which orders count

**Header:** "Check which orders count" · Needs your check · "<Client> · Step 2 of 3: Trust · <sales platform> · <window>".
**Opener:** "Choose which orders count toward WorkMagic, then confirm how subscription orders are recognized." Amazon and TikTok Shop (no Section 2): "Choose which orders count toward WorkMagic."

One card per ready sales platform — every ready sales platform gets one, whatever its type; a platform is never skipped because a tool to save it is missing (see "No tool to save it" below). Shopify has two sections, in this order; Amazon and TikTok Shop have Section 1 only.

**Section 1 · Order filter** — "All orders are included. Uncheck any that don't belong." Every value in the data for each dimension, kept and excluded orders together, over the window. Don't show which values are excluded today. Each dimension is its own group, in the order of the platform's table.

A dimension the data can't count (no order-level data, or the field isn't queryable): keep the group with one row per known value and no counts, and one muted line — "Can't be counted here — check <where> before you choose." Still checked by default.

**Shopify**

| Group | Rows | Choice |
|-|-|-|
| By shipping country | Every shipping country, plus "No shipping country"; orders and share, largest first | Checkbox, checked by default (included) |
| By order app | Every order app; orders and share, largest first. Draft orders, POS, multi-store sync, exchange, help-desk and subscription apps: one clause on why it's worth a look, on the row (subscription app: excluding it removes its orders from WorkMagic while an old tool still credits them to ads). Flag, never propose | Checkbox, checked by default (included) |
| Always excluded | Hard-coded exclusions: Orders tagged TikTokOrderID (TikTok Shop orders synced into Shopify, counted on TikTok Shop instead); orders | No choice — "Excluded" |

**Amazon**

| Group | Rows | Choice |
|-|-|-|
| By marketplace | Every marketplace in the data (Amazon.com, Amazon.ca, Amazon.co.uk…, plus "Other"); orders and share, largest first. Stands in for shipping country when there's no order-level country | Checkbox, checked by default (included) |
| By fulfillment channel | Fulfilled by Amazon · Fulfilled by merchant; orders and share | Checkbox, checked by default (included) |
| B2B orders | One row; orders and share | Checkbox, checked by default (included) |
| Replacement orders | One row; orders and share | Checkbox, checked by default (included) |
| Always excluded | Pending and Canceled orders (not in WorkMagic's order total); orders each, leave out a row that's 0 | No choice — "Excluded" |

Amazon Vendor data arrives as report totals, not orders, so fulfillment channel, B2B and replacement usually can't be counted for Vendor: use the "Can't be counted here" line.

**TikTok Shop**

| Group | Rows | Choice |
|-|-|-|
| Sample orders | One row: free-sample orders; orders and share | Checkbox, checked by default (included) |
| By shipping country | Every shipping country, plus "No shipping country"; orders and share, largest first | Checkbox, checked by default (included) |

Shares add up to 100% within a group. An app, marketplace or country with a few orders still gets its own row.

**No tool to save it.** When the session has no tool that writes this platform's order filter (Amazon today, everywhere; Shopify and TikTok Shop on a surface without the order filter tools), the card is still shown and confirmed the same way. Footer: "We'll record your choices; set them in WorkMagic Settings › <order filter location>." After Confirm: record the choices as pending in the account records, and in the save confirmation list what to set and where — never say it's saved. No change from the default (every row kept) → record "no exclusions, confirmed"; nothing to set.

**Section 2 · Subscription order definition** (Shopify only) — "Subscription orders still count as orders. These rules only label them so later comparisons can split them out." Each rule is shown as field conditions, the way the product shows them (`Order tag contains any of "…"`, `Order app contains any of "…"`), with the orders it matches.

| Rule | Content | Choice |
|-|-|-|
| Rule 1 · subscription orders | The conditions and how they combine; orders matched. If a condition matches nothing but a small change would (e.g. "subscribe" vs "Subscribfy"), say so on the line with the condition that would work and what it matches | ✓ / ✗ (✗ opens a field) |
| Rule 2 · split initial vs recurring subscription · optional | Which side is tagged (initial or recurring) and its condition, proposed from the data; then the split of Rule 1's orders: initial N · recurring N (adds up to Rule 1). No proposal in the data: "Worked out from each customer's order sequence" | ✓ / ✗ (✗ opens a field) / Not needed |

No confidence tag on proposed rule values: the rule's own ✓ / ✗ is the confirmation. Rule 1 changes → recompute Rule 2. Rule 2 is only shown when Rule 1 matches orders that count.

**Footer:** "Changes apply to new orders now, past orders within a week." · Send answers. On Shopify, Rule 1 and Rule 2 need an answer (Not needed counts). Filter rows need no click: every row starts checked, and an unchecked row is struck through and marked "Excluded".

### 4b. Check which spend counts

**Header:** "Check which spend counts" · Needs your check · "<Client> · Step 2 of 3: Trust · <window>".
**Opener:** one line — the filters in effect, and whether any campaign looks like another market or store (e.g. "All campaigns count today. None look like another market or store.").

**One row per measurement-ready ad platform that supports the campaign filter** — not only platforms with candidates. Platforms that aren't ready yet get this card when they become ready.

| Row | Content | Choice |
|-|-|-|
| <Platform> | Campaigns with spend in the window · spend. A rule in effect: its summary in one line | All count (default, no click needed) / Filter some. With a rule in effect: Keep this rule (default) / Edit |
| Candidate (when a campaign name points to a market or product the store doesn't sell) | One clause on the row: "N campaigns look like <market or product> · $X". Prefill the exclusion value in the editor; the default stays All count. Suggest keeping spend that belongs to a sales channel in the account | — |

**Filter some / Edit** opens the rule editor under the row, in the product's form (Settings › Integrations › Campaign filter rule):

- **Inclusion rules** (keep campaigns that match) AND **Exclusion rules** (remove campaigns that match).
- Each: "Campaign name" · contains any of / doesn't contain any of · values, one per Enter.
- One condition group per section, campaign name only. Ad set rules and a second condition group are set in Settings.
- Plain text only: a value with . | ? * + ( ) [ ] { } ^ $ \\ gets an inline error and isn't added.
- **Live preview** under the editor: "Leaves out N of M campaigns · $X", then the first 5 names and "and N more". Matching is case-insensitive.

Platforms without a campaign filter (Universal Ads, Tatari, LinkedIn, Roku) and imported ad data: one line — "<platforms> can't be filtered here."

**Footer:** Confirm. When it takes effect goes in the save confirmation, not on the card.

**Workaround:** tables above; one multi-select question per filter group ("Exclude any of these?", Keep everything = none selected); spend: one question per ad platform → All count / Filter some (Other = the rule in words, e.g. "remove campaigns whose name contains CA_"); subscriptions as two questions: Rule 1 → Yes / Not right (Other), Rule 2 → Yes / Not right (Other) / Not needed.
**Fallback:** numbered list per group; "Reply with the numbers to exclude, ✓ / ✗ for Rule 1, and ✓ / ✗ / not needed for Rule 2." Spend: "Reply 'all count', or a rule per platform, e.g. 'Meta: remove campaigns whose name contains CA_'."
