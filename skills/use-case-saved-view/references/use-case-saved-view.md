# Saved views from use cases

## What it does

Recommend 4–6 use cases from the user's answers in Build routines; the user picks which ones they want; you build each picked view from the use case's template, filled with their answers, their daily model and the account's data, and hands back a link that opens each view on the dashboard.

## Choosing use cases

Recommend 4–6, from the answers to the questions in the onboarding-build-routines skill (Questions):

| Use case | Recommend when |
|-|-|
| How did last week go? | Q5 weekly, or Q1 reporting to leadership or clients |
| What changed in performance? | Q5 daily, or Q1 analysis and measurement |
| Where is ad spend going, and what is it driving? | Q1 campaign management or cross-platform strategy |
| How are prospecting and retargeting performing? | Q4 new-customer efficiency **and** funnel stage is in the names (or already a live naming rule, or existing funnel tactics — break down by tactic) |
| Which campaigns need a closer look? | Q1 day-to-day campaign management |
| How do platforms compare for budget review? | Q2 2+ platforms **and** Q3 yes |
| How do I explain results to leadership or clients? | Q1 reporting to leadership or clients |
| Why do WorkMagic and platform numbers differ? | Q1 analysis and measurement, or they looked at platform-reported numbers before (Trust) |
| How are my [naming dimension] performing? | Only when a picked dimension is their main lens (most of their decisions are made by it, e.g. a product-line owner), or they picked more dimensions than the slotted views take (the extra ones). Otherwise the dimension goes into the other views' slots, not into a view of its own |

Ranking:

- A use case matching more answers ranks higher.
- Cover each role picked in Q1 with at least one use case.
- Include one that matches the Q5 frequency.
- Picked dimensions ride inside the use cases: each option on the card shows its full breakdown path with the dimension in its slot (e.g. "platform → targeting type → campaign → ad set"), or its scope ("Auto campaigns only"). Say on the option when the dimension will be added once it shows in reports.
- A question card holds at most 4 options: offer the top 4; name any others in one line and build them on request.
- Don't leave out a use case because the team already has a matching view: keep it on the card and add "your team has '<view name>' — I'll link it" to its line. Deduplication happens only after the user picks (Picking and building, step 2). If every option already has a matching view, still show the card: the user picks the ones they'll use and gets the links.

Each recommendation says in one line which answer it comes from ("you check weekly", "you report to leadership").

"Would a different attribution model change the answer?" isn't a saved view — a view holds one model. Answer it in chat with the model comparison when asked.

## What a view is made of

| Element | What it covers | Filled from | Stored in the saved view |
|-|-|-|-|
| **Metric** | Table columns, in order; 1–2 of them charted on the trendline | Use case template, with the primary metric from question 4 first | Yes |
| **Dimension** (break down by) | 1–5 nested levels: platform, account, campaign, ad set, ad, or a naming rule property | Use case template, with the picked dimension in the template's slot (Dimension slots below) | Yes |
| **Attribution setting** | Model · date type · attribution window | Trust (daily model, and the window and date type agreed there) | Yes |
| **Filter** | Ad platforms · campaign / ad set / ad name contains or doesn't contain · metric thresholds (e.g. spend > 0) | Question 2 (platforms); use case template | Yes |
| **Time range** | The dates shown | Question 5 (how often they check) | **No**, by design — the page's date picker decides. Carried in the link instead |
| **Comparison** | None, previous period / week / month / quarter / year | Use case template; question 5 | Yes |

Set by default, not asked:

- **Page**: Ads Channel.
- **Trendline**: follows the break-down-by; no separate setting (leave the page's automatic grain).
- **View name**: a default from the use case (see Templates), with a platform added if the view is filtered to one (e.g. "Meta · Campaigns to watch"). Names must be unique on the page: if taken, add a qualifier. The user can rename it on the dashboard.
- **Shared** with the team.

Time range isn't saved in a view, by design: put it in the dashboard link as a rolling preset (see Picking and building).

### Defaults per element

**Metric** — picked at build time from the account's metric list (`dashboard-metrics-list`; it's long and varies by account, so never hard-code it). Pick by role, in this order:

