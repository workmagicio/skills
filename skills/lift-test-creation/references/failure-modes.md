Complete catalog. The top 9 most-violated are inline in SKILL.md §9 CRITICAL; the rest live here.

## On the either/or structure

❌ **Offering only the platforms with spend** — the list is every `adPlatforms` entry available for the country and level; spend is a reference column (StackAdapt with no spend data is still a choice)
❌ **Putting a named platform in as `other`** or swapping in a different one — match it in `adPlatforms`; missing → the Data Scope step
❌ **Adding to the Data Scope without the user's yes**, with mode replace, or with more than the one platform asked for
❌ **Offering a platform outside its `supportCountry` / `supportTestLevel`** (e.g. TikTok in Spain) — say where it can run instead
❌ **Putting TikTok and another platform in one UK / France / Germany test** — TikTok is city-only there, the others postcode-only; offer two tests (SKILL.md §4.D)
❌ **Putting Google and Meta / Reddit in one Spain test** — Google is by province there, Meta / Reddit by postal code; offer two tests (SKILL.md §4.D)
❌ **Not saying that AppLovin has no Campaign Management Key** — offering it as automatic, or letting the design come back manual without the reason (SKILL.md §4.D)
❌ **Asking for the AppLovin Campaign Management Key in chat**, or trying to set it — the client adds it at `settingsUrl`
❌ **Refusing a tactic-level AppLovin test because the key is missing** — it's a notice, not a block
❌ **Reading an empty AppLovin campaign list right after the key was added as "no campaigns"** — they appear after the next sync
❌ **Passing `geoLevel: "postcode"` for TikTok in the UK / France / Germany**, or `"city"` for any other platform — leave geoLevel unset; prepare derives it
❌ **Saying TikTok can't be tested in the UK / France / Germany** — it can, at city level (counties / departments / Kreise)
❌ **Saying Google can't be tested in Spain** — it can, by province
❌ **Swapping a test's platform with a hand-built create-or-update body** — use lift-test-replace-platform (SKILL.md §5.6)
❌ **Re-estimating CPA / spend, re-running the design or rebuilding the deck after a platform swap** without the user asking — only the platform fields change
❌ **Keeping the old platform's accounts / campaigns** on the new platform, or **dropping them without asking** — the user picks the new platform's targets (or "set later")
❌ **Changing the platform of a test that has started or ended** — only draft or scheduled
❌ **Asking for a CPA for an imported platform that has spend** — its CPA comes from the warehouse like any platform's
❌ **Setting, editing or stripping `adPlatformName` by hand** — the tools set it from the Data Scope for imported platforms
❌ **Asking for a platform when the user gave a cell count** — the cell count is enough
❌ **Picking platforms or tactics for the user** when they only gave a cell count
❌ **Asking for a cell count when the user gave a scope** — derive it
❌ **Silently splitting two platforms into two separate tests** when the user asked for one test — or silently merging them when they asked for separate ones
❌ **Building a 6-cell test** instead of routing
❌ **Putting things the user wants measured separately into one cell** (or splitting things they asked to measure together)
❌ **Calling lift-test-design-prepare with the old flat `adPlatform` + `impactCampaignInfos`** — it takes `testChannel`, grouped by cell (one array per test cell)
❌ **Calling lift-test-design-prepare after Step 4** — prepare runs in Step 3; the concurrency row the user confirms comes from it
❌ **Using lift-test-impact-campaigns for tactics** — tactics come from tactic-list
❌ **Passing “UK” as the country** — the code is `GB`; and non-US countries are postcode only, except TikTok in the UK / France / Germany (city only)

## On constraints

❌ **Parsing the scope and missing the constraint in the same sentence** ("Meta tactic test under $3k/day" → building with no budget ceiling)

❌ **Not reading constraints back in Step 4** — an unread-back constraint is a dropped constraint

❌ **Silently relaxing a constraint to make the design solve** — especially geo exclusions and concurrency

❌ **Misreading budget units** (treating a total as daily, or vice versa)

❌ **Inventing a constraint the user never stated**

