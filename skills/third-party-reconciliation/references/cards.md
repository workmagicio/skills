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

## 5. The third-party questions (Trust, part 2 — third-party branch)

Asked after choose-model questions 1–2 (choose-model skill, references/cards.md, card 5). Same rules: one question per message, each with its purpose line.

**Third-party branch, after question 2** — data first, then only what the data doesn't show:

**Before question 3, check whether <tool> is already connected in this environment** (Justin: Justin's Triple Whale connector; Claude: Claude's). Connected → skip question 3: say "I'll read your <tool> settings and numbers from the connected <tool>, read-only." and go to Path A, asking questions 4–5 only for what it doesn't show. Not connected → ask question 3; "Connect <tool>" means this environment's own connector — Justin's in Justin, Claude's in Claude — never one from the other environment or another directory.

| # | Purpose line (adapt, don't read out) | Question | Answer |
|-|-|-|-|
| 3 | With their own data, I can compare against their actual numbers instead of explaining the gap from one side | "Besides the number itself, can you share the data behind it? Connecting <tool> or an order export lets me check every order against WorkMagic, read-only. Your <channel> numbers, as a screenshot or pasted in, allow a channel-level check." | Question card: Connect <tool> (when its connector exists) / Share an order-level export / Share your <channel> numbers ("Spend, revenue and <metric>: screenshot or paste") / Not now ("Skip sharing numbers"). <Channel> numbers → the request message below, then Path B (card 6). Only the metric to hand → same option; spend is asked once. Not now → no numbers at all: question 4 (settings only), no question 5, then card 6b. Connect → this environment's <tool> connector (Justin's in Justin, Claude's in Claude). Export: order number, date, amount, the channels <model> credited, a recurring subscription marker if they have one |
| 4 | The settings behind a number are usually what explains a gap | Only what the data didn't show: model · window · date basis | One question card, up to three questions, each with Not sure. After Not now: model and window only (date basis optional) |
| 5 | We need the number exactly as they see it, for a fully settled period | Only if the data didn't show it: "What does <metric> show in <tool> for <period>, on <model> with a <window> window?" | In chat. Period: the last 30 days whose end + their window ≤ today. Not asked after Not now or when the client shared their numbers |

**Channel-level numbers → request message**, in chat, once. Period from choose-model Step 2; spend and revenue required (third-party-reconciliation.md, Inputs):

> "Great. Please pull this from <tool>'s attribution page for **<period>**. That period has had time to settle.
> **A screenshot works,** as long as it shows the model and window selector at the top. **Or paste it in** like this:
> | Channel | Spend | Attributed revenue | <metric> |
> |-|-|-|-|
> | <pinned channel> | | | |
> I need spend and revenue as well as <metric>, so I can first confirm we're looking at the same <channel> spend. If it's just as easy to send the whole channel table, that helps too. <Channel> alone is enough.
> **Also tell me** (skip anything the screenshot already shows): attribution model · attribution window · whether revenue is gross or net of discounts and refunds, if you know."

After it: question 4 only for settings the numbers didn't show; question 5 isn't asked. Missing spend or revenue → ask for it once before the comparison. Still not available → carry on with what they gave; card 6 says "Spend not confirmed".

After the last answer, run the comparison (card 6 or 6b).

## 6. <Tool> vs WorkMagic (Trust, part 2)

**Interaction:** Information, then card 8. New card type (toggle, number field, bars, expandable bridge rows). Workaround: the bridge as a table per number, breakdown rows indented.

Labels and numbers only, plus the context line on the recurring subscription row. The one explanation sentence goes in chat above the card; in Claude it goes at the top of the card, since text before a card may not be shown.

**Header:** "<Tool> vs WorkMagic", a toggle per pinned number.
**Subline:** metric · period · window · their model vs the closest WorkMagic model. Spend not shared: add "Spend not confirmed", and a footnote line "Assumes <tool>'s <channel> spend matches WorkMagic's (<spend>)."
**Settings read** (when questions 4–5 were skipped because the data showed them): one line of tags — model · window · date basis · "Read from <tool>" ("From your numbers" for channel-level numbers) — so the user can see them and correct them.
**Order match** (Path A only): one line before the bridge — "Both tools see the same orders: N% match by order number." Orders only one side has: the reasons from third-party-reconciliation.md Path A step 1, on click.
**Their number:** prefilled from card 5 or read from <tool>; never filled in for them.

