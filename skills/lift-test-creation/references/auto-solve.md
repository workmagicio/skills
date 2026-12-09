Step 6's automated branch — budget-fit auto-solve.

The manual loop (solve-loop.md) quantifies a gap and asks the user to pick one lever
at a time. **Auto-solve is the same loop, run by the skill**: instead of one lever per
round, it searches the geo-size × test-period space itself until it lands a design that
fits the budget — or proves nothing fits. **It runs automatically**, the same way the geo
and concurrency constraints are applied without asking — a budget constraint is just
another constraint the system resolves. §9-3 still holds where it matters: a geo size or
test period the user **pinned is never overridden**, and a fit that needs a real trade-off
(geo size >20% or period >35 days) pauses for the user to pick. The search itself is
deterministic and fully disclosed here.

Inside creation this is NOT FIND-only — a solved design is meant to become a draft, but
only after the user approves it: present the result, close with "Shall I create the draft
now?", and create (Step 7) on their yes (§9-2).

## When it runs

Only from inside Step 6 — i.e. Step 5 came back **Insufficient**, or the returned
design **violates the stated budget**. Then check whether auto-solve's inputs are
complete:

|Input|Complete when|
|---|---|
|**Budget target**|The user stated a daily budget **or a total budget** (kept as a total — step 2's total branch; never frozen into one daily number), **or** it's inferable from scan current spend (tactic → 30-day `ad_spend ÷ window_days`; account / platform → `scan.platformMetrics[platform].daily_spend`). No budget and none inferable → **nothing to fit** — auto-solve doesn't run; stay in the manual loop. **A test budget bounds LTM only** — PTM is checked against current (or user-stated) platform daily spend, never searched to fit a test budget (references/constraints.md, Budget).|
|**CPA**|Resolvable via `database-query-run` (basis below), or the user gives it. Analyze's auto-CPA now uses the **same basis as the UI** and is a valid fallback — auto-solve resolves it up front so one explicit CPA stays identical across every probe (see CPA section).|
|Scope / level / geo / metric|Already resolved by Step 4 — always present at this point.|

Inputs complete → **run the search below without asking** — announce it in one progress
line and go:

> "Your current $X/day doesn't clear the feasibility threshold — I'm searching for a geo
> size and test length that fits, trying a few designs. One moment."
>
>

No consent question, no second full-config confirmation (Step 4 already gated it — §9-2).
Inputs incomplete (no budget and none inferable) → nothing to fit → the manual lever loop
(solve-loop.md).

**Pinned axes are respected, never widened.** If the user stated a geo size or a test
period as a constraint, that axis is fixed: search only the other one (a pinned geo size
→ probe that one bucket; a pinned period → step 2's pinned branch). If the pinned
combination cannot fit, say so with the gap in numbers and hand over to the manual levers —
don't silently move a value the user set.

## The search

Two axes, handled differently:

- **Geo size (holdout) → real designs.** Search the 5% buckets {0.05, 0.10, 0.15, 0.20,
0.25, 0.30} with a three-state binary search anchored at **21 days**. No formula —
every geo size reported was actually designed + analyzed.

- **Test period → the formula, no extra runs.** Each probe's analyze returns
`feasibilityThreshold` — per platform `byLength` at 14 / 21 / 28 / D, and the raw inputs
(`cpa`, `r`, `mdl`, `experimentDays` = D). threshold(T) = `byLength[T].perDay` when listed,
else the formula on that row's inputs (references/output-templates.md, Which number is the
threshold) — never a scaled `perDay`. Max test period 53 days (60 minus the 7-day cooling
period).

**Method:** explore **both PTM and LTM** unless the user pinned one — one design run
returns both `ptmDesignId` + `ltmDesignId`, so both methods come from the same runs at
no extra cost.

**Pass rule:** a platform passes when `budget ≥ required × 0.95` — the same 0.95 tolerance
the product's **Sufficient** check uses. The only difference is the left-hand side: the
product compares *current reported spend*, auto-solve compares the *budget target*; when the
budget is inferred from current spend the two are identical. A total budget enters as B / T at the
period being checked (21 in step 1), not as a fixed daily number.
**Comfortable:** geo size ≤ 20% **and** test period ≤ 35 days (ideally 21 / 28).

```
0. Budget resolved (or inferred). CPA resolved (CPA section). Method = both unless pinned.
1. Geo-size search @ 21 days:
   - User pinned a geo size → probe only that bucket (1 run).
   - Else three-state binary over the ladder, seeded at the 0.05 rail:
       probe(h) = design(holdout=h, 21) → poll design-result in-loop → design-analyze(real CPA)
         (holdout=h: re-call prepare with the same testChannel and the scan result in which only
          suggested.holdout_pct = h — prepare has no holdout parameter — then design its lift_test_group)
       ① Submit probe 0.05, then — 15s later, WITHOUT waiting for its result — submit
          probe 0.15 as well (design is fire-and-forget: two task_ids, polled in parallel,
          roughly halving wall-clock). 0.05 PASS → done (smallest & comfortable); ignore
          the 0.15 result. 0.05 fail → keep its result and fall into the binary with 0.15
          already in hand (reused, not re-run).
       ② Binary from 0.15's result, then:
          PASS (budget ≥ 0.95×byLength[21], every platform) → record; seek smaller (hi=mid-1)
          NO SOLUTION (design returns "no feasible geo pair", fast) → log the round as
                                                             "no solution"; too small; seek larger (lo=mid+1)
          TIMED OUT (design-result ends failed with no rows, ~5 min) → log the round as
                                                             "timed out"; move on to the next larger
                                                             size — do NOT stop the search
          spend shortfall (byLength[21] > budget/0.95, any platform)    → LTM: hi=mid-1 · PTM: lo=mid+1
          until lo>hi → smallest feasible geo size.
       Each probe waits for design-result's terminal state (success / failed; solves
       are P95 < 300s). Keep a ROUND LOG — one line per probe: geo size → passed /
       short by $X per day / no solution / timed out — and put it in the final answer.
2. Test-period fit (from that probe's feasibilityThreshold, no extra runs), per method, at that geo size:
   - TOTAL budget B → the daily budget is B/T, so the check is B ≥ 0.95 × threshold(T) × T
       (every platform): a longer test needs MORE in total, so there is no "shortest fitting length" — check the
       pinned period, else 21. Fits → take it. Doesn't → no longer period can fix it; only geo
       size (step 1) or more budget can. Report the implied daily B/T next to the total.
     The two branches below are for a DAILY budget (stated, or inferred from current spend):
   - period pinned T0 → pass iff budget ≥ 0.95 × threshold(T0) (every platform).
   - else the smallest fitting length, standard lengths first — they are what the product recommends:
       m = max over platforms of ⌈D × (0.95 × byLength[D].perDay / budget)²⌉ (the shortest-length
       rule), then confirm budget ≥ 0.95 × threshold(m) on every platform (if not, m+1):
         m ≤ 21 → 21;  22 ≤ m ≤ 28 → 28;
         m ≥ 29 → m, a custom length (create then needs geoGroup.test_length = m;
         the tool keeps estimator.custom_test_length in step).
       T ≤ 35 → take it.  35 < T ≤ 53 → take ONLY if geo size is at a rail.
       m > 53 → nothing fits → infeasible at this geo size.
3. EARLY STOP → single design. The moment a comfortable solution appears (geo size ≤20%
   AND period ≤35, passing every platform for the method), stop and take it. Don't chase
   a still-smaller geo size — ≤20% is good enough.
4. Else (only geo size >20% or period >35 fits) → build a small geo-size ↔ period
   TRADE-OFF list (e.g. 20% / 40d · 25% / 33d · 30% / 28d) — each point = a probed geo size + the
   probe's shortest fitting length m — each with its threshold(m) + coverage, and **let the user pick** (still §9-3: the user chooses).
   Total budget → the list varies geo size only, at the user's period (else 21): a longer
   period never trades against a total.
5. Infeasible: even the rail geo size at 53 days won't fit (LTM 0.05/53, PTM 0.30/53; with a
   total budget, at the user's period or 21 instead of 53) →
   say so explicitly; don't silently drop a method. → DS hand-off (CS task, user's yes first — solve-loop.md) or manual levers.
```

### Gotchas

- **Geo size is a left-closed 5% bucket.**`0.05` designs `[5%,10%)`, `0.10` → `[10%,15%)`,
… Max usable is **0.30** (→ 30–35%). Never pass 0.35.

- **Geo size moves PTM and LTM in opposite directions.** Bigger → LTM *more* expensive,
PTM *cheaper*. This sets the binary-search direction on a shortfall (LTM smaller, PTM larger).

- **A threshold at the floor is not a real requirement.** The floor (MIN_EXPECTED_DAILY_SPEND) is
$200 for LTM and 200 ÷ order share for PTM; analyze marks it `threshold_at_floor: true`. It is used
when the CPA is missing (`cpa: null`) or CPA × MDL falls below it — so it says nothing about how
cheap the test is, and a missing CPA is the common cause. Resolve the CPA before searching on it;
don't read a floor threshold as "the real need is below $200".

## CPA — one unified query (same basis the UI and analyze use)

Resolve CPA **per cell × platform** and pass it to `lift-test-design-analyze` via `platformSpend[]`: one entry per cell × platform, `{ adPlatform, cellIndex, cpa }` — `cellIndex` is the 0-based testChannel index (= `estimator.channel_index`, = `feasibilityThreshold.rows[k].cellIndex`) and is required; the same platform in two cells is two entries, each with that cell's own CPA.
Priority: `database-query-run` → ask the user → stop. A CPA that fails the plausibility check (below $10 per conversion, or `threshold_at_floor` with a CPA — output-templates.md, Step 5) is confirmed with the user **before** the search starts; never search on an unconfirmed flagged CPA. Resolve it **up front** so the one CPA is
explicit, user-overridable, and stays identical across every probe. Analyze's auto-CPA (when
`platformSpend[].cpa` is omitted) now uses the **same basis as the UI** — 30-day, grain-aware,
DDA / iDDA all-channel cost per order capped at 1.5×AOV, in the tenant timezone — so it is a
safe equivalent fallback, **not** the old platform-reported `origin_cpa` that ran low.

