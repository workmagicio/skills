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

## 12. Saved views — old reports (Build routines)

**Interaction:** Question card.

**Old reports:** "Which 1–3 reports do you open most in <old tool>?" Then one line per report type: Moby reports → paste the public share link; everything else → screenshots of the report and its settings panel. No connector to set up. Then ask for every field that couldn't be read. Then the rebuild card: one line each, "Rebuild '<n>' → <saved view / Justin report (Justin only)> · <n> of <m> columns", one confirm. What won't carry over, one line each above.
**After building:** one line per view: its name and a link that opens it; a view waiting for a dimension says so. Default view: they set it from the View menu. Then card 10 for the dimensions those views need.
**Once a dimension shows:** one line per waiting view — "<Dimension> is now in <view name>" + link.
