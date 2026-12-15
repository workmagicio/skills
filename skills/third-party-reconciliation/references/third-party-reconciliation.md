# Third-party reconciliation

## Purpose

Explain why the old tool's numbers differ from WorkMagic, step by step and with numbers, so the client can pick a daily model with confidence. This file owns the whole comparison for clients coming from a third-party MTA or GA: which WorkMagic model is closest, the comparison itself and the explanation. The model choice itself happens back in the choose-model skill Step 6.

Two paths, decided by how granular the old-tool data is. First ask the user once, explicitly, for old-tool data of the same period: connect the old tool's MCP (preferred — available for Triple Whale), share an order-level export, or share channel-level numbers (a screenshot or pasted in). Order-level data (the MCP, an order export) → Path A: reconcile against it order by order. Channel-level numbers → Path B: it works on WorkMagic data, anchored to the client's own channel numbers. Both end the same way: the numbers side by side, every gap explained with a number. No numbers at all (Not now) → Path B without a bridge: WorkMagic's number in the closest model and what to expect from the old tool (card 6b).

## When it runs

- Entered from the choose-model skill when Step 1 finds the client looks at a third-party MTA (Northbeam, Triple Whale, …) or GA / Amplitude / Converge, after Step 2 (numbers and period pinned) and Step 3 (default model picked). Not by a user question.
- Re-entered only if the user later raises an old-tool comparison on their own (e.g. quotes "$3 ROAS in Triple Whale").

## Inputs