The basis is **pure Cube.dev, one query** — `attr_all_orders` / `attr_all_sales` already
bake in the **(All)-channels** sum (Shopify scalar + every other channel), and
`attr_model_name` splits DDA vs iDDA. No raw ADB, no `element_at` / `json_overlaps`, no
shopify-vs-multi-channel split.

- **One query per cell. Scope = that cell's own selection, by testLevel** — never the union of every cell's targets: cell 1 = Meta tactic A and cell 2 = Meta tactic B are two queries, A alone and B alone (the product UI queries per cell too). Query `dws_view_copilot_attr_ads_ad_level_daily_latest`, which carries all three dimensions; `GROUP BY ads_platform, attr_model_name`:
    - **platform** → the selected accounts: `account_id IN (...)`; if the user picked no account, the whole platform (no grain filter — `dws_view_copilot_attr_channel_level_daily_latest` also works then). **Platform level also adds the active-campaign filter** (see below); tactic / campaign levels do NOT.
    - **tactic** → the selected tactics: `tactic_name IN (...)`.
    - **campaign** → the selected campaigns: `campaign_id IN (...)`.
    - **Active-campaign filter — platform level ONLY** (verbatim from the product UI; tactic / campaign levels omit it). Statuses are NOT normalized here (raw mixed-case values coexist), so use the frontend's exact predicate: `if(campaign_status IN ('ACTIVE','ENABLED','ENABLE','Active','LIVE','active','Enabled') OR campaign_status IS NULL OR campaign_status = '', 1, 0) = 1`.