**Bridge** (steps from third-party-reconciliation.md; leave out steps that are 0 or don't apply). Every row carries its label — Measured / Estimated / Residual, per the label table in third-party-reconciliation.md. The main rows add up from top to bottom.

| Row | Value |
|-|-|
| **<Tool>** | Their number |
| Subscription orders WorkMagic doesn't count | Only when the order filter excludes a subscription source the client kept excluded on card 4a. One step, all excluded subscription orders: <tool>'s credit from them, removed. Replaces the recurring subscription row. Context line on click: "Your settings leave <app> orders out of WorkMagic, so <tool> counts orders WorkMagic doesn't: first subscription orders, and recurring ones, which <tool> credits back to the ads behind the first order." |
| Recurring subscription orders | Only when WorkMagic counts subscription orders. One net step, expandable (below) |
| Double counting | Only when it applies (never for Triple Attribution vs Any Click) |
| Window: <their window> vs 30 days | Only when it applies. Path B: a range from the window estimate (third-party-reconciliation.md), "~−a to −b" on the bridge; the rows add up using the midpoint, and Other differences carries the rest |
| Other differences | Residual. Expandable into reasons (Path A) or possible reasons (Path B), below |
| **WorkMagic <model>** | The closest model's number |

**Recurring subscription orders, expanded:**

- Context line: "Recurring subscription orders: <tool> credits each one to the ads behind the customer's initial subscription order, so <channel> keeps getting credit every month. WorkMagic credits most of them to your subscription app, since an automatic charge usually has no ad click before it." (The <tool> half to be confirmed against pilot data; if it's not the initial order's ads, say "the ads the customer clicked before".)
- "<Tool>'s credit to <channel>, removed" · −value
- "WorkMagic's credit to <channel>, added" · +value. Left out when 0.
- Muted line: "Without recurring subscription orders: <tool value> vs <WorkMagic value>"

**Other differences, expanded:** only reasons that move credit between channels (third-party-reconciliation.md, Gap diagnosis). Missing tracking tags aren't one — they lose ad and campaign level, not the channel — so they never appear on this card.

- **Path A:** "Share of the orders the two tools credit differently", then one row per reason that isn't already a bridge step (the old tool's method is: recurring subscription orders, window, double counting) — e.g. no tracked touch before the order, cross-device identity, naming only — each with its share of mismatched orders, adding up to 100%.
- **Path B:** titled "Possible reasons"; one row per Gap diagnosis finding, each in its own units (orders, visits per 100 clicks), not added up.
- **Fixable by the client:** the row comes first, says what's still to fix now, and has a button to the card that fixes it. Fixed since the period ended: "Fixed since <date>", no button.
- **WorkMagic-side** (e.g. click capture): "We're looking into this", no button.
- Last line, only when a fix exists: "I'll re-run this comparison after the fix."

**Footnote** (Path B only, when a subscription step is estimated): "~ Without your <tool> data, we can't see how it credited subscription orders. This step is estimated from <basis>." First-order method: "how WorkMagic credits your first subscription orders over the last 12 months". Order-share method: "their share of your orders (N%)" — N is the recurring share, or the share WorkMagic doesn't count when the subscription app is excluded. When the window step is estimated, add: "The window step extends WorkMagic's last 30 days of touches past day 30, so it's shown as a range." When the share is all-time (no Rule 2 split for the period), write "(N%, all-time)". Path A: no footnote, no ~.

**Not on the card:** the order-level agreement rate (recorded in the account records as the baseline for re-runs; not shown until DS defines it for multi-touch models), and no separate order-by-order section.

**Wording:** client-facing copy says "recurring subscription orders", never "renewals" — the same term as Rule 2 in card 4a.

**No default-model number here.** This card compares their model with the closest WorkMagic model only. Before card 8, two or three sentences in chat on how the default model gives credit and what changes for their channels (third-party-reconciliation.md Stage 2).
**Footer:** "Share a <tool> export" (if <channel> numbers in card 5) · Choose my model. No fix lines here: fixes sit on their rows under Other differences.

## 6b. What to expect vs <tool> (Trust, part 2 — Not now)

**Interaction:** Information, then card 8. For a client who chose Not now in card 5 (no <tool> number), or a subscription-heavy client whose subscription step can only be estimated from order shares (third-party-reconciliation.md, Path B step 1). No bridge, no residual, no order match.

**Header:** "What to expect vs <tool>", a toggle per pinned number.
**Subline:** metric · period · the closest WorkMagic model, and the <tool> settings from question 4 as tags (Not sure shown as "not confirmed").
**Opener** (at the top in Claude): "Here's WorkMagic's number in the model closest to <their model>, and why <tool> usually shows something different. You can hold it up against <tool> yourself."
**Their number**, when they shared it: one row above WorkMagic's, "Your <tool> number", with its settings. Not added up with anything.
**WorkMagic's number:** the closest model's value for the pinned metric and period, with its settings (window · date basis). Model Not sure → the closest model for each likely <tool> model, one row each, labeled by the <tool> model it stands in for.
**Why <tool> usually differs** — one row per known step that applies (third-party-reconciliation.md, Path B), each with its direction and, where WorkMagic data can size it, the size:

| Row | Shows |
|-|-|
| Subscription orders WorkMagic doesn't count | Only when the order filter excludes a subscription source. "<tool> counts them, first and recurring orders; WorkMagic doesn't" · their share of DTC orders (N%). Replaces the recurring row |
| Recurring subscription orders | Only when WorkMagic counts subscription orders. "<tool> credits them to the ads behind the first order; WorkMagic credits them to your subscription app" · their share of DTC orders (N%) |
| Double counting | Only when it applies (never for Triple Attribution vs Any Click). Direction only |
| Window: <their window> vs 30 days | Window estimate as a range in the pinned metric ("<tool> likely ~+a to +b higher") |

Each row says which way it moves <tool>'s number. No total, no "expected <tool> number": shares of orders aren't shares of <channel>'s credit.
**Not on the card:** gap diagnosis findings (kept for when they share numbers).
**Footer:** "Share your <channel> numbers" (Not now; runs card 6) or "Share a <tool> export" (they shared their number; runs Path A) · Choose my model.
**Account records:** old-tool data `none`; the ratio-stable check in Build routines is `n/a`.