❌ **Adjusting the user's CPA estimate yourself** to reach feasibility — it's a lever only the user can pull

❌ **Dropping a constraint on a re-solve** — constraints survive every round

❌ **Interrogating the user constraint by constraint** — one open ask at the end of Step 4, not six questions

❌ **Omitting the open constraint ask** from the Step 4 summary

❌ **Re-raising the open ask** after the user has said there's nothing else

## On thresholds

❌ **Scaling a threshold instead of computing it** — taking a `perDay`, `minimum_daily_budget_required` or a number from earlier in the chat and multiplying it by √(D / N) or a CPA ratio. Every threshold not in `byLength` is computed from the raw row inputs (cpa, r, mdl, D = experimentDays) with the formula in references/output-templates.md
❌ **Using the draft's `testLength` as D** — D is `experimentDays` (the length the design was solved at); N is the length you want
❌ **A computed number that differs from `byLength` at 14 / 21 / 28 / D** (same method, same CPA) — the tool's number is right; quote it
❌ **Quoting `byLength` after the method or a CPA changed** — it holds the tool's method and CPA; with the other method (a PTM design run as LTM) or a user's CPA, recompute every length, 14 / 21 / 28 included
❌ **Rescaling a saved draft's threshold** — it is already at the draft's test length. A 25-day draft showed $10,494/day on its setup page; scaling that again by √(21 / 25) gave the CSM $9,619/day, and the chat then told them to quote the "21-day" figure to the partner
❌ **Explaining a mismatch with the setup page by guessing** ("it may not have been re-saved") — the setup page is right; quote `feasibilityThreshold` and say so; if the figure being compared is older, compare the CPA first
❌ **Reading `minimum_daily_budget_required` or `expected_daily_spend` from geoGroup / testChannel as the number to show**

## On the solve loop

❌ **Picking the lever for the user** and re-solving
❌ **Offering levers without numbers** ("you could try a bigger footprint")
❌ **Repeating the same lever list** with unchanged figures and calling it a new round
❌ **Running a 4th round** instead of routing to DS
❌ **Routing to DS without the handoff summary**
❌ **Calling cs-task-create without showing the preview and getting an explicit yes** — or in the same turn the preview is shown
❌ **Calling cs-task-create twice** for one hand-off, or retrying after a failure the user didn't ask to retry
❌ **Passing `liftTestGroupId` when no test exists** — a design that failed during creation has none
❌ **Filing against an existing test without the 🧪 Test line on the preview** — or passing a `liftTestGroupId` other than the test named there
❌ **Reusing the Task group without the bold 🔁 line in the design confirmation** — the default must be visible so the user can decline it
❌ **Passing `larkGroupId` after the user declined the reuse** — "separate group" / "don't use that group" means create without it
❌ **Showing the 🔁 line on a multi-cell test, or passing `larkGroupId` for one** — it gets no experiment group; both groups stay separate
❌ **Making up a `larkGroupId`** — it comes only from cs-task-create's `taskGroup.id` in this conversation or a pasted `Task Group: id: …` line
❌ **Saying the task / group exists before the tool returns**, or inventing a group link the tool didn't return
❌ **Not saying which round you're on** from round 2 onward — the handoff should never be a surprise
❌ **Not offering proceed-as-is**, or re-litigating it after the user picks it
❌ **Treating a user-initiated scope change as a consumed round**
❌ **Building a draft after an exhausted loop**

## On the boundary

❌ **Attempting a creative test** with a geo design
❌ **Approximating a non-standard metric** with the nearest registry metric without saying so
❌ **Half-building an out-of-boundary request** "to save progress"
❌ **Building the in-scope half** of a request that also contains an out-of-boundary ask — the whole request goes to DS
❌ **Promising what DS will do or when**
❌ **Filing a CS task for a product limit the user can fix** (unsupported country, past start date, Not-ready channel) — ask them to change the input instead

## On mandatory asks

❌ **Re-asking fields the user already specified**
❌ **Asking for a start date** — it is never asked
❌ **Asking more than 1–2 questions in a turn**

## On defaults

