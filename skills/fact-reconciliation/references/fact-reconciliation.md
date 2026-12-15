# Fact reconciliation

## What it does

Confirm that WorkMagic's model-independent numbers — orders, sales, spend per platform — match the client's own sources. Only after the client confirms the numbers, confirm the order filter and the spend filter.

Coverage is **every measurement-ready sales platform and every measurement-ready ad platform**, reconciled **one platform at a time**. A tenant total is never a substitute for per-platform lines.

Order is fixed: **facts → filters → (models, in choose-model.md)**. Never explain attribution model differences while a fact line is unresolved.

## Inputs

| Input | Source |
| --- | --- |
| tenant_id, client type | Work item / progress record |
| Ready sales platforms and ad platforms | `measurement-readiness`, every round |
| Tenant timezone, tenant currency | Account data (timezone = main store IANA timezone → profile.timeZone → America/New_York) |
| Amazon Vendor tenant or not | integration-list |
| Previous reconciliation log | Account records |
| Optional upload | Shopify order export, Seller Central report, Ads Manager / Google Ads report |

## Step 1 — Pull the fact numbers

Tool: `database-query-run`. Always query the `_latest` views and always filter on `tenant_id` and a date range.

### Scope: every ready platform, one by one

- Take the list of measurement-ready sales platforms (Shopify, Amazon, TikTok Shop, …) and ad platforms (Meta, Google, TikTok, …) from `measurement-readiness`, re-checked every round.
- Pull and show numbers for **each** of them. Don't drop a platform because its spend or sales are small.
- Group every query by platform (`sales_platform` / `ads_platform`) and keep each platform as its own set of lines. Don't show only a cross-platform total.
- Platforms that aren't ready yet: leave them off the card, list them under "Not ready yet — we'll check these when they're ready", and reconcile them in the round after they become ready.

### Base tables

| Use | Table | Grain | Notes |
| --- | --- | --- | --- |
| Orders / sales | `ads_view_overview_sales_and_profit_latest` | tenant × day × sales platform × sales_channel | Same source as Overview › Store sales. Filter `data_slice = 'base_raw'`; Amazon Vendor tenants use `data_slice in ('base_raw','amazon_vendor')` |
| Spend per platform | `dws_view_ad_level_metrics_agg_platform_daily_latest` | tenant × day × ad platform | Same source as the Ads page spend. Cheapest per-tenant query |
| Spend drill-down (account / campaign) | `dwd_view_analytics_ads_ad_level_metrics_latest` | ad × day | Diagnosis only. Must include `tenant_id` and `stat_date` conditions. Here `ad_spend` is in the **ad account's own currency** (`account_base_settings.currency`); × `exchange_rate` gives the store currency. Amazon Ads, AppLovin and other platforms, and imported data, are stored in USD |
| Excluded orders | `dwm_portrait_order_trash_latest` | order | Orders removed by the order filter — for the order filter card |
| Kept orders by source | `dwd_view_portrait_order_full_latest` | order | Orders kept, by order source — for the order filter card |
| Subscription initial / recurring | `ads_view_overview_sales_and_profit_latest` (`initial_subscription_orders`, `recurring_subscription_orders`) | tenant × day × sales platform × sales_channel | For Rule 2 on the order filter card. Counts only orders that count today — for excluded orders, compute the split from the excluded orders table |

Do **not** use `ad_spend` from the Overview table for spend: it's a tenant total and can't be split by platform.

### Fields