- **Old tool**: confirmed in the choose-model skill Step 1 (from the account overview in the account records, inferred from pixel landing-page parameters and confirmed with the user).
- **The 1–2 numbers and their period**: pinned in choose-model Step 2. Only DTC numbers are compared here: old tools don't attribute Amazon or other marketplaces. If a pinned number is a marketplace one, don't compare it here — say it's something only WorkMagic attributes, or compare it with the ad platform's own number (e.g. Amazon Ads) as in the platform-reported branch of choose-model.
- **Old-tool settings**: model, attribution window, view-through, date basis (touch date or order date) and revenue definition. Ask for the data first (connect the MCP · order export · the channel's numbers · not now). Take the settings and the pinned number from what the MCP or export shows, and ask only for what's missing — settings, then the number — one question per message (card 5 in references/cards.md). Unknown stays unknown — never guess.
- **Channel-level numbers** (screenshot or pasted in): for each pinned channel, spend and attributed revenue as well as the metric (ROAS, or CAC with spend and orders), plus model, window and date range. Spend is required: without it a data gap can't be told from a model gap, so if it's missing, ask for it once before building the comparison. If they still can't share it, carry on: skip the spend check and mark card 6 "Spend not confirmed". Only the pinned channels are needed; the whole channel table is optional (it helps check totals). Request wording: card 5 in references/cards.md.
- **WorkMagic side to compare**: the client hasn't chosen a daily model yet. Parity uses the closest model to their old model from the mapping below ("Closest WorkMagic model" column); the default recommended model from choose-model Step 3 (iDDA / DDA / Last Paid Click) comes in only after parity (Show the comparison, stage 2). Use the same window and date basis as the old tool, as far as WorkMagic supports them (Settings to align), and state them, so only the model differs. Where WorkMagic can't match (e.g. a lifetime or 60/90-day window → 30 days), the remaining gap is the window bridge step.
- **Subscription app (Skio, Recharge…) and its renewal-order rule**: confirmed with the user in the fact-reconciliation skill; read from the reconciliation log in the account records. If the log says renewals can't be told apart, the renewal split (Path A step 2, Path B step 1) can't run — say so and explain renewals qualitatively.

Before using the closest model, run the checks in choose-model Step 3 (has data on this tenant, exists in both dashboard and goal model lists).

## Path A — with old-tool data

Use whenever the user can give old-tool data. Data access, in order of preference:

| Source | Use | Notes |
|-|-|-|
| Old tool's MCP connected in the account (e.g. Triple Whale) | Order level or aggregates; also the settings (model, window, date basis) and the pinned number itself | **Preferred.** Triple Whale's MCP is available. Check the connection first: when it's already connected in Justin, don't ask for data or offer to connect — read from it. When it isn't, offer to connect it in Justin (the user connects with their own Triple Whale login). Read-only queries only. Aggregate in SQL (row caps apply, e.g. 500 rows per call) or sample one day for order-level checks. Never create or change anything in the old tool or in the team |
| Export | Order-level is best: order number (as in the sales platform), order date, amount, the channels the model credited, and a subscription / renewal marker if they have one. A platform × campaign summary is channel-level data: Path B | — |

Steps:

1. **Reconcile the order universe first.** Match by order number: in both / only in the old tool / only in WorkMagic, with the reason for each group (date window or timezone edge, marketplace orders synced into Shopify, drafts, orders the order filter excludes). Compare channels only on orders both sides have.
2. **Split renewals out**, as in Path B.
3. **Pin down what the old model actually does from the data**, not from its help docs: find the WorkMagic rule that reproduces it at order level (e.g. Northbeam Last Non-Direct agreed with WorkMagic last click by rule on 39,929 of 39,929 orders). This only explains the gap — it doesn't pick the closest model (that comes from the mapping below) and never changes the client's settings.
4. **Side by side per channel**: old tool vs WorkMagic, with the SQL templates below (T1 + T2). Also compute the order-level agreement rate (share of orders credited to the same channel, from T3) and record it in the account records as the baseline for re-runs; don't show it to the user until DS defines it for multi-touch models.
5. **Put every mismatched order into one reason**, checked in a fixed order: our-side issues (Gap diagnosis below) → old-tool methodology (renewals tied to past touches, session merging, lifetime window, multi-touch double counting) → collection limits (no pixel touch, cross-device identity) → naming-only differences. Report the count and share per reason.
6. **Where an our-side issue explains a group of orders, simulate the fix** and show how far agreement moves (e.g. 45.5% → 77% on one account after removing survey touches and adding landing-page fallback). Hand the issue to the team; never re-tune the client's settings to close the gap.
7. **Show the comparison** (below): the order match (step 1) as one line before the bridge, and the reasons from step 5 that aren't already bridge steps under Other differences. The old tool's methodology reasons are the recurring subscription, window and double-counting steps themselves.

### SQL templates (Path A)

Use these two queries for the channel-level part of Path A. **Don't write new SQL for it: copy the template, replace only the `{placeholders}`, and run it.** Each one is a single aggregate query and should return in seconds; if it's slow, check the filters before changing anything else. T1 and T2 give the channel-level bridge; T3 breaks the remaining gap down by reason on a sample of orders (steps 4–5).

**Placeholders**

| Placeholder | Value | Example |
|-|-|-|
| `{start}` / `{end_exclusive}` | The pinned period (choose-model Step 2). The end date is exclusive in both queries | `2026-10-01` / `2026-11-01` |
| `{tenant_id}` | This tenant | `12345` |
| `{tw_model}` | The old-tool model as read from the MCP (Inputs): `Triple Attribution`, `Linear Paid`, `Linear All`, `First Click`, `Last Click`. `pixel_orders_table` holds the lifetime window only, so the window is fixed in the query | `Triple Attribution` |
| `{tw_channels}` / `{wm_platforms}` | The pinned channels, mapped with the table below | `'facebook-ads', 'google-ads'` / `'Meta', 'Google'` |
| `{wm_model}` | The closest WorkMagic model from the mapping below, as its `attr_model_name` value: `any_click`, `last_click`, `last_paid_click`, `first_click`, `data_driven`, `incrementality_adjusted` | `any_click` |

**Channel names**

| Triple Whale `channel` | WorkMagic `ads_platform` |
|-|-|
| `facebook-ads` | `Meta` |
| `google-ads` | `Google` |
| `tiktok-ads` | `TikTok` |

A channel not in this table: read Triple Whale's channel values first (`SELECT DISTINCT channel …` for the period) and confirm the match with the user. Don't guess.

**T1 — Triple Whale: the channel's credit, split by bridge step** (Triple Whale MCP, read-only)

```sql
SELECT
  channel,
  multiIf(
    is_subscription_order = 1 AND is_first_order_in_subscription = 0, '1_recurring_sub',
    toDate(event_date) - toDate(click_date) > 30,                     '2_click_over_30d',
                                                                      '3_within_30d') AS bucket,
  sum(orders_quantity)          AS orders,
  round(sum(order_revenue), 2)  AS tw_credited_revenue
FROM pixel_orders_table
WHERE event_date >= '{start}' AND event_date < '{end_exclusive}'
  AND model = '{tw_model}'
  AND attribution_window = 'lifetime'
  AND platform = 'shopify'
  AND channel IN ({tw_channels})
GROUP BY channel, bucket
ORDER BY channel, bucket
```

- Buckets map to bridge steps: `1_recurring_sub` → Recurring subscription orders, old tool's credit removed (Measured). `2_click_over_30d` → Window (Measured, replaces the Window estimate). `3_within_30d` → what's left to compare with WorkMagic.
- The three buckets add up to the old tool's number for the channel. Check that against the pinned number before going on. More than 2% apart → the revenue definition or a filter doesn't match the old tool's report: ask the user which revenue definition their report uses.
- `order_revenue` and `orders_quantity` are Triple Whale's own per-row credit: the full order under Triple Attribution and single-touch models (one row per order per channel), the touchpoint's share under Linear models. Never use `count()` for orders. `order_revenue` = gross product sales − discounts + shipping + taxes + fees + additional revenue (Triple Whale's Pixel Conversion Value). If the client's report uses another revenue definition, change only that expression.
- Verified on one account (Oct 2026, Triple Attribution, Meta and Google): the three buckets added up to Triple Whale's `pixel-attribution` Pixel Conversion Value to the cent, and orders to its purchases.

**T2 — WorkMagic: the same channels in the closest model** (`database-query-run`)

```sql
SELECT ads_platform,
       SUM(ad_spend)                          AS ad_spend,
       SUM(attr_shopify_sales)                AS attr_shopify_sales,
       SUM(attr_recurring_subscription_sales) AS attr_recurring_subscription_sales
FROM dws_view_copilot_attr_channel_level_daily_latest
WHERE tenant_id = {tenant_id}
  AND src_channel = 'ads'
  AND attr_model_name = '{wm_model}'
  AND ads_platform IN ({wm_platforms})
  AND event_date >= '{start}' AND event_date < '{end_exclusive}'
GROUP BY ads_platform
```

- 30-day window: no window filter (it's the default). 7-day or 1-day: add `AND attribution_window_days < 7` (or `< 1`). Never write `datediff()`.
- `attr_recurring_subscription_sales` → Recurring subscription orders, WorkMagic's credit added (Measured). `attr_shopify_sales − attr_recurring_subscription_sales` is WorkMagic's credit without recurring subscription orders. Same rule as T1's `1_recurring_sub` bucket: every subscription order after the first one.
- **Never use `attr_returning_subscription_*` for renewals.** It is subscription orders from returning customers, so it also holds a returning customer's first subscription order (one account, Oct 2026, Any Click: Meta 55K returning vs 36K recurring).
- `ad_spend` is the spend check (Path B, before step 1).

**Reading the two together**: the old tool's number → minus `1_recurring_sub` → minus `2_click_over_30d` → `3_within_30d`, set against WorkMagic's credit without recurring subscription orders (the difference is the remaining gap, Residual) → plus WorkMagic's recurring credit → WorkMagic's number.

**T3 — Breaking down the remaining gap order by order, on a sample**

The two tools can't be joined in one query, so T3 carries order IDs from one side to the other and classifies them with the sandbox (`bt-sandbox-execute`). Run it per pinned channel, after T1 and T2. Don't try to match every order (one month of one channel can be 20K+ orders): sample, measure the shares, and apply them to the remaining gap. Label the result **Measured on a sample (N orders)**.

Direction 1 — the old tool credits the channel, WorkMagic doesn't:

1. **Sample from the old tool** (Triple Whale MCP). `click_date` can't be used in `WHERE`: bucket in a subquery, as in T1. `cityHash64` gives a random sample spread over the whole period:

```sql
SELECT count() AS n, arrayStringConcat(groupArray(order_id), ',') AS ids
FROM (
  SELECT order_id FROM (
    SELECT order_id,
      multiIf(is_subscription_order = 1 AND is_first_order_in_subscription = 0, '1_recurring_sub',
              toDate(event_date) - toDate(click_date) > 30, '2_click_over_30d',
              '3_within_30d') AS bucket
    FROM pixel_orders_table
    WHERE event_date >= '{start}' AND event_date < '{end_exclusive}'
      AND model = '{tw_model}' AND attribution_window = 'lifetime'
      AND platform = 'shopify' AND channel = '{tw_channel}')
  WHERE bucket = '3_within_30d'
  ORDER BY cityHash64(order_id) LIMIT 200)
```

2. **Look the same orders up in WorkMagic** (`database-query-run`, order-level cube). Order IDs are the same Shopify order IDs on both sides. Paste the IDs from step 1 as a quoted list; widen the date range by a day on each side for timezone edges:

```sql
SELECT order_id, src_channel, src_source, SUM(order_row_count) AS n
FROM ads_view_analytics_attribution_order_latest
WHERE tenant_id = {tenant_id}
  AND event_date >= '{start_minus_1}' AND event_date <= '{end_inclusive_plus_1}'
  AND (attr_model_array = '[{bit}]' OR attr_model_array LIKE '[{bit},%'
       OR attr_model_array LIKE '%,{bit},%' OR attr_model_array LIKE '%,{bit}]')
  AND order_id IN ({ids_quoted})
GROUP BY order_id, src_channel, src_source
ORDER BY order_id
```

   This cube has no model-name column: `{bit}` is the model's number — `1` Last Click, `2` First Click, `3` Last Paid Click, `21` Any Click, `31` DDA, `32` iDDA. Use the four-way pattern above, not `LIKE '%{bit}%'` (`'%3%'` would also match 23, 31, 32). No subqueries, `NOT IN (SELECT …)` or `HAVING` in Cube: do the classification in step 3.

3. **Classify each sampled order in the sandbox**, first match wins (`{wm_source}` from the channel table: Meta → `meta`, Google → `google`, TikTok → `tiktok`):

| Order in step 2 | Reason | Gap diagnosis row |
|-|-|-|
| Has a row with `src_source = '{wm_source}'` | Agree — not part of the gap | — |
| Not returned at all | Order universe: timezone edge, order filter, marketplace order | Step 1 reasons |
| Has a `shopify_app` source | App funnel took the order | App funnel credited as a Shopify app |
| Only `direct/*` and/or `3rd_party/post-purchase survey` | No pixel touch before the order | Orders with no pixel touch before the order |
| Other touches, not this channel | WorkMagic didn't capture this channel's click | Click capture |

   Under a single-touch model (Last Click), also count orders whose credited source is `post-purchase survey` → Post-purchase survey touch wins click models.

4. **Size it**: each reason's share of the sample × the old tool's orders (or revenue) in `3_within_30d` for the channel. Show the shares under Other differences on card 6, one row per reason; Agree is the order-level agreement rate (account records, not shown to the user — step 4 of Path A).

Direction 2 — WorkMagic credits the channel, the old tool doesn't: the same steps the other way round. Sample in step 2's cube with `src_source = '{wm_source}'` (Cube has no random function: take up to 70 orders on each of three days spread over the period, `ORDER BY order_id LIMIT 70`), then look the IDs up in `pixel_orders_table` with `order_id IN (…)` and the same model. Triple Whale runs ClickHouse, so the classification can stay in SQL there (`groupArray(channel)` per order).

Example (one account, Meta, Any Click vs Triple Attribution, 200 orders from one day, direction 1): 138 agree (69%); 23 app funnel, 18 no pixel touch, 21 other touches only.

## Path B — channel-level numbers or no old-tool data

**Before step 1 — spend** (when the client shared channel numbers): compare their spend for each pinned channel with WorkMagic's for the same period. More than 2% apart → a data issue, not a model difference: back to the fact-reconciliation skill for that platform, no card 6. Within 2% → their number is the top of the bridge, and question 5 of card 5 isn't asked.

1. **Split renewals out first.** Renewal orders are auto-charges with no browsing before them. Old tools tie them back to past touches; WorkMagic credits them to the subscription app. Never compare channel numbers with renewals mixed in. This applies whenever the client has subscription orders — a subscription app among the order apps, or `subscription_contract` order sources, kept or excluded — not only when WorkMagic's subscription order count is above 0. Two cases, by whether WorkMagic counts the subscription orders (order filter, card 4a):
   - **Counted:** the gap comes from attribution logic only. One step, *Recurring subscription orders*: the old tool credits each recurring order to the channel behind the customer's initial order; WorkMagic credits it mostly to the subscription app. Old tool's credit removed (Estimated), by the **first-order method**: replay the old tool's rule on WorkMagic data — recurring orders' revenue in the period × the channel's share of credit on first subscription orders in the closest WorkMagic model, over a 12-month lookback (this month's renewals mostly come from customers who subscribed earlier). On the channel-level view: `attr_initial_subscription_sales` by channel for the share, `attr_recurring_subscription_sales` for the recurring revenue (not `attr_new_subscription_sales` / `attr_returning_subscription_sales`: those split by new vs returning customer, not by first vs later order in the subscription). It doesn't depend on the old tool's revenue and doesn't assume credit is spread evenly across orders. No first-order data → the order-share method: the old tool's attributed revenue for the channel × recurring orders' share of DTC orders. WorkMagic's credit added: measured.
   - **Excluded** (the client keeps the exclusion on card 4a): WorkMagic has none of these orders, initial or recurring, so the whole gap from them is the exclusion. One step, *Subscription orders WorkMagic doesn't count*: the old tool's credit from all excluded subscription orders ≈ the old tool's attributed revenue for the channel × the excluded subscription orders' share of DTC orders in the period (Estimated). No separate recurring step: there's nothing in WorkMagic to compare the old tool's recurring credit with. When WorkMagic still counts the first subscription orders (only recurring ones are excluded), use the first-order method: the excluded orders' revenue in the period (excluded orders table) × the channel's share of credit on first subscription orders. When the first orders are excluded too, the order-share method: the old tool's attributed revenue for the channel × the excluded orders' share of DTC orders.
   - **Shares:** counted case, recurring orders from Rule 2's split over the period; excluded case, all orders from the excluded subscription source over the period (excluded orders table). Kept and excluded orders both go in the denominator. Not available for the period → `order-filter-sources-list`, which is all-time — say so on the card ("N%, all-time").
   - **Subscription-heavy clients** (only when the order-share method is used — first-order data isn't available, e.g. the first orders are excluded too): when subscription orders are more than 20% of DTC orders, the order-share estimate isn't reliable — the old tool's credit for a channel isn't spread evenly across orders (ad credit sits mostly on first orders), so the step can overshoot and leave a large opposite remaining gap. Show card 6b instead of card 6: their number next to WorkMagic's, each step with its direction and size, no remaining gap. Don't ask for data again — card 5 question 3 already asked once; card 6b's footer offers the export for a full comparison.
2. **Bridge the gap** from the old tool's number to the WorkMagic number, one step at a time (table below). Label every step Measured / Estimated / Residual.
**No numbers (Not now).** No bridge. Settings from card 5 question 4 pick the closest model; model Not sure → show the closest model for each likely old-tool model (Triple Whale: Any Click for Triple Attribution, DDA for Clicks & Deterministic Views). Then size what WorkMagic data can size on its own — subscription shares of orders (step 1, Shares), the window range (Window estimate) — and give double counting a direction only. No residual and no gap diagnosis on the card. Shown as card 6b in references/cards.md.

3. **Optional — old-tool-style last click on first purchases.** If the user's old model is a last-click type, recompute it on WorkMagic journeys with that tool's rules (table below) and show it next to the closest WorkMagic model. Don't do this for multi-touch lifetime models.
**Window estimate** (bridge step 3, when the old tool's window is longer than 30 days). WorkMagic sees touches up to 30 days before the order; extend the curve beyond that:
   1. In the closest WorkMagic model, take the channel's attributed revenue for the period by touch age, days 0–30 (`attribution_window_days`), on orders WorkMagic counts. Subscription orders are already in their own steps; don't count them again here.
   2. Average it per day for each week of touch age (days 8–14, 15–21, 22–28, 29–30) and take the week-over-week decay ratio r from the later weeks.
   3. Extend that decay past day 30: revenue beyond 30 days ≈ (daily average of the last week × 7) × r ÷ (1 − r), with the last week scaled to a full week. Use r as measured for the low end and a slower decay (r + 0.1, capped at 0.9) for the high end. For a 60 / 90-day window, sum the weeks only up to that day.
   4. Divide by the channel's spend to get the step in the pinned metric, and show it as a range. On the bridge it comes off the old tool's number: "~−a to −b". Label Estimated.
   - Limits: this tends to underestimate — long-consideration buyers aren't a straight continuation of the 30-day curve, and on a pilot tenant about 30% of first-purchase touches were older than 30 days (calibration only, never quote it). The old tool's "lifetime" is itself bounded by its data history, cookies and cross-device matching. Path A with touch dates in the data: measure it instead.
   - Example (pilot client, Google, Any Click, Oct 2026): daily averages ~$1,280 / ~$920 / ~$720 / ~$550 for days 8–14 / 15–21 / 22–28 / 29–30, r ≈ 0.75 → ~$15K beyond 30 days (~$25K at r 0.85) on $50K spend → the bridge step is ~−0.3 to −0.5 ROAS.
4. **Check where the gap comes from** (Gap diagnosis and action plan below). Anything that fires gets a size, a fix and an owner, and is shown under Possible reasons on card 6 — each in its own units, not added up.
5. **Show the comparison** (below).

| Bridge step | What changes | How to explain without old-tool data |
|-|-|-|
| 1. Double counting | Multi-touch models that don't split credit (e.g. Triple Whale Triple Attribution) give every channel in the journey the full order | Qualitative: on a verified account the same order was counted ~3× (2.4× first purchases, 3.3× renewals) |
| 2a. Excluded subscription orders | Only when the order filter excludes a subscription source: the old tool counts subscription orders, initial and recurring, that WorkMagic doesn't. Replaces 2b | Estimated, from their share of orders (step 1) |
| 2b. Renewals | Only when WorkMagic counts subscription orders. Old tool credits renewals to past touches; WorkMagic credits the subscription app | Estimated on WorkMagic data with the first-order method (step 1). Say their channel credit comes almost entirely from touches older than 30 days |
| 3. Window | Lifetime / 60 / 90 days vs WorkMagic's maximum of 30 | Estimated, as a range, by extending WorkMagic's touch-age curve past 30 days (Window estimate below) |
| 4. Remaining gap | Between their model and the closest WorkMagic model: touches only one side sees, identity matching, session rules | Residual. Use the old-tool-style last click (step 3) as the bridge where possible |

| Old tool / model | Rules to apply on WorkMagic journeys | Verified fit |
|-|-|-|
| Triple Whale Last Click | Drop post-purchase survey touches and any touch after the order; keep WorkMagic's direct demotion; for orders with no pixel touch before the order, fall back to landing-page parameters | One account, first purchases: gap 0.456 → 0.037 |
| Northbeam Last Non-Direct Touch (Cash) | No IP matching; meta network visits with fbclid count as Facebook; landing-page fallback; merge touches within 30 minutes into one session | One account, first purchases: gap 0.113 → 0.028 |

Gap = half the sum of absolute channel-share differences (0 = identical). Multi-touch lifetime models (Triple Attribution) only reproduce in shape, at ~0.8× the volume — don't show those numbers to the user.

## Gap diagnosis and action plan

Check where the remaining gap comes from on our side. These checks are for the channel-level comparison: a finding counts only if it moves credit between channels. Each finding gets its size, a fix and an owner; it's shown as a row under Other differences on card 6 (references/cards.md), and the owner is kept in the account records, not on the card.

| Check | What it looks like | How to size it | Seen on |
|-|-|-|-|
| Click capture | Fewer visits recorded per ad click than the old tool records | Visits per 100 clicks, by platform, both tools. Units differ (WorkMagic: attributed page views; old tool: sessions) — indicative only, an audit confirms it | One account: the main source of a remaining Meta gap |
| Post-purchase survey touch wins click models | Survey answers not mapped to a channel show up as a "post-purchase survey" channel, in last click and in iDDA | Orders credited to it | Triple Whale account: 35% of first-purchase last clicks |
| Orders with no pixel touch before the order | Mostly app funnels / landing-page apps; credited to the app or Direct. Also clicks that arrive with neither WorkMagic's tracking parameters nor a click identifier (e.g. stripped in private browsing): the channel can't be recognized either | Orders with no touch | ~21% of first purchases on one account |
| App funnel credited as a Shopify app | A funnel or landing-page app gets credit the old tool gives to the ad behind it | Orders credited to the app | ~600 orders / week on one account |
| iDDA pushes one channel near zero | Large drop from DDA to iDDA for a channel (e.g. Microsoft) | — | Both verified accounts — confirm with the algorithm team before explaining it as calibration |

Action plan, one row per finding:

| Gap | Size | Fix | Owner |
|-|-|-|-|
| e.g. Meta click capture | Up to N orders (x%) — how much is a real capture gap is for the audit to show | Audit Meta click capture, then fix | WorkMagic |

Last row, always: **re-run this comparison after the fixes** — same method, same window. Owner: WorkMagic.

Never close a gap by changing the client's settings; only by fixing tracking or capture.

**Not a channel-level reason: ads missing WorkMagic's tracking parameters.** Their clicks are still credited to the platform (through click identifiers and the platform's own UTMs); only ad and campaign level is lost. So they don't explain a channel-level gap and don't appear on card 6. They're handled in Setup (card 2, tracking tags), and matter again for campaign-level views in Build routines. A click with neither the tags nor a click identifier is counted under "Orders with no pixel touch before the order".

**Excluded subscription orders are a bridge step, not a gap reason.** When the order filter excludes a subscription source, the old tool has orders WorkMagic doesn't. If the client confirmed that exclusion on card 4a, it's their setting, not a data error: keep it and size it as its own step (Path B step 1, Excluded). If card 4a hasn't been confirmed, confirm it first. Other excluded sources that bring ad-driven orders (not subscriptions) go back to card 4a. Seen on one pilot client: a subscription app excluded, about 38% of all-time orders.

**Timing.** A finding's share comes from the comparison period. What's still to fix comes from the current state, stated separately on the same row. Fixed since the period ended → "Fixed since <date>", no fix button.

## Show the comparison

Their model against the closest WorkMagic model, then a short word on the default model before the choice. Rule-based models (DDA included) and calibrated iDDA are different methods: never reconcile their old number to iDDA step by step.

### Stage 1 — parity

Tool: `attribution-model-comparison`.

**First, fix the comparable orders.** Compare only orders both tools credit by the same rule. If one side leaves orders unattributed that the other credits — e.g. a paid-only model (Converge Last touch paid, Last Paid Click elsewhere) leaves orders with no paid touch uncredited, while a fallback model gives them to another click — leave those orders out of the comparison, and say how many and why (mainly renewals and orders with no paid touch in the window).

**Channel level only.** One table per pinned number: their old number vs the closest WorkMagic model, same window and date basis, by channel. Every column states its settings. Campaign-level comparison isn't part of onboarding — if the user asks for it, do it as a follow-up.

| | Value | Settings |
|-|-|-|
| Northbeam | 1.95 | Last Non-Direct Touch · 30-day · Cash |
| WorkMagic Last Click | 1.81 | Last Click · 30-day click · order date |

**Direction check, before card 6.** Each known bridge step has a direction: double counting, excluded subscription orders, recurring subscription orders and a longer window all put the old tool above WorkMagic. If the remaining gap goes the other way from all of them, or is more than 25% of the old tool's number, don't show card 6 yet: check spend (Path B, before step 1) and the comparison period's facts; still unexplained → DS. Spend not confirmed and the check fails → ask for spend once more before DS. Measure it against the old tool's number, not the total gap: when the two numbers are close, any remaining gap is a large share of the total. Exception: an opposite remaining gap caused by an Estimated subscription step isn't unexplained — the estimate overshot (most often the order-share method). Don't send it to DS: show card 6b, as for subscription-heavy clients (Path B step 1).

Under each table, one sentence per bridge step, in order, each with its number and label (Measured / Estimated / Residual). Recurring subscription orders are one net step: the old tool's credit removed and WorkMagic's credit added, shown as its breakdown. With old-tool data, the order match goes before the bridge and the reasons for mismatched orders go under Other differences (card 6 in references/cards.md); no separate order-by-order section.

**Labels by path.** The same step can be measured on one path and estimated on the other:

| Step | Path A (old-tool data) | Path B (WorkMagic data only) |
|-|-|-|
| Subscription orders WorkMagic doesn't count (excluded case) | Measured (order match: orders only in the old tool that the order filter excludes, step 1) | Estimated, ~ (from the excluded orders' share of orders) |
| Recurring subscription orders (counted case): old tool's credit, removed | Measured (read per order) | Estimated, ~ (first-order method; else the recurring share of orders) |
| Recurring subscription orders (counted case): WorkMagic's credit, added | Measured | Measured |
| Double counting | Measured when the data shows the channels credited per order; else Estimated | As in the bridge table above |
| Window | Measured when the data shows each credited touch's age; else Estimated | Estimated |
| Other differences | Residual, broken down by reason | Residual |

A row made of parts (the net recurring subscription step) takes its weakest part's label: Residual < Estimated < Measured.

- GA: also the scope difference — GA counts tagged on-site sessions; WorkMagic uses store orders plus ad platform data.
- A gap that turns out to be a data issue (spend or orders don't match) isn't a model difference: go back to the fact-reconciliation skill for that platform.
- A gap that fits nothing → DS, with period, figures and what was ruled out. Tell the user it's being looked into. Never guess a cause.

The goal of this stage: the client sees that WorkMagic measures on par with what they had.

### Stage 2 — before the choice, how the default model works

The comparison in this branch is their model vs the closest WorkMagic model only. Don't set the default model's number against their old tool's number.

Before handing off to the choose-model skill Step 6, say in two or three sentences how the default model gives credit (choose-model "How the default models work", short version) and, for the channels compared, what changes with it (the "What changes with the default model" column below). Triangulation: one line on what calibrated it — their most recent lift tests, by channel.

Don't ask for the model choice here. Go to the choose-model skill Step 6.

## Model mapping: their model → closest WorkMagic model

Measured rows come from two pilot clients (one on Triple Whale, one on Northbeam); Docs rows are inferred from vendor documentation checked 2026-10-23, which the pilot showed can be wrong. Treat Docs rows as a starting point, and prefer what the data shows.

The **closest model** is a transition reference: in the first weeks, it lets the client see WorkMagic's numbers in a basis they're used to. **What changes with the default model** is for stage 2: what to explain up front about how their channels move under iDDA, and why — as what the default model adds, not as a reconciliation of the numbers.

Shorthand for the expected-difference column:

- **[Same family]** Both split credit across touchpoints. The gap comes mainly from iDDA's incrementality calibration, plus DDA moving platform view-through credit, and moving direct / organic search credit to untracked channels.
- **[Single → split]** From one touch getting all the credit to credit split across touches, plus calibration. Lower-funnel channels (brand search, email, organic) lose share; ad channels with incrementality evidence gain.

For MTA-only clients (default DDA), leave out the calibration part of both. For packages without DDA (default Last Paid Click), explain against Last Paid Click instead.

Confidence: **Measured** = pilot data · **Docs** = vendor docs · **Gap** = no matching WorkMagic model the client can see.

### Northbeam

| Their model | Closest WorkMagic model | What changes with the default model | Confidence |
|-|-|-|-|
| Clicks-Only (Overview recommended setting) | DDA (Last Paid Click if they think in single touches) | [Same family]. Northbeam's lower-funnel zeroing has no WorkMagic equivalent | Docs |
| Clicks + Modeled Views | DDA | [Same family]. WorkMagic's views come from platform-reported view-through, not a modelled estimate | Docs |
| Clicks + Deterministic Views | DDA | [Same family]. WorkMagic moves view-through credit by platform totals, not per-order deterministic views | Docs |
| Last Non-Direct Touch | Last Click (close after removing renewal orders and applying Northbeam's rules) | Pilot: Meta rose sharply, Google fell, Microsoft dropped to near zero, SMS rose | Measured |
| Last Touch (incl. direct) | Last Click | [Single → split]. Direct already has a larger share in Northbeam | Docs |
| First Touch | First Click | [Single → split] | Docs |
| Linear | DDA (Linear All is internal only — CS comparison) | [Same family] | Gap |

### Triple Whale

| Their model | Closest WorkMagic model | What changes with the default model | Confidence |
|-|-|-|-|
| Total Impact | With a post-purchase survey: PPS (experimental). Without: DDA | [Same family]. Total Impact weights by the survey and uses a fixed 7-day window | Docs |
| Clicks & Deterministic Views | DDA | [Same family]. Triple Whale has time decay; WorkMagic doesn't | Docs |
| Triple Attribution | Any Click — **closest, not equivalent**: after removing direct, survey and app touches, volume is about half of Triple Whale's. Compare ROAS side by side, call Any Click "the closest WorkMagic model, which also credits every channel an order touched" (never "works the same way" or "equivalent"), and leave the double-counting bridge step out (both sides give each clicked channel the full order) | Triple Attribution gives every channel in the journey the whole order (about 2 channels per order on average) and links renewals back to old touches, so its totals far exceed order counts. Pilot, non-renewal orders: Meta about the same, Google and organic fell | Measured |
| Triple Attribution + Platform Views | Any Click + ad platform views | As above; platform-reported views add more double counting | Docs |
| Linear (All) / Linear (Paid) | DDA (Linear All is internal only — CS comparison) | [Same family] | Gap |
| Last Click | Last Click (close after removing renewal orders, survey and post-order touches, with landing-page fallback) | Pilot, non-renewal orders: Meta about the same, Google, email and organic fell | Measured |
| First Click | First Click | [Single → split] | Docs |

### GA4 / Google Ads

| Their model | Closest WorkMagic model | What changes with the default model | Confidence |
|-|-|-|-|
| GA4 Data-driven (default) | DDA | Different algorithms (GA4 uses path-based machine learning); compare direction only. Plus iDDA's calibration | Docs |
| GA4 Paid and organic last click | Last Click | [Single → split] | Docs |
| GA4 Google paid channels last click | Last Paid Click, filtered to Google | [Single → split]. "Paid" in WorkMagic covers every ad platform | Docs |
| Google Ads Data-driven / Last click | Platform-reported (Ads page) | Platforms over-count; iDDA is de-duplicated across platforms and incremental, so Google's share is usually lower | Docs |

### Amplitude

| Their model | Closest WorkMagic model | What changes with the default model | Confidence |
|-|-|-|-|
| Last Touch (incl. direct) | Last Click | [Single → split] | Docs |
| Last Non-Direct Touch | Last Click | [Single → split] | Docs |
| First Touch | First Click | [Single → split] | Docs |
| Participation | Any Click | From every channel getting the whole order to a split: every channel's number gets smaller, and the total equals orders | Docs |
| Linear / U-Shaped / J-Shaped / Inverse J / Custom | DDA (Linear All is internal only — CS comparison) | [Same family]. WorkMagic has no position weighting | Gap |
| Data Driven (Markov) | DDA | Different algorithms; Amplitude only has its own events, no ad views | Docs |

### Converge

| Their model | Closest WorkMagic model | What changes with the default model | Confidence |
|-|-|-|-|
| Last touch | Last Click | [Single → split] | Docs |
| Last touch paid only | Last Paid Click | [Single → split] | Docs |
| First touch / First touch paid only | First Click | [Single → split]. WorkMagic has no paid-only first touch | Docs |
| Participation | Any Click | From every channel getting the whole order to a split; the total equals orders | Docs |
| Top of funnel | DDA; or Last Paid Click excluding brand campaigns for comparison | [Same family] | Docs |
| Linear / J / Inverse J / U-shaped / Time decay | DDA (Linear All is internal only — CS comparison) | [Same family] | Gap |
| Direct | Last Click (approximate) | [Single → split] | Docs |
| In-Platform Attribution | Platform-reported (Ads page) | Platforms over-count; iDDA is de-duplicated across platforms and incremental | Docs |

Pilot figures are for calibrating the explanations. Never quote another client's numbers to this client — run the comparison on this tenant's data.

## Settings to align

| Setting | Recommendation | Why | Confidence |
|-|-|-|-|
| Window | Match the old tool's window: WorkMagic offers 1 / 7 / 30 days (1 and 7 days need Growth or above) | Their 14 / 28 days, lifetime or LTV can only be approximated by 30 days; long-path touches will be undercounted (pilot: about 30% of first-purchase touches were older than 30 days) | Measured + Docs |
| Date basis | Match the old tool's date basis: order date → Event date; touch date → Source date | Touch-date tools include Northbeam Accrual, Converge click time and Google Ads standard columns | Docs |
| Renewal orders | For subscription clients, separate renewal orders before comparing, and explain the difference up front | Triple Whale and Northbeam link renewals back to old touches; WorkMagic credits renewals mainly to the subscription app. Renewal channel shares will differ a lot and WorkMagic can't reproduce theirs | Measured |

## Outputs

- Comparison table per pinned number with the bridge sentences (and, with old-tool data, the order match line and the reasons under Other differences) — shown to the user, then hand off to the choose-model skill Step 6.
- Account records: the order-level agreement rate (Path A), as the baseline for re-runs.
- Action plan (Gap diagnosis): each gap with its size, fix and owner, ending with a re-run of the comparison after the fixes — shown as rows under Other differences on card 6; owners in the account records. WorkMagic-owned items go to the team.
- Account records (account overview): the old-tool settings as read or confirmed, how old-tool data is available (MCP / export / channel numbers / none), and the old-tool metric mapping for each number (old tool's metric and settings, WorkMagic equivalent, ratio in the comparison period — baseline for the "ratio stable for 3 weeks" check in Build routines). Without repeatable old-tool data (channel numbers or none), that check can't run — record that, so completion doesn't wait on it.

## Rules

- Read-only throughout. Never change the client's settings to make numbers line up. Matching window and date basis for the comparison isn't a settings change — it's how the comparison is run.
- Renewals are always explained separately, and qualitatively: WorkMagic data can't reproduce the old tool's renewal channel shares (no email-click or cross-device identity). In client-facing copy they're "recurring subscription orders", never "renewals"; what's left after removing them is "without recurring subscription orders", not "first purchases" (it also holds initial subscription orders and other repeat orders).
- Every bridge step carries a number and a label: Measured / Estimated / Residual.
- Never say the tools "match"; report the remaining gap.
- Don't quote the old tool's help docs as fact — where they disagree with data, the data wins.
- Never quote another client's numbers; pilot figures only calibrate the explanation.
