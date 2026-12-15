# Naming rules — the breakdown question, then the rules

For cutting data by dimension, onboarding uses **naming rules only**: they're more flexible than tactics and one ad can carry several dimensions at once (product × funnel × creative format).

**Tactics aren't set up here.** Existing tactics stay exactly as they are — no edits, renames or deletes: a tactic is also how a lift test defines its cell, and calibration readouts join on its name. If a tactic is needed later (e.g. to scope a lift test), that's CS's job, outside onboarding.

### The breakdown question

A custom dimension is **a layer inside the views, not a view of its own**: the ones the user picks go into every picked view that has a slot for one (references/use-case-saved-view.md, Dimension slots). So ask before the use case card, then show the dimension inside each option's breakdown path.

1. *"Besides platform, what do you want to break down by?"* (multi-select) — one line on why: so the views split spend and results the way they work. Options: only dimensions the light scan found in this account's names (pass 1 below), most spend carrying it first, up to 4; a dimension that isn't in any name (e.g. SKU from the product catalog) is said up front as not available from names — never promised. "None" is a valid answer: the views are built by platform and campaign only.
2. For each picked dimension, one follow-up: *"Do you want to compare across all <dimension>s, or focus on some of them?"* → Compare across all / Focus on some (pick values).
   - **Compare across all** → a **breakdown** level in the slotted views.
   - **Focus on some** → a **scope**: the slotted views are filtered to those values instead of split by them. The view tool filters by name only (campaign / ad set / ad name contains), not by a naming value: filter on the text that carries the value in the names (e.g. campaign name contains "Auto"), and say so on the card. Values with no clean text to match → keep it as a breakdown and say why.

Skip the follow-up when only one value of the dimension carries meaningful spend (say what you took).

### From answers to proposals

Never start from "what's your naming convention". The proposals come from the breakdown answers:

| Input | How it shapes the proposals |
|-|-|
| Dimensions picked in the breakdown question | **One proposal per picked dimension**, whether it'll be a breakdown or a scope. Nothing is proposed for a dimension the user didn't pick, even if it's in the names |
| Old reports being rebuilt (the legacy-report-migration skill loads this file) | **One proposal per grouping a picked report uses** that isn't platform / campaign / ad set / ad (a Northbeam breakdown, a Triple Whale channel grouping, a Moby section grouped by part of the ad name). Same handling as a picked dimension: the report is built without it, waits for it, and gets it once it shows in reports |
| Question 2 — platforms they manage | **Which platforms each rule covers.** Only those platforms, and only ones with meaningful spend |
| A dimension the user asks for that isn't in any name | No rule. Say it isn't in the names today; if they want it, suggest adding it to names of new campaigns |
| Existing naming rules | A dimension that already has a live rule on a platform: no proposal; the view uses it right away |

Two passes over the names:

1. **Before the breakdown question** — a light scan to find which dimensions the names carry, so the question offers what's actually there.
2. **Right after the breakdown question** — the full Read below, only for the picked dimensions, on the chosen platforms; then the naming rule card, before the use case card.


### Read

For each picked dimension on each chosen platform. Tool: `database-query-run`; existing rules via `naming-convention-list`; separators via `naming-convention-separators-get`.

- For each platform with meaningful spend, look at **all three** name levels — ad, ad set, campaign — before deciding a dimension isn't there. Typical: Meta and Snapchat carry it in ad names; TikTok GMV Max and Amazon Ads only in campaign names; Google Shopping in ad set names.
- Sample 200+ recent, high-spend names per platform. Real names are the truth; a naming sheet is a hint.
- From the old tool (third-party branch): if the user exports its grouping rules (e.g. Northbeam segments), use the name-based ones; rules that match on IDs can't be carried over — say which.

### Propose

- **One level per platform per dimension** — the same property name can't exist twice on one platform. Pick the level with the most spend carrying the signal. Across platforms, the same property name rolls up into one dimension.
- **Method by what the value looks like**:

| Value | Method |
|-|-|
| Always in the same position, before any free text | Position |
| Has a unique prefix (e.g. `POV-`, `V3`) | Segment |
| Fixed list of values, no prefix | Segment, most specific first |
| Anchored to a marker (e.g. before `TOF` / `MOF` / `BOF`) | Regex |
| Free text, no anchor | Not extractable — say so |

- **One property with several values, not several properties.** Segment matching is first-match-wins, so each ad lands in one value; separate properties would count the same spend twice.
- Matching is case-sensitive: list the casings that actually occur, not every possible one.
- Abbreviations: ask, never guess.

### Simulate and check before showing

Apply the proposed rules to the sample. Per dimension: match rate and example extracted values. A low rate isn't automatically wrong — some fields are optional in the client's convention (say which).

### Naming rule card (one per dimension)

Dimension · platform → level and method · sample names with the value pulled out · match rate · values found. One confirm per dimension.

### Write and verify

Tool: `naming-convention-create` (set separators first with `naming-convention-separators-set` if needed). Then `naming-convention-list` shows each rule as matched within minutes, but the new dimension can take hours — sometimes overnight — to show in reports. Tell the user it'll appear later; check the match rate once it does.

**Then add it to the views.** Each round, check whether the dimension shows in reports. Once it does, add it to the breakdown of every view that's waiting for it (`saved-view-update-or-delete`, update — the same view, never a new one), and tell the user in one line with the view's link: "Product line is now in *Spend and results*." 