- **Window = trailing 30 days, in the tenant's timezone** (the one scan resolved), **not** "UTC today minus 30". `window-end` = the calendar day, in that timezone, of the moment that is the **end of yesterday in UTC** (i.e. take 23:59:59 of yesterday UTC, read which date it is in the tenant timezone). `window-start = window-end − 29 days`. Both ends inclusive = 30 days. Pass the same `timezone` to `lift-test-design-analyze` so its own CPA / spend window matches.

```sql
SELECT ads_platform, attr_model_name,
       MEASURE(ad_spend)        AS ad_spend,
       MEASURE(attr_all_orders) AS all_orders,   -- (All) basis: shopify + every channel
       MEASURE(attr_all_sales)  AS all_sales
FROM dws_view_copilot_attr_ads_ad_level_daily_latest
WHERE tenant_id = <tid>
  AND event_date >= '<window-start>' AND event_date <= '<window-end>'   -- trailing 30 days, inclusive
  AND attr_model_name IN ('data_driven', 'incrementality_adjusted')   -- DDA, iDDA
  AND ads_platform = '<warehouse name — table below, e.g. Applovin>' AND <grain filter>
GROUP BY ads_platform, attr_model_name
-- CLIENT-SIDE (Cube.dev has no NULLIF/CASE): pivot the two model rows, then
--   cpo = ad_spend / all_orders ;  aov = all_sales / all_orders   (per model)
--   CPA = min(cpo, 1.5 × aov)                     ← frontend caps CPA at 1.5×AOV
```

**`ads_platform` takes the warehouse name, not the display name** — a display name returns no rows and no error (`'AppLovin'` → empty; it must be `'Applovin'`):

