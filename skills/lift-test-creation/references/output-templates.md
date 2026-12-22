## Step 2 — Which platform (neither scope nor cell count given)

List every `adPlatforms` entry available for the country and level — spend is a reference column, not a filter:

> What should this test measure? These are the channels I can test for {client} in the US (whole-platform level):
>
> | Channel | Daily spend | Daily orders | Setup |
> |---|---|---|---|
> | TikTok GMV Max | ~$20,000 | 200 | manual |
> | Meta | ~$10,000 | 1,000 | automatic |
> | StackAdapt | no data yet | — | manual |
> | … every other available entry … | | | |
>
> Pick one or more (each gets its own result unless you want them measured together), or just tell me how many cells you want.

## Step 2 — AppLovin without a Campaign Management Key

Say it once, when AppLovin is offered or picked (SKILL.md §4.D):

> AppLovin doesn't have a Campaign Management Key connected, so this test can only be set up manually (you'd apply the holdout in AppLovin yourself), and its campaigns can't be listed yet. Automatic setup or a tactic-level test needs the key — add it in the platform: [Settings → Integrations → AppLovin]({settingsUrl}). Build it as a manual test now, or add the key first and come back?

With the design, when only analyze caught it (`manualReason: applovin_key_missing`):

> Setup: manual — AppLovin has no Campaign Management Key; add it at [Settings → Integrations → AppLovin]({settingsUrl}) if you want automatic setup.

## Step 2 — Platform not in the Data Scope

> Reddit isn't in {client}'s Data Scope yet, so it can't be tested. Adding it updates the account's Data Scope — onboarding will then list Reddit as a channel to connect. Want me to add it?

On yes, after data-scope-set (mode add) and a fresh scan:

> Added Reddit to the Data Scope. Continuing with the test setup.

## Replace platform (SKILL.md §5.6)

The old platform had targets — ask for the new ones first, at the test's level:

> 1235 is a platform-level test, so its Meta part needs Google accounts. These are the Google accounts I can see: [list]. Which ones should it cover — or set them later in the test?

Then confirm once (only what changes, plus the one "unchanged" line):

> Here's the change to test 1234:
>
> | | Now | After |
> |---|---|---|
> | Ad platform | Other | StackAdapt |
> | Test name | 20260601 - Other - 10% DTC Orders - LTM | 20260601 - StackAdapt - 10% DTC Orders - LTM |
> | Targets | none | none (set in the test) |
>
> The design stays as it is: same markets, method, CPA, spend estimate and feasibility threshold. Update it?

When the test runs automatic setup and the new platform is manual-only there, add:

> StackAdapt can only be set up manually, and the test is still set to automatic — check the setup method in the test before it starts.

After the swap, if the test has a design deck:

> Done — 1234 is now on StackAdapt. Its design deck still says Other; want me to rebuild it?

## Step 4 — Config confirmation (scope entry)

Here's the config I'll use — confirm before I run the design:

Anything else to factor in — budget ceiling, a deadline, geos to leave alone, a CPA you'd rather I use? If not, I'll run the design now and show you the result before creating anything.

## Step 4 — Config confirmation (cell-count entry)

Here's the config I'll use — confirm before I run the design:

Anything else to factor in — budget ceiling, a deadline, geos to leave alone? If not, I'll run the design now and show you the result before creating anything.

**Shape note**: a cell count is a complete request. Don't fill in platforms or tactics the user didn't name, and don't ask them to — say the scope is left open and move on.

## Step 5 — Sufficient progress update

Always a table, always with the treatment geos listed by name and a numeric threshold.

**Required rows**: test period · geo size (both the % of orders **and** the geo count) · the treatment geos **by name** · feasibility threshold **as a specific number** · the spend it's being compared against.

**Where each geo fact comes from — prefer `display_groups`.** analyze and lift-test-get return a ready-made, correctly-labeled `display_groups` on each design; read from it and you never touch the inverted `geo_group` naming. For cell *i*:

|Row|Source (preferred)|Fallback — no `display_groups`|
|---|---|---|
|Geo size — % of orders|`display_groups.treated[i].order_share_pct`|`cell_order_share_pct[i]`|
|Geo size — geo count|`display_groups.treated[i].geo_count`|length of `geo_group.control[i].code`|
|Holdout / Exposed group names|`display_groups.treated[i].geo_names`|`geo_group.control[i].name`|
|Reference group size (the line under the table)|`display_groups.reference.geo_count` + `.order_share_pct`|length of `geo_group.test.code`, and `geo_group.test.orders` as a %|

`display_groups.treated[i]` already carries the method-correct label ("Holdout group" for PTM, "Exposed group" for LTM); its count, names and % are one object and can't be split across sides, so no self-check is needed on this path. **Fallback only** (older drafts / missing field): `control` is the **treated** side and `test` is the **Reference group** (references/create-update-params.md, "Side naming") — the names are inverted. Before sending, verify the Holdout / Exposed names you print are exactly `geo_group.control[i].name` (the names you list, plus any "+ N more") — a direct name check, **not** a "count and % come from different sides" heuristic, which misses a swap whenever the two sides are close in size (3 vs 3 DMAs, 17.8% vs 17.6%, as on 2026-10-27, when the Reference group was listed as the Holdout group). Never put a `geo_group.test` geo in the Holdout / Exposed row.

**Separate geo names with " · "**, not commas — DMA names carry commas of their own ("CHARLESTON, SC", "JACKSON, TN"), so a comma list can't be counted.

### 2-cell

> Design's back:

|Test period|28 days (+ 7-day cooling period)|
|---|---|
|Geo size|6.2% of orders — 12 DMAs|
|**Holdout group**|Cleveland, Pittsburgh, Kansas City, Birmingham, Greenville, Louisville, Buffalo, Richmond, Tulsa, Omaha, Albuquerque, Spokane|
|Feasibility threshold|**$1,820 / day**|
|Your current Meta spend|$2,100 / day — clears it, and under your $3k/day cap ✓|

> Reference group: a matched set of 14 DMAs (6.1% of orders), chosen by the design.

> Shall I create the draft now?

### 3-cell

One column per cell. The test period and the reference group are shared, so they sit outside the per-cell columns.

> Design's back — 28-day test period (+ 7-day cooling period):

||**Meta Ads**|**Google Ads**|
|---|---|---|
|Geo size|6.0% of orders — 11 DMAs|5.4% of orders — 10 DMAs|
|**Holdout group**|Cleveland, Pittsburgh, Kansas City, Birmingham, Greenville, Louisville, Buffalo, Richmond, Tulsa, Omaha, Albuquerque|Hartford, Nashville, Raleigh, Salt Lake City, Jacksonville, Grand Rapids, Harrisburg, Dayton, Wichita, Toledo|
|Feasibility threshold|**$1,820 / day**|**$960 / day**|
|Your current spend|$2,100 / day ✓|$1,150 / day ✓|

> Reference group: one shared matched set of 18 DMAs (6.4% of orders), chosen by the design — no geo appears in more than one holdout group.

> Both cells clear their thresholds. Shall I create the draft now?

The same shape extends to 4- and 5-cell tests: one column per cell, shared facts outside the table. Past three columns, break the geo lists to the top 5 + "+ N more" so the table stays readable.

**Cell-count-only requests**: the columns are "Cell 1 / Cell 2" rather than platform names, and the spend row reads "set once you pick each cell's scope in the draft" — the threshold is still a specific number.

### Rules for both

**Label the geo row by method** — "Holdout group" for PTM, "Exposed group" for LTM. The reference group is a matched set the design chooses — not the rest of the country: give its size (geo count and % of orders, from `display_groups.reference`; fallback `geo_group.test`), never its member list.

**City level (TikTok, UK / France / Germany)**: the geos are counties / unitary authorities (UK), departments (France) or Kreise (Germany) — call them that once in the table ("Holdout group: 18 counties — Devon, Oxfordshire, …"), so nobody reads "Devon" as a town.

**Long geo lists**: at postcode level the list can run to hundreds. Show the top 10 by order volume and "+ N more", and note the full list is on the draft.

**Multi-cell geos never overlap** — say so once, as in the example. It's the question a user is most likely to have about a shared reference group.

**Shape note**: the table plus the design confirmation. No start-date question, no "does this all still look good?" — that's the double-confirmation regression.