❌ **Hard-building with defaults when the user gave almost nothing** — one structure question first
❌ **Overriding the user's preference without surfacing it** (user picks LTM, system flips to PTM)
❌ **Not defaulting sales channels to all selected**

## On internal terminology

❌ Using PTM / LTM **without a brief inline explanation on first mention** — first use should be e.g. "PTM (pause-to-measure — pause Meta in a subset of geos to measure lift from removed exposure)"; after that the acronym alone is fine
❌ **Method-incorrect treatment-side labels** — PTM treatment side → **"Holdout group"** (ads paused here); LTM treatment side → **"Exposed group"** (new spend introduced here); reference side, any method → **"Reference group"**. Never label an LTM treatment side "Holdout group". Never invent "Treatment group".
❌ **Asking the user to fill holdoutPct / experiment_days / MDL**
❌ **Showing facebookMarketing / attr_model_name** in the summary
❌ **Exposing internal field labels** ("Test DMAs", "Control DMAs") — use "Holdout group" / "Reference group"
❌ **Using "Geo coverage" or "Expected daily spend"** — use "Geo size" and "Feasibility threshold"
❌ **Reporting the design result as prose** instead of the table — or omitting the treatment geo list, the geo count, or the spend comparison
❌ **A feasibility threshold without a specific number** ("auto-calculated", "within range", "~$2k-ish") ❌ **Listing the reference group's geos** — the design picks it, not something the user manages ❌ **Listing `geo_group.test` names as the Holdout / Exposed group** — `test` is the Reference group; the treated geos are `display_groups.treated[i].geo_names` (fallback `geo_group.control[i].name`) — in the table and in every sentence outside it (output-templates.md, Step 5) ❌ **Including MDL in design output**
❌ **Exposing raw internal fields — `design_id`, `minimum_detectable_lift`, `factor`, the design `task_id`** — never surface these in chat; they are internal design-engine fields / async tokens, not user-facing values.
❌ **Printing the design `task_id` in a handoff or progress note while a solve is still running** — don't paste it for the user to "hold" or feed a background run; keep it internally and resume polling yourself.
❌ **Re-submitting lift-test-design while a solve is still running** — when the platform refuses another design-result call in the same turn, write one progress line and poll again; never resubmit the design, never hand the solve to a background automation
❌ **Describing the setup method (Automatic / Manual) while the user is choosing a design** — the design tables carry test period, geo size, threshold and spend; setup appears once, in the Step 7 handoff
❌ **Relaying analyze's "What date would you like the test to start?"** — the tool text asks; this skill does not. Leave the start date unset unless the user volunteered one (§4.D)
❌ **Quoting a floor-derived cost as a CPA** — when a platform's `expect_cpa` exists only because the threshold sat at the floor (no measured CPA, `threshold_at_floor: true` with `cpa` null), it is an artifact: never present it as cost per incremental order in chat, handoffs or decks; say the cost can't be estimated from recent spend
❌ **Treating `minimum_detectable_lift` as MDL** — `minimum_detectable_lift` is NOT MDL; it may be used in internal step calculations, but never use it as the MDL value or present it as such

## On time

❌ **Treating a deadline as a start date** ("finish before July 15" → start = July 15)
❌ **Treating a duration as a deadline** ("run for 4 weeks" → a fixed end date)
❌ **Hard-building with a past date**
❌ **Inventing a start date** because one is missing

## On geo

❌ **Offering to remove a geo "from the test entirely"** — a per-test exclude only keeps it off the treatment side; say that instead of asking
❌ **Returning a design that puts a geo on the treatment side the user asked to keep off it** without saying so
❌ **Offering the user control over the reference group** — they don't manage it
❌ **Dropping a geo the user asked to exclude**
❌ **Misresolving an ambiguous geo name** — clarify, don't guess
❌ **Not surfacing the order-volume cost** of excluding a top-5 geo

❌ **Omitting the account geo settings row** from the Step 4 table, or presenting it as something the user can change in this flow

❌ **Letting a user-named geo vanish** because the account excludes it, instead of saying so

## On concurrency