|Platform id|`ads_platform`|
|---|---|
|facebookMarketing|Meta|
|googleAds|Google|
|tiktokMarketing|TikTok|
|tiktokGMVMax|TikTokGMVMax|
|pinterest|Pinterest|
|snapchatMarketing|Snapchat|
|reddit|Reddit|
|amazonAds|AmazonAds|
|applovin|Applovin|
|openaiAds|OpenAI|
|vibe|Vibe|
|walmartConnectDisplay|WalmartDisplayAds|
|mntn|MNTN|
|roku|Roku|
|universalAds|UniversalAds|
|an imported platform (e.g. stackadapt)|its Data Scope display name (e.g. StackAdapt)|

A query that returns no rows for a platform that has spend → check this name before concluding there is no CPA.

- **iDDA vs DDA is TENANT-level.** If the tenant has ANY calibration row, use the **iDDA**
cpo (`incrementality_adjusted`) for EVERY platform, else DDA. Not per-platform; the
1.5×AOV cap always prefers iDDA AOV. **Per-platform fallback:** if a platform has NO iDDA
orders in the window (so it has no iDDA cpo), fall back to that platform's **DDA cpo** for it —
the cap still uses the iDDA AOV. A platform with no usable cpo at all (no orders in either
model) gets no CPA. Check:

```sql
SELECT test_level, ads_platform
FROM ads_view_analytics_lift_test_calibrated_ads_platform_latest
WHERE tenant_id = <tid> AND test_level != 'campaign'
GROUP BY test_level, ads_platform    -- non-empty ⇒ use iDDA for ALL platforms
```

## Multi-cell geo-size conflict

Geo size is a property of **one design**: within a design every cell shares one geo size; a different cell count is a different design and may land on a different geo size (a 2-cell at 5% redesigned as 3-cell may well come back at 10%) — that is the normal re-design path, not a per-cell setting.

One design uses ONE geo size for ALL cells (shared geo split). When cells' budget-feasible
windows differ, pick the single geo size deterministically:

1. **Majority vote** — each cell votes for the bucket its window lands in (a window spanning
two buckets votes for both); pick the most-voted bucket.

2. **Tie-break** — `mid = (highest + lowest cell holdout) / 2`, clamped to [0.05, 0.30],
snapped down to the bucket's lower edge.

3. Run ONE real design at that geo size and verify **every cell, and every ads platform
inside each cell**, passes the budget rule (budget ≥ 0.95 × required) — the goal is that
each cell × platform fits its budget as far as possible. Any cell / platform still short
→ surface it (next step).

If a cell still fails at the chosen geo size (truly disjoint windows), surface it — rebalance
per-platform budget, or split into separate per-platform tests — **don't silently split**.

## Reconciling with creation's invariants

- **§9-2 two gates.** Step 4 already confirmed the config. Auto-solve does
**not** re-run a prepare-summary confirmation; it runs designs directly, and the search itself needs no consent. The only thing it
surfaces mid-search is a CPA assumption if that wasn't in the Step 4 read-back — one line, not the whole config. Once the search lands, it still stops at the design confirmation — "Shall I create the draft now?" — before anything is created.

- **§9-4 round budget.** One auto-solve run **is** the automated solve loop — it replaces the
manual rounds, it does not stack on top of them. If it lands a design → the design confirmation
("Shall I create the draft now?"), then Step 7 on the user's yes. If it comes
back infeasible-at-rails → DS hand-off as a CS task (solve-loop.md — preview, then file only on the user's yes) or offer the manual levers once; do
not loop auto-solve again.

- **§7 output.** The result is narrated in business language — **Geo size**, **Test period**,
**Feasibility threshold** vs budget + coverage %. **No holdout_pct, no MDL, no designId,
no design `task_id`, no `lift_test_group` in chat** — the `task_id` stays internal, both in
the "searching…" progress line and in any handoff note left while a solve is still running
(keep it to resume polling; never print it for the user to hold). The design IDs / geoGroup
are carried **internally** into the Step 7 `lift-test-create` call, never printed. Gaps get
numbers, never adjectives.

## Output → Step 7

- **Comfortable → one design.** Per method in scope: method, Geo size, Test period, and per-platform Feasibility threshold vs budget + coverage %, **followed by the round log** (what each geo size did: passed / short / no solution / timed out). Close with "Shall I create the draft now?" (§9-2) and end the turn; create (Step 7) on the user's yes.
- **Trade-off shortlist** (only if the fit needs geo size >20% or period >35) — a few
(geo size, period) points with threshold + coverage; the user picks one, then Step 7.

- **Infeasible at the rails** → state it, and route: DS hand-off (CS task, user's yes first) or the manual levers. Nothing
gets built silently.