1. **Ad spend — always the first column.**
2. **Primary KPI** from question 4, in the daily model — always the second column. Trendline: ad spend and the primary KPI.
3. **The primary KPI's whole family** — every metric of the outcome the user picked in question 4, in the daily model, in every view (not just the count behind the KPI):

| Question 4 | Columns after ad spend, in order |
|-|-|
| New-customer efficiency | New customer ROAS · CAC · New customer orders · New customer sales · New customer sales ratio |
| Total efficiency | ROAS · Cost per order · Orders · Sales |
| Customer acquisition cost | CAC · New customer orders · New customer ROAS · New customer sales |
| Another goal set in the account, or Other (their own words) | The goal's metric or the one they named, then the count and value it's built on (e.g. orders and sales for a cost-per-order metric) |

   Use the all-sales-platform variant of each metric (the key the tool returns when a store isn't MTA ready). Profit metrics (POAS, net profit) are DTC-only and are hidden under DDA and iDDA while the primary store isn't MTA ready: leave them out then, and say so in one line.
4. **What the use case needs** — the metric intent in its template row, after the family.

Size to the use case: a summary view (by platform) stays at the family plus 1–3 columns; a diagnostic view (campaign → ad set) carries the full family plus every ad platform metric (see Templates).

**Goal column** — not a metric key: the page adds it by itself, right after the first column, when the account has a goal, the view includes the goal's metric column, and the view's model, window and date type match the goal's. So whenever a goal exists: include the goal metric, build the view in the goal's attribution setting, and make the goal's level the top breakdown level (a platform goal → platform first; a tactic goal → tactic first). Otherwise the Goal column shows "-" on every row. If a use case needs another top level, say on the link that the Goal column won't fill in that view. Prefer metrics the account already uses: custom metrics, and metrics in the team's existing saved views. If more than one metric fits a role, pick the one shown by default on the page.

**Dimension** — the template's levels, with the picked dimension put into the template's slot (Dimension slots below):

- **Breakdown** (user said "compare across all"): insert the dimension as a level at the slot. One dimension per view; with several picked, the one with the most spend carrying it goes in, the others get a "[dimension] performance" view if the user wants one.
- **Scope** (user said "focus on some"): don't add a level; filter the view to those values with a name-contains filter on the text that carries them, and add the values to the view name ("Campaigns to watch · Auto").
- **Live or not**: a dimension whose rule matches and shows in reports goes in now. Otherwise build the view without that level, say next to the link that it'll be added, record the view as waiting for that dimension (the mta-onboarding skill (references/trigger-and-state.md)), set the rule (references/naming-rules.md), and once it shows, insert the level into **every** waiting view and tell the user in one line per view. A scope filter on names works at once — it doesn't wait for the rule.
- The goal's level stays the top level, so the Goal column keeps working: the dimension goes after it.

Tactics only where the account already has them — onboarding doesn't create tactics.

**Attribution setting**:

- Model: the daily model chosen in Trust. If it's provisional, use it and say so next to the link. The model isn't checked against the account when saving: if it isn't available, the page silently falls back to its default — check first.
- Date type and window: as agreed in Trust — order date and 30 days unless the user chose otherwise there (e.g. matched to the old tool).
- Check the model is available on the account before building: if it isn't (iDDA not calculated yet, DDA not on the plan), the page silently falls back to its default.

**Filter** — platforms from question 2 when the user manages only some of them; otherwise none. Keep the default threshold (rows with spend or orders) unless the template says otherwise.

**Time range and comparison** — by question 5:

| Question 5 | Time range (link preset) | Comparison (saved in the view) |
|-|-|-|
| Daily | Last 7 days (`last7D`) | Previous period |
| Weekly | Last 7 days (`last7D`) | Previous week |
| Monthly | Last 30 days (`last30D`) | Previous month |

A use case template can override these (e.g. a budget review is monthly whatever the answer).

## Templates

Metric intent is what the use case needs on top of the primary metric, cost and volume; the actual metrics are picked from the account's list. Time range and comparison are from question 5 unless shown.

| Use case | Default view name | Breakdown | Metric intent | Filter | Time range / comparison |
|-|-|-|-|-|-|
| How did last week go? | Weekly review | Platform | The primary KPI's whole family, week over week (the comparison does the week-over-week) | — | Last full week / previous week |
| What changed in performance? | Performance changes | Platform → campaign | Change vs previous period | Spend > 0 | From question 5 / previous period |
| Where is ad spend going, and what is it driving? | Spend and results | Platform → campaign | Share of spend and of results | — | From question 5 / none |
| How are prospecting and retargeting performing? | Prospecting vs retargeting | Funnel (naming rule) → platform | New vs returning customers | — | From question 5 / previous period |
| Which campaigns need a closer look? | Campaigns to watch | Platform → campaign → ad set (goal level first when a goal exists) | The primary KPI's whole family, then every ad platform metric: impressions, CPM, clicks, CTR, CPC, ad platform orders, sales, ROAS and cost per order, ad platform conversions, conversion value, conversion ROAS and cost per conversion | Their platforms only; spend > 0 | Last 7 days / previous period |
| How do platforms compare for budget review? | Budget review | Platform | Share of spend vs share of results; marginal efficiency if available | — | Last full month / previous month |
| How do I explain results to leadership or clients? | Leadership summary | Platform | Headline totals only | — | Last full month / previous month |
| Why do WorkMagic and platform numbers differ? | WorkMagic vs platform | Platform → campaign | Platform-reported results next to WorkMagic's | — | From question 5 / none |
| How are my [naming dimension] performing? | [Naming dimension] performance | [Naming dimension] → platform | Share of spend and of results | — | From question 5 / previous period |

### Dimension slots

Where a picked dimension goes in each template. "—" = no slot: the view stays as it is.

| Use case | Breakdown with the dimension | Why |
|-|-|-|
| How did last week go? | Platform → **dimension** | See which part moved the week |
| What changed in performance? | Platform → **dimension** → campaign | Find the change, then the campaign behind it |
| Where is ad spend going, and what is it driving? | Platform → **dimension** → campaign | Spend and results by the way they plan |
| Which campaigns need a closer look? | Platform → **dimension** → campaign → ad set | Diagnose inside the part that's off |
| How are prospecting and retargeting performing? | — | Already built on a dimension (funnel) |
| How do platforms compare for budget review? | — | Budget is decided by platform |
| How do I explain results to leadership or clients? | Platform → **dimension**, only if they report by it | Headline totals otherwise |
| Why do WorkMagic and platform numbers differ? | — | A per-platform question |
| How are my [naming dimension] performing? | (is the dimension) | — |

With a goal, "Platform" means the goal's level (platform or tactic). The view tool takes up to 5 levels.


## Picking and building

1. **Recommendation card** (card 12 in references/cards.md): the 4–6 use cases, each with its default view name, one line on which answer it comes from, its breakdown path with the picked dimension in place (or its scope), and anything not ready yet (e.g. the dimension still showing up). The user picks the ones they want. No other view settings on the card — the view itself shows them.
2. For each picked use case, check `saved-view-list`: an equivalent view (same model, window, date type, breakdown, comparison and platforms) is linked instead of created. If one exists but differs from the template (another model, no platform filter), say how it differs and ask: use it as it is / update it / make a new one.
3. Create each picked view with `saved-view-create`, shared with the team. A default view is per user and you can't set it for the customer: if they want one as their default, tell them to set it from the View dropdown.
4. Check with `saved-view-list` that it was saved with the model, window, date type, metrics, breakdown and filters from the template.
5. **Hand back one full link per view** that opens it — never a bare path: host, tenant, page path, the view's id from `saved-view-create` (`viewId`) and the time range. E.g. `https://platform.workmagic.io/accounts/12345/analytics/channel/ads?viewId=355&dateRange=last7D`. Format under Dashboard link below. Everything else — model, window, date type, columns, breakdown, filters, comparison — comes from the view, so don't add those as parameters (link parameters override the view's values).

6. Naming rules for the picked dimensions are set before this card, right after the breakdown question (references/naming-rules.md). A dimension that doesn't show in reports yet: once it does, insert it into every view waiting for it (same view, `saved-view-update-or-delete`; never a new one).

If the user wants a change after opening it, update the same view rather than creating a new one (`saved-view-update-or-delete`). Delete only when they ask.

## Saved view fields

`saved-view-create` builds the view from a clone of the page's WorkMagic preset view, with the inputs below applied on top. `saved-view-update-or-delete` (update) loads the existing view and changes only what's passed. When editing an existing view, read it with `saved-view-list` (raw config with `includeRawConfig=true`) — never rebuild it from scratch.

| Field | From | Rule |
|-|-|-|
| Page | Default | Ads Channel (`attribution-ads`) |
| View name | Use case / user | 1–100 characters, unique on the page (case-insensitive on create) |
| Shared | Default | Yes |
| Model | Trust | `incrementality_adjusted` (iDDA), `data_driven` (DDA), `last_paid_click`, `last_click`, `first_click`, `any_click`, `any_click_ads_vta`, … Not checked against the account — falls back silently if unavailable |
| Attribution window | Trust | 1 / 7 / 30 |
| Date type | Trust | `event_date` / `src_date` |
| Metrics | Use case + `dashboard-metrics-list` (dataset `ads_attribution`) or `custom-metric-list` | Column keys in display order, 1–100; each must be in the metric library or a custom metric |
| Trendline metrics | Use case | 1–2, must be among the columns |
| Trendline grain | — | Omit: the page chooses |
| Breakdown | Use case + `naming-convention-list` | 1–5 unique levels, first = top: platform, account, tactic, campaign, adset, ad, `naming_convention::<Property>` (property must exist and have matched at least once) |
| Filters | Use case / question 2 | Thresholds (≤20, one group, and/or), ad platforms (connected ones), name filters on campaign / ad set / ad name (contains / not contains, ≤20). **Passing any filter replaces all filter groups**, including account / tactic / naming filters set in the UI; passing none keeps them. A new view inherits the preset's filter (spend > 0 or orders > 0) |
| Comparison | Use case / question 5 | none / previous_period / previous_week / previous_month / previous_quarter / previous_year. No custom dates |
| Time range | — | Not stored, by design. Goes in the link |

Update, delete, default:

- **Update**: pass only what changes; must change something. Preset views can't be changed.
- **Delete**: removes it for everyone it was shared with. Only when the user asks.
- **Set default**: per user — only the caller's own default. You can't set the customer's.

Dashboard link (the tools return none — build it). Always the full URL, so the user can open it from chat, Slack or a work item:

```
https://platform.workmagic.io/accounts/{tenantId}/analytics/channel/{page}?viewId={id}&dateRange={preset}
```

- `{tenantId}`: the tenant the view was created on.
- `{page}`: `ads` (Ads Channel) or `all` (All Channels).
- `{id}`: `id` from the `saved-view-create` result (or `saved-view-list` for an existing view).
- `{preset}`: the time range from the table under Defaults per element.


| Parameter | Values |
|-|-|
| `viewId` | The saved view's id (from `saved-view-create` / `saved-view-list`). Opens that view |
| `dateRange` | Rolling preset (`last7D`, `last30D`, `last90D`, `last3Months`, `last6Months`, `last12Months`, `week`, `month`, `quarter`, `year`) or `YYYY-MM-DD,YYYY-MM-DD` (fixed). Invalid → last 7 days |
| `model` | As above; locked or unusable → page default |
| `attributionWindow` | 1 / 7 / 30 |
| `dateType` | `event_date` / `src_date` |

Paths (after `https://platform.workmagic.io/accounts/{tenantId}`): `/analytics/channel/ads`, `/analytics/channel/all`. For a saved view, pass `viewId` and `dateRange` only; `model`, `attributionWindow` and `dateType` would override the view's values. Comparison isn't a link parameter; it's in the view.

## Rules to keep

- Every view uses the daily model chosen in Trust. Never build views in another model to make numbers look closer to the old tool.
- Don't add a naming dimension before its rule shows in reports.
- Time range goes in the link, not the view. The link opens the view by its id.
- Nothing is created before the user picks it.
- Business language in chat: metric and dimension names as in the dashboard, no keys or parameter names.