❌ **Auto-excluding draft-state tests** — only scheduled, executing and active
❌ **Not telling the user their geo pool was reduced** by a running test
❌ **Relaxing concurrency silently** to make a design solve
❌ **Allowing simultaneous overlap involving a treatment group** — that reuse is only ever sequenced, on a start date after the other test ends (reference × reference overlap is fine)
❌ **Passing holdout_pct as a prepare argument** — prepare has none; change only `suggested.holdout_pct` inside the scan result

❌ **Offering sequenced reuse without naming the delay** — the gain and the wait go in the same sentence

## On mid-flow modification

❌ **Re-running design silently after a user-requested change**
❌ **Partial updates** — platform changed but derived fields not refreshed
❌ **Making the user redo the whole flow from scratch**

## On the data check

❌ **Treating the data check as a gate** — asking whether to wait for the data, adding "or wait until it's fixed" to the design confirmation, holding the design back until the check returns, re-running or offering to re-run the design because of it, or warning again after the draft is created. It is a note shown once when the design failed, or when the user asks (SKILL.md Step 5, item 1); the flow is exactly as without it.
❌ **Calling it on a design that came back** — Sufficient, Insufficient or breaking a constraint — when the user didn't ask; or calling it again when prepare wasn't re-run (an analyze-only lever, a re-poll). The other way round is wrong too: prepare re-run with changed inputs and the design failed again → check again; don't reuse the earlier result.
❌ **Reading "yes" as picking an option** — a "yes" to "Shall I create the draft now?" creates the draft; it doesn't answer the data check's `options`.
❌ **Rewriting its texts** — `statusLine` / `userMessage` / option labels are CS wording; shortening them, adding `fix.owner`, or listing `cause` / `value` changes what CS sees.

## On the final draft

❌ **Creating the draft without asking "Shall I create the draft now?"** — including creating it in the same turn the design returns. The design confirmation is a required gate; create only after the user says yes.
❌ **Waiting to be asked for the design deck, or asking "do you want a deck?"** — after a new draft the deck is built in the same turn; only an explicit opt-out skips it
❌ **Deleting a draft and leaving its design deck in the client's Drive** — when this skill deletes a draft, its deck files go to Drive trash in the same confirmed step
❌ **Continuing to ask after the user has already picked a design** — their pick (LTM, a test length, a trade-off point, "proceed as-is") *is* the confirmation; create directly, don't re-ask.
❌ **Double-confirming the config** — asking the user to confirm the full configuration a second time after Step 4. Step 4 is the only full-config gate. "Shall I create the draft now?" after the design is the required design confirmation, not a double-confirm; Step 7 calls create once the user approves the design.
❌ **Inheriting an earlier test's setup** — copying the platforms, level, targets or cell structure of a test discussed earlier (or of a pasted thread / draft link) into a new test without it appearing in the new Step 4 table
❌ **Skipping the Step 4 table** — because the user said "nothing else to factor in", because an earlier test already had the answers, or because a split / redesign "is the same test"
❌ **Leaving the test level to prepare's default** — a level the user never stated is asked at Step 4; "tactic: (none)" in the summary means the Default tactic and must be written as such
❌ **Creating the draft on an implausible CPA without asking** — a CPA below $10 per conversion, or a threshold at the platform minimum while a CPA exists, gets one confirmation question first (output-templates.md, Step 5)
❌ **Field labels not matching the UI** — Experiment days → Test period; treatment-side labels follow the method
❌ **Omitting the start-date note** when testStartTime is unset
❌ **Writing a note into `additionalRequests`** — "Created as-is…", "StackAdapt (entered as Other)", "Manual design … frozen", a caveat or the start-date line. It files a manual-design request and holds the workflow; notes go in the reply, a custom design request goes through cs-task-create
❌ **Omitting the proceed-as-is caveat** when the user chose it
❌ **Creating a duplicate draft** when the user was modifying an existing one — update it and say so
❌ **Splitting a multi-cell test into one draft per cell** — it's one draft, one link
❌ **Going straight to schedule instead of draft** unless explicitly asked
