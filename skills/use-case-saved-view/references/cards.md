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

## 12. Saved views — use cases (Build routines)

**Interaction:** Question card (multi-select).

**Use cases only — breakdown question first** (references/naming-rules.md): "Besides platform, what do you want to break down by?" → the dimensions found in the names (up to 4, multi-select) / None. Then, per picked dimension: "Compare across all <dimension>s, or focus on some?" → Compare across all / Focus on some.
**Use cases:** 4–6, one line each (view name, question it answers, why recommended, its breakdown path with the picked dimension in place — e.g. "platform → targeting type → campaign → ad set" — or its scope, anything not ready, e.g. "targeting type added once it shows in reports"); up to 4 per question card. A "[dimension] performance" view only when the dimension is their main lens or there are more picked dimensions than the views take. A use case the team already has a view for stays on the card, marked "your team has '<view>' — I'll link it". Never a links-only card: the user always picks.
**After building:** a table, one row per view — View (name, linked to the full URL that opens it) · Answers (the use case's question) · Breaks down by (its breakdown path, top first; a dimension still waiting marked "added once it shows in reports") · Compared with (the comparison period, or "—") · Time range (the link's preset). A view the team already had: "(your team's)" after the name. Under the table, one line: their default view is set from the View menu. Fallback (no table): the same, one line per view.
**Once a dimension shows:** one line per waiting view — "<Dimension> is now in <view name>" + link.

## 10. Naming rules (right after the breakdown question, or on its own)

**Interaction:** Question card; editing a rule needs an edit field (workaround: Other).

**Message:** per dimension the picked views need — platform → name level and method, sample names with the value pulled out, match rate.
**Card:** one question per dimension: "Add <dimension> on <platforms>? <rate>% of names" → Add / Edit (Other) / Skip. Unknown abbreviation: "What does '<abbr>' mean?" (Other).
**After saving:** "It can take a few hours — sometimes until tomorrow — to show in reports."