**Close with the design confirmation.** End the reply with "Shall I create the draft now?" — once, after the last table (the test-period × feasibility-threshold table; or the first table when there's no period table). Then end the turn; don't call create. The user's "yes" — or their own pick ("use LTM", "make it 28 days") — is the confirmation; create then, in that turn, with no further question.

## Step 5 — Task group in context (2-cell only)

When a **CS Task group** is in the conversation and the design is **2-cell**, the test **reuses that group as its experiment group by default**. Say so on its own bold line, in the user's language, right before the design confirmation:

> **🔁 This test will use Task group 【【CS Task】 Acme · [Lift Test] Meta 2-cell: no feasible design】 as its experiment group** — no new group; the test's people and bots are added to it and it is renamed for the test. Say "separate group" if you want the test to have its own.
>
> Shall I create the draft now?

- **Where the Task group comes from** — only these two, never guessed: `taskGroup { id, name }` returned by a cs-task-create earlier in this conversation (not `groupReused`), or a `Task Group: id: oc_…, name: …` line the user pasted from a task card. Show the name in 【】 exactly as given.
- **Multi-cell: don't ask, don't mention it.** A multi-cell test has no experiment group; the Task group and each cell's own experiment group stay separate. lift-test-create refuses `larkGroupId` on a multi-cell test.
- **Same gate, not a new one.** It rides on "Shall I create the draft now?" — the user answers both in one reply.
- **Default = reuse.** On the create confirmation (a "yes", or a pick like "use LTM"), pass `larkGroupId` = the Task group's id to lift-test-create — unless the user declined the reuse ("separate group", "don't use that group", "no" aimed at the group). Declined → create without it; the Task group stays as it is. Don't ask about it again.

## Step 5 — Design comparison (method not pinned)

> Design's back. Here's the comparison:

||PTM ★|LTM|
|---|---|---|
|Method|PTM (Pause-to-Measure)|LTM (Launch-to-Measure)|
|Test period|21 days|21 days|
|Geo size|6.0% of orders — 11 DMAs|8.6% of orders — 15 DMAs|
|Treatment geos|**Holdout group**: Cleveland, Pittsburgh, Kansas City, Birmingham, Greenville, +6 more|**Exposed group**: Cleveland, Pittsburgh, Kansas City, Birmingham, Greenville, +10 more|
|Feasibility threshold|**$1,820 / day**|**$2,400 / day**|
|Your current spend|$2,100 / day ✓|$2,100 / day ✗ — $300/day short|

> ★ Recommended: PTM — Meta already has significant spend, so pausing ads in a holdout group of DMAs is the cleanest way to measure incremental lift, and your current spend clears its threshold.

**Labeling note**: method-specific labels — "Holdout group" in the PTM column, "Exposed group" in the LTM column. Never reuse "Holdout group" for LTM. Never invent "Treatment group."

**Which number is the threshold — and how to get any other one.** Every threshold comes from a tool's `feasibilityThreshold` (analyze: each design's; lift-test-get: the saved draft's). It gives:

- `method`, `experimentDays` (= D, the length the design was solved at), and for a draft `testLength` (its own period — what the setup page shows);
- `rows[]` — one per cell × platform, with the formula's inputs already matched: `cpa`, `dailySpend` (the platform's), `r`, `mdl` (the cell's);
- `byLength` — the tool's own result at 14 / 21 / 28 and the design's / draft's own length (`perDay`, `sufficient`), **for this `method` and these `cpa`s only**. These are the numbers the product shows: quote them as they are while the method and CPA are unchanged, one line per platform and per cell (never add them up).

**Any other threshold — another length, a CPA the user gives, the other method, an earlier design — compute it with the formula on that row's inputs** (the same formula as `feasibilityThreshold.formula`; change only what the user changed). A changed method or CPA invalidates byLength at **every** length, 14 / 21 / 28 included — recompute them all:

|Method the test runs with|threshold(N) $/day|
|---|---|
|PTM|max(200 / r, cpa × mdl × (1 − r) / r) × √(D / N)|
|LTM|max(200, cpa × mdl) × √(D / N)|

- `cpa` null → only the first term (the platform minimum: 200 / r PTM, 200 LTM). `atFloor: true` → the minimum applies, so a CPA change doesn't move it unless the new CPA term exceeds it.
- D = `experimentDays`, **never** the draft's `testLength`. Start from the raw inputs every time — **never take a threshold (a `perDay`, `minimum_daily_budget_required`, `expected_daily_spend`, a number from earlier in the chat) and scale it**: a saved draft's stored threshold is already at its own length, and scaling it again gave a client a wrong number.
- Same method and CPA as the tool's, at 14 / 21 / 28 / D → byLength wins: if your result differs, quote the tool's.
- `r` and `mdl` are internal — never show them, or the formula, to the user; show the resulting thresholds.
- Shortest length that clears an amount A ($/day — current spend or a daily budget), per platform: N ≥ D × (0.95 × threshold(D) / A)², rounded **up**; the test's = the max over platforms; then confirm that N passes. N above 53 (60 − 7-day cooling) → no length fits.

The Feasibility threshold row of the tables above = `rows[k].byLength[designDays].perDay`.

**Pass rule — one tolerance, everywhere.** A platform clears when the amount it is compared with — current daily spend (the product's Sufficient check, and PTM always), or the user's daily budget / total ÷ test period (LTM, references/constraints.md, Budget) — is **≥ 0.95 × the feasibility threshold** at that test period. Every ✓ / ✗, every "$X/day short", every "shortest length that fits" in this file uses it — never a bare amount ≥ threshold. The tool's `sufficient` / `sufficientByLength` already apply it to current spend at the listed lengths. Near the line, say so: "$3,000/day vs $3,153/day at 28 days → clears (within the 5% tolerance: 0.95 × $3,153 = $2,995)". A gap is quoted against 0.95 × threshold too.

**When the numbers aren't real** — read each `feasibilityThreshold.rows[k]` before writing ✓ / ✗ (`checked: false` = no CPA or no recent spend; the tool's `sufficient` is then only the product's optimistic default, never a ✓):

- `cpa` is null → the threshold couldn't be computed from a CPA. Write the threshold cell as "platform minimum — no CPA" and the spend row as "not checked", never ✓. With a budget in play, the budget can only be compared with that platform minimum — say so in one line and ask for a CPA in the design confirmation question.
- `dailySpend` is null → no spend in the last 7 days (the window the threshold check uses; scan's 28-day spend can still be non-zero). Write "no recent spend (last 7 days) — not checked", never ✓.
- `allChecked: false` → the recommendation and the ★ rest on the product's optimistic default for the unchecked platform(s); say so in one line under the tables.
- `threshold_at_floor: true` with a CPA → the threshold is the platform minimum, not CPA-driven. Add one line under the table, quoting the threshold amount as shown (no formula, no LTM / PTM distinction):

> The feasibility threshold ($1,120/day) is the platform minimum, not a CPA-based figure — your CPA ($6.77) is low enough that the minimum applies.

**CPA plausibility — ask before creating.** The CPA drives every threshold, so check each platform's `cpa` before the design confirmation. Flag it when either holds:

- the CPA is below **$10** per conversion (orders or new customers, whichever the test measures), or
- `threshold_at_floor: true` while a CPA exists — the CPA is too low to move the threshold off the platform minimum.

A flagged CPA is a question, never a stop: real low CPAs exist. Ask once, in the same closing line as the design confirmation, naming the platform, the CPA and where it came from:

> The CPA behind Google's threshold is $6.77 per order (last 30 days, attributed). Is that right? If yes, I'll create the draft; if not, tell me your CPA and I'll recompute the threshold first.

A different CPA → recompute that platform's threshold with the formula above, the new CPA in place of `cpa` (no re-run, no new design); to keep it: before the draft exists, pass it to analyze as `platformSpend[{ adPlatform, cellIndex, cpa }]` (the row's `cellIndex`) before creating; for a saved draft, set the shared `geoGroup.estimator.channel[i][j].cpa` and save with lift-test-create-or-update (user's yes first — references/create-update-params.md). Show the new tables, then the usual design confirmation. A user who confirms the flagged CPA has confirmed the design too; create directly.

## Step 5 — Data check note

Only when the design failed (SKILL.md Step 5, item 1), and only for `READY_WITH_WARNINGS`, `FIX_DATA_FIRST` or `ROUTE_TO_DS`, once per check — a failed round after prepare was re-run with changed inputs checks again. It goes right after the round-1 framing, before the levers; the framing and the levers don't change. Never on a design that came back (Sufficient, Insufficient or breaking a constraint) unless the user asked (below).

`statusLine`, `userMessage`, option `label`s, `changes`, `stillOpen` and `nextStep` are written for CS by the data check — keep their wording and numbers, never shorten or reword them. They come back in the `locale` passed (SKILL.md Step 5 item 1): in Chinese or English, show them as returned, never translate them; in any other language, pass `en` and translate them faithfully. Each `userMessage` already names its owner; don't add `fix.owner`.

`READY_WITH_WARNINGS` — the tier 2 `checks[]` entries:

> **Data check:** {statusLine}
> - {userMessage}
>   Options: {label} (recommended) · {label}

`FIX_DATA_FIRST` / `ROUTE_TO_DS` — the `blockers` (match `checks[].findingId`), then the tier 2 entries the same way:

> **Data check:** {statusLine}
> - {userMessage}
>   Options: {label} (recommended) · {label}
>
> The design ran on the data as it is now.

The `Options:` line only when the entry has `options`; mark the one with `recommended: true`. It is information, not a question — never ask the user to pick, never add "or wait for the data" to the closing question.

A later failed round whose check says the same as the note last shown (same `overall`, same tier 1 / tier 2 `findingId`s) gets one line instead:

> **Data check:** unchanged since the last round — {statusLine}

**On request** (the user asked about the data, SKILL.md Step 5 item 1) — the same shape for every `overall`, `READY` included; with no `checks[]` at tier 1 or 2, the `statusLine` and `summary` alone:

> **Data check:** {statusLine}
> {summary}
> - {userMessage}
>   Options: {label} (recommended) · {label}

Then continue where the flow was; if a design is on screen and no draft exists yet, the closing line is the usual "Shall I create the draft now?".

**Re-check** (the user said the data was fixed, or picked an option in their own words) — quote as returned, leave out an empty line:

> **Data check again:** {statusLine}
> - Changed: {each `changes` entry}
> - Still open: {each `stillOpen` entry}
>
> {nextStep}

Then continue where the flow was (no draft yet and a design shown → "Shall I create the draft now?"). Never list `cause`, `value`, `basis` or `pipeline`.

## Step 5 — Test period × feasibility threshold (second table)

Show this **in addition** to the design result / comparison table above — the first table keeps its native (~21-day) test period and feasibility threshold; this second table shows how the threshold moves with the test length so the user can pick the shortest sufficient length.

Read each period's threshold from analyze's `feasibilityThreshold`: `rows[k].byLength['14' | '21' | '28'].perDay` per platform, `sufficientByLength[N]` for whether every platform clears on current spend. A custom length → compute it with the formula above (Which number is the threshold).

Rows: 14 / 21 / 28 days. "Clears it?" = the pass rule above (current spend, or the user's budget when one is in play, ≥ threshold × 0.95), per platform; with several platforms, show one threshold per platform and a length clears only when every platform does.

> Test-length options — how the daily threshold moves with duration:
>
>

|Test period|Feasibility threshold|Your $933 / day|
|---|---|---|
|14 days|$1,530 / day|✗|
|21 days|$1,250 / day|✗|
|28 days|$1,080 / day|✗ — closest|

> ★ Recommended = **the user's stated test length if they gave one** (say whether it clears; if it doesn't, name the shortest length that does as the alternative). Otherwise the **shortest length that clears**, chosen from **21 / 28 days** only. **14 days is shown for reference but is never the recommendation** (matches the product). If neither 21 nor 28 clears, a longer **custom length** lowers the threshold further — offer it, at the shortest length the pass rule allows — the shortest-length rule under Which number is the threshold, with its threshold from the formula. Nothing up to 53 days clears → say so. For a **total** budget a longer length never helps (references/constraints.md, Budget).
>
>

**Rules**:

- A test length the user stated as a constraint is **pinned**: ★ sits on it regardless of whether a shorter length would also clear. Only without a stated length do you pick the shortest that clears.
- 14 days is displayed but **never** the ★ recommendation — pick ★ from {21, 28, and a custom length if set}, shortest that clears.
- Custom length = any integer 14–60 except {14, 21, 28}, with test period + cooling ≤ 60 days.
- 14 / 21 / 28 come straight from the tool's `byLength` while the method and CPA are the design's; any other length — or every length, once the method or a CPA changed — is computed with the formula from the design's row inputs (Which number is the threshold) — not a re-solve, and never a scaled `perDay`.
- Never show MDL in this table.

## Step 6 — Solve loop, round 1

> At your current spend (~$1.8k/day), 4 weeks won't be enough to detect a meaningful result — we'd need about $2.5k/day, so you're roughly $700/day short.
>
> Options:
>
> - **Raise daily spend to ~$2.5k**, keep 4 weeks *(breaks your $3k/day cap? no — fits)*
>
> - **Test a larger geo footprint** — the 10% bracket puts more orders on each side and drops the threshold to ~$1.7k/day, which your current spend clears
>
> - **Extend to 6 weeks** at current spend *(breaks your "finish by July 15" constraint)*
>
> - **Reuse your Google test's geos, starting after it ends Apr 18** — gives back 9 DMAs (~14% of orders), threshold drops to ~$1.9k/day, at the cost of waiting three weeks to start
>
> - **Proceed as-is** — the result may come back inconclusive
>
> Which way do you want to go?
>
>

## Step 6 — Solve loop, round 3 opening

> Last pass before I hand this to Data Science — at the 10% bracket and 6 weeks, the threshold is ~$2.1k/day against your $1.8k/day. The remaining lever is your geo exclusions: New York and LA together are ~18% of your orders.
>
>

## Step 6 — DS hand-off

> I've hit the limit of what I can design here. Here's the full picture for Data Science:
>
> **You asked for**: Meta lift test, tactic level ("Prospecting"), finish before July 15, under $3k/day, New York and LA excluded **Resolved**: US / DMA level · DTC + Amazon · Orders · PTM
>
> 1. Default geo size, 4 weeks → threshold $2.5k/day vs. $1.8k/day available — $700/day short
>
> 2. 10% geo size, 4 weeks → threshold $2.2k/day — still $400/day short
>
> 3. 10% geo size, 6 weeks → threshold $2.1k/day — still short, and past the July 15 deadline
>
>

> **Blocker**: available spend can't clear the feasibility threshold within your deadline without dropping the geo exclusions.
>
> Data Science can look at whether a different design or a longer horizon gets you a readable result.
>
>

Then the CS task preview — ask once and end the turn. **The Test line goes first, bold** — the user must see which test the task is filed against:

> **🧪 Test: none yet — a new Lark group will be opened for this task**
>
> I can file this as a task for Data Science and open a Lark group for it:
>
> | | |
> |---|---|
> | Title | [Lift Test] Meta Prospecting 2-cell: no feasible design |
> | Team | Data Science |
> | Priority | P0 |
> | Account | Acme (100001) |
> | Description | *(the exact text that will be filed, verbatim — not "the summary above")* What was asked: … What was resolved: … What was tried: … Blocker: … |
> | Lark group | Your CSM · you · the Lift Test team · CS triage |
> | Also add | None — name anyone else from WorkMagic you want in it |
>
> Shall I file it?

About an existing test (`liftTestGroupId` passed — solve-loop.md, Filing it), the Test line names it and, for a 2-cell test, the Lark group row changes — no new group, no default members, nothing in "Also add":

> **🧪 Test: #1236 20260601 - Snapchat - 10% DTC Orders — the task goes into this test's experiment group; no new group**
>
> | Lark group | This test's experiment group (members unchanged) |

The Description row carries the exact `description` you will pass to cs-task-create, word for word — the user is confirming what gets filed, so a pointer to "the summary above" is not enough.

Default members come from solve-loop.md ("you" only when the user is a WorkMagic employee); the server adds them — don't put them in `inviteEmails`. Only names the user adds go there (WorkMagic emails only). After the user's yes, call cs-task-create, then:

> Filed — Data Science has it. Ticket: [taskUrl, or ticket #todoId] · they'll follow up in the Lark group: [chatShareUrl]

Posted into the test's experiment group (`groupReused: true`):

> Filed — Data Science has it, in the test's experiment group 【[chatName]】 (no new group). Ticket: [taskUrl, or ticket #todoId]

The ticket is `taskUrl` when the tool returns it; otherwise give the returned `todoId` as the ticket number — never build a link from it. Give each one only when its field came back (`todoId` and `chatShareUrl` are returned to WorkMagic employees only) — never invent one; drop a missing link and its label.

Duplicate:

> This one is already with the team — an open task covers the same problem, so I didn't file a second one.

Group not created:

> Filed — Data Science has the task. The Lark group couldn't be created; the team can open it from the task.

Declined:

> No problem — the summary above has everything if you want to pass it on yourself.

## Step 7 — After the design confirmation

Create only once the user has confirmed the design. Their "yes" / "go" / "looks good" — or a pick from the tables ("use LTM", "make it 28 days") — is the confirmation; create directly, in that turn, and reply with the template below. No further question — the yes or the pick is the confirmation.

> Creating the draft with LTM, 28 days.

Then create, and reply in the same turn:

Single cell:

> Draft created: [draft link]

Created with `larkGroupId` (the 🔁 default, not declined):

> Draft created: [draft link] — Task group 【[name]】 is now its experiment group; no new group was created.

> Start date isn't set — pick it when you schedule. One thing to know: your Google test runs through Apr 18, so starting after that keeps the two clean.

When the design was generated for a later start (`restrictStartTime` saved), say it as a firm floor instead:

> Start date isn't set — it can be any day from Apr 20 on. This design reuses geos your Google test frees up on Apr 18, so an earlier start isn't possible without a new design.

Multi-cell — still one draft, with the cells named:

> Draft created with both cells — Meta Ads and Google Ads, sharing one reference group: [draft link]
>
> Start date isn't set — pick it when you schedule.
>
>

Updating an existing draft:

> Updated your existing draft rather than making a new one: [draft link] — the geo exclusions and the 6-week period are in.
>
>

## Step 8 — Design deck

Straight after the draft, in the same turn — no question in between:

> Draft created: [draft link]
>
> Building the design deck now — a few minutes.

Deck filed — send the link the deck skill returns, never the deck's contents retyped:

> Design deck is in the client's Drive: [Slides link] (Lift Test Design folder).

Deck rebuilt after a draft update — the deck skill replaced the test's existing file:

> Design deck updated in place: [Slides link] — same link as before, nothing to re-share.

The deck skill found edits someone made in Slides since the deck was filed (it wrote nothing):

> [Name] edited the design deck in Slides on [date]. Updating it replaces those edits (they stay in the Slides version history). Update it anyway?

If the deck skill returned a local file and the folder instead of a Drive link:

> Design deck built: [file name]. It goes in [folder link] — the upload is still to do.

The user opted out ("draft only", "no deck for now"):

> Draft created: [draft link]. Skipped the design deck as you asked — say "design deck for draft [N]" when you want it.

Surface without the deck skills (MCP-only):

> Draft created: [draft link]. The design deck is built in Claude Code / Cowork with the wm-cs plugin — run it there on this draft.

Deleting a draft — the confirmation names the deck files that go to Drive trash with it:

> Delete draft [N] ([name])? Its design deck goes to Drive trash too: [file name(s)].

If the deck skill refuses the draft, relay its reason and the choice the user has to make. Don't work around it, and don't build slides by hand. What goes into the deck — pages, figures, labels — is the deck skill's, not this skill's.

## Out-of-boundary response

> Geo lift can't isolate creative-vs-creative effects — it measures the incrementality of spend on a channel, tactic, or campaign, and a geo split doesn't separate which creative drove the difference.

> This needs Data Science — they'll want the full picture, including the Meta tactic-level piece, before advising on either part. I can file it as a task for them:

Then the hand-off summary and the CS task preview (Step 6 — DS hand-off), titled for the ask, e.g. `[Lift Test] Creative A vs. B test: outside skill scope`. Ask once and end the turn; file on the user's yes.

## Never output

- Internal field names (holdoutPct, experiment_days, MDL, facebookMarketing, attr_model_name)
- ISO timestamps in conversation ("testStartTime: 2026-06-01T00:00:00Z")
- Long-form PTM-vs-LTM lectures
- Six technical questions at once
- A start-date question
- Vague gaps ("a bit short", "might not be enough") — always numbers