| Metric | Field | Definition | Default on the card |
| --- | --- | --- | --- |
| Orders | `total_orders` | Every order not excluded by a filter — includes cancelled, test and $0 orders (these can't be told apart today) | Yes — same as the Overview Orders card |
| Orders (valid) | `net_orders` | Orders with amount > 0 after refunds | Only if the client counts valid orders only |
| Sales | `total_sales` | Shopify total_price: incl. tax and shipping, net of discounts, **not** net of refunds | Yes |
| Sales (net) | `order_net_sales` | Net of refunds and order edits, attributed to the order date | Only if the client asks for net sales |
| Order date | `event_date` | Order time converted to the tenant timezone. Amazon and TikTok are cut by the same timezone | — |
| Spend | `ad_spend` (date column `stat_date`) | Date = ad account timezone. Amount = converted to the store currency at the latest rate (snapshotted at refresh), not the daily rate | Yes |

Amazon: `total_orders` excludes Pending and Canceled; those are in `amazon_pending_orders` / `amazon_canceled_orders`. Show them as a note on the Amazon line, so the client can add them back if Seller Central counts them.

### Queries

Monthly (replace `date_format(...)` with `event_date` / `stat_date` for the daily view):

```sql
-- Orders / sales
select date_format(event_date,'%Y-%m') mon, sales_platform,
       sum(total_orders) orders, sum(net_orders) net_orders,
       round(sum(total_sales)) total_sales, round(sum(order_net_sales)) net_sales
from ads_view_overview_sales_and_profit_latest
where tenant_id = ? and data_slice = 'base_raw'
  and event_date between ? and ?
group by 1, 2;

-- Spend per platform
select date_format(stat_date,'%Y-%m') mon, ads_platform, round(sum(ad_spend)) spend
from dws_view_ad_level_metrics_agg_platform_daily_latest
where tenant_id = ? and stat_date between ? and ?
group by 1, 2;
```

### Windows

- **Last 3 full months by month** — these are the lines the user confirms.
- **Last 7 full days by day** — for reference only: shown, not confirmed, no tolerance check.
- Skip the last 1–2 days (sync delay).
- Orders are kept for 750 days. Never reconcile further back than about two years.
- A platform that became ready later: same windows, that platform only.

### Sanity checks before showing anything

Run these on the pulled numbers. If one fires, show the line with a note instead of silently presenting it.

| Check | Why | What to do |
| --- | --- | --- |
| A partial month already exceeds a full prior month (e.g. Amazon orders) | Could be a real peak (Prime Day, BFCM) — or the known bug where Amazon reports were written twice per account, doubling orders | Flag the line: "higher than last month — please check against Seller Central first" |
| An ad platform the client didn't list (e.g. a custom channel such as CTV) | Client-defined custom channel | Show on its own line, labelled as a custom channel |
| Spend marked Unintegrated | Manually entered custom cost, not synced | Show separately; there's no ad platform to check it against |

## Step 2 — Show the fact numbers card

One line per metric × platform × period. Each line says:

1. The number
2. What it includes, in business language (e.g. "includes tax and shipping, before refunds; includes cancelled and test orders")
3. Date and currency basis (e.g. "by order date in America/New_York"; "ad account timezone, converted to the store currency at the latest rate (snapshotted at refresh)")
4. **Where to check it**

| Metric | Where the client checks it | How to compare |
| --- | --- | --- |
| Shopify orders | Shopify Admin › Orders list | Filter by created date, store timezone |
| Shopify sales | Sum of order Total in the Shopify Admin order list / order export | **Not** Shopify Analytics › Total sales — that books refunds on the refund date |
| Amazon orders / sales | Seller Central reports | US Seller Central uses PST — day totals may shift by one day |
| TikTok Shop orders / sales | TikTok Shop Seller Center | Sample orders are excluded on our side |
| Meta / Google / TikTok / other spend | Ads Manager, Google Ads, etc. | Same ad account timezone. If the account's currency differs from the store currency, compare in the account's currency using the original-currency spend (spend drill-down table), so there's no FX gap. Amazon Ads, AppLovin and imported data are in USD |

**Orders by payment status.** Clients count "valid orders" differently, so the orders line shows the count broken down by Shopify's payment status (e.g. paid, partially refunded, refunded, pending), with WorkMagic's total on top. Cancelled and test orders aren't flagged in the data, so they can't be split out — say so; they're included in the total. The client adds up the statuses they count and compares that. Pick the default from what they say they count, if they say; record their definition in the reconciliation log.

Group the card by platform: one section per ready sales platform and per ready ad platform, each with its own monthly lines, its daily reference table and its own "where to check".

The user ticks ✓ / ✗ per monthly line, or uploads an export. Daily lines aren't ticked.

- A platform is reconciled only when every one of its monthly lines is ✓ or within tolerance. A ✓ on one platform never carries over to another.
- Fact reconciliation is complete only when **every** ready platform is reconciled. If the user wants to move on with a platform still open, record it as pending in the progress record and come back to it.

- **Upload**: compute the gap per line and show it as a number ("orders 2.0% off in August"). Still let the user tick — never tick for them.
- **Tolerance: 2%** for every metric (orders, sales, spend), per monthly line. Within 2%: report the gap and say it's within tolerance. Above 2%: report the gap and diagnose (Step 3). Never say "matched" — report the gap either way.

## Step 3 — Diagnose ✗ lines

Check these three, in this order, and show the size of each:

1. **TikTok orders excluded.** Shopify orders tagged `tiktokorderid` (TikTok Shop orders synced into Shopify) are always excluded, so they aren't counted twice. The client's Shopify list still includes them.
2. **Sales definition differences.** WorkMagic's sales include tax and shipping, net of discounts, before refunds. The client's number may exclude tax or shipping, or be net of refunds.
3. **Refund booking date** (when comparing sales net of refunds). WorkMagic books a refund on the order's created date; many clients (and Shopify Analytics) book it on the refund date. A refund on 1/5/2026 for an order placed on 1/1/2026 lowers WorkMagic's 1/1 and the client's 1/5. Shows up as day-level gaps that mostly cancel out over a month.

If a cause explains the gap, say which one and by how much, then ask the user to re-check the line. If nothing explains it, log it as disputed and follow references/edge-cases.md (disputed numbers).

## Step 4 — Confirm the two filters (only after the numbers match)

| | Where it's set | What it affects | When it takes effect |
| --- | --- | --- | --- |
| **Order filter** | Order filter settings (Shopify: app / tag / source / shipping country; TikTok Shop: sample orders, country; Amazon: fulfillment channel, B2B, replacement, country) | Excluded orders disappear from every downstream view | New orders: immediately. Historical orders: after the weekly full refresh, up to ~7 days |
| **Spend filter** (Campaign filter) | Campaign filter settings, per ad platform, include / exclude by campaign or adset name | Spend of filtered campaigns disappears from every downstream view. **Synced ad platforms only — imported ad data is not filtered (not supported)** | Refreshed about hourly. Spend is recalculated for the full history; attributed orders only for the last 30 days |

**Order filter card** (card 4a, Section 1): for each sales platform, every value of each filter dimension — shipping country first, then order app — with its orders over the 3-month window, counting kept and excluded orders together (kept orders table + excluded orders table). Every value defaults to Keep; the user picks Exclude for any that don't belong. Don't present the current rules as the starting point. Flag a subscription app on its row whether it's kept or excluded today: excluding it removes its orders from WorkMagic, while an old tool still credits them (renewals included) to ads, so a later comparison in the third-party-reconciliation skill would start from different orders. List the hard-coded exclusions that apply to this tenant (Shopify: orders tagged `TikTokOrderID`; Amazon: Pending and Canceled, from `amazon_pending_orders` / `amazon_canceled_orders`) as always excluded, with no choice.

Dimensions per sales platform (rows: references/cards.md, 4a):

| Platform | Dimensions, in card order | Where the counts come from | Save with |
|-|-|-|-|
| Shopify | Shipping country · order app (+ Section 2, subscription rules) | Kept orders table + excluded orders table, cut by order date in the tenant timezone | `order-filter-settings-set`, `order-filter-subscription-set` |
| Amazon | Marketplace · fulfillment channel · B2B · replacement | Marketplace: `sales_channel` on the orders / sales table. Fulfillment channel, B2B, replacement: not queryable today — show the "Can't be counted here" line. Vendor data has no order-level rows | No tool — record as pending; the user sets it in WorkMagic Settings |
| TikTok Shop | Sample orders · shipping country | Kept orders table + excluded orders table | `order-filter-settings-set` with `salesPlatform: tiktok` (`excludeSamples`, `shippingCountryFilter`) |

Every ready sales platform gets its card 4a, including one whose filter can't be saved from this session: show it, take the user's choices, record them as pending with where to set them, and never call them saved.

- `order-filter-sources-list` returns all-time counts — use it for the list of values, not for the window counts.
- Cut the window by order date in the tenant timezone; the order-level create time is stored in UTC.
- A value that is excluded today and defaults to Keep is a change: before saving, list every row whose choice differs from today's filter, with its orders, in the save confirmation.

On the same card (Section 2, **subscription order definition**), confirm two field-based rules. Subscription orders are counted as orders, not filtered — the rules only label them, so later comparisons can split them out.

- **Rule 1 · subscription orders** — conditions on order tag and / or order app (`contains any of …`), and how they combine. Show the orders it matches. If it matches nothing but a near value would (e.g. app "Subscribfy" vs condition "subscribe"), show the condition that would work and what it matches.
- **Rule 2 · split initial vs recurring subscription** (optional) — which side carries a marker (initial or recurring) and the condition on that side; the other side is everything else Rule 1 matches. Without a condition, the split is worked out from each customer's order sequence. The user can confirm, edit, or mark it not needed.

Propose Rule 2 from the data — tags or sources that split the subscription app's orders cleanly — for the user to confirm. Known patterns:

| Subscription app | Rule 2 · recurring side |
|-|-|
| Skio | Order source is `subscription_contract_checkout_one` |
| Recharge | Order tag contains `Subscription Recurring Order` |
| Subscribfy | Order tag contains `Plus-Recharge` (tags vary by store, so confirm per tenant) |
| Other / none | Propose from tags if they split cleanly; otherwise leave it to the order sequence, or record "not needed" |

Show the initial / recurring split over the 3-month window, and the recurring share of orders, so the user can sanity-check it. Rule 2 is only shown when Rule 1 matches orders that count.

**Spend filter card** (card 4b): one row per measurement-ready ad platform that supports the campaign filter, with its campaigns and spend over the window and the rule in effect, if any. Every platform defaults to "all count" — no click needed.

- Rules are written the way the product stores them: by campaign name, Inclusion rules (keep campaigns that match) AND Exclusion rules (remove campaigns that match), each "contains any of" / "doesn't contain any of" plain-text values, case-insensitive. Never filter by campaign ID or a ticked list of campaigns.
- Before saving, show what the rule leaves out — campaigns and spend over the window — from the campaign list (`database-query-run`).
- Candidates: campaigns whose names (and, if unsure, ad set names) point to countries or products the store doesn't sell. Name them on the platform's row and prefill the exclusion value; don't change the default. Suggest keeping spend that belongs to a sales channel in the account. Moving spend to another store is only offered when the organization has one.
- Platforms that aren't ready aren't on the card; they get it when they become ready.

Imported ad data is not covered by the spend filter. If the client has imported ad data, say so on the card, and don't propose filters for it — any campaign the client wants excluded there has to be removed from the import itself.

After a change, tell the user when it will show — in the save confirmation, not on the card (orders: new ones now, history within ~7 days; spend: to confirm — the `campaign-filter-*` tools say up to 8 hours and the past 60 days) — and re-run the affected fact lines after that.

Tools: order filter — `order-filter-settings-get` / `-set`, `order-filter-sources-list`, `order-filter-subscription-set` (Rule 1 as `tagRule` / `appRule` + `composer`; Rule 2 as `taggedSide` + `taggedSideRule`, or `taggedSide: null` for order sequence); spend filter — `campaign-filter-list`, `campaign-filter-create-or-update`, `campaign-filter-delete`. Read first; write only after the user confirms the card.

## Outputs

1. Fact numbers card (Step 2)
2. Order filter card and spend filter card (Step 4)
3. Reconciliation log entry in the account records, **per platform**: date, windows, lines with numbers, user ✓ / ✗ per line, gaps and causes found, status (reconciled / pending / disputed / not ready yet); plus the client's definition of a valid order (which statuses they count), filters confirmed or pending, and the subscription order definition: Rule 1 and Rule 2 (or "not needed") — read by the third-party-reconciliation skill

## Rules to keep

- Facts before filters, filters before models.
- Every measurement-ready sales platform and ad platform is reconciled, each on its own. No platform skipped, no cross-platform totals instead.
- Report gaps as numbers. Tolerance is 2% per monthly line; daily lines are reference only.
- Never tick a line for the user.
- Every line states what's included and where to check it.
- No table or field names in chat — they're for queries only.
