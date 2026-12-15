# Choose model

## What it does

First ask what they treat as the source of truth when they optimize ads today. That answer decides the path; then have the user **choose one daily attribution model**:

| Source of truth | What gets compared | Then |
|-|-|-|
| **Ad platforms** (platform-reported) | The default recommended model **vs** the platform's own number. Parity first: WorkMagic's synced platform number, confirmed by the user against their dashboard (never ask them to look it up). Then the default model side by side, the difference explained by how each gives credit — triangulation: iDDA, with their own most recent lift test on that channel as the evidence; MTA only: DDA | Step 6 |
| **Third-party MTA / GA** | Their tool's model **vs** the closest WorkMagic model, same window and date basis (the third-party-reconciliation skill). No default-model number in this comparison | Before Step 6, explain how the default model works (short version), then Step 6 |
| **Shopify / blended only**, or **"I'll go with WorkMagic's recommendation (<default model>)"** | Nothing | Explain how the default model works, then Step 6 (confirm) |

Never reconcile a rule-based number to iDDA step by step.

 After the choice, record it and, for iDDA, propose calibration settings. Views and goals in the chosen model are set up in Build routines.

Two things are load-bearing:

- **The user chooses.** You explain and recommend; you never pick the model, and never presents the default as "the right answer" to someone who doesn't accept it.
- **Any choice works.** Never change settings to make WorkMagic match another tool.

## Preconditions

| Check | If not met |
|-|-|
| Fact reconciliation done for the platforms behind the numbers being compared | Don't explain model differences for those numbers. Finish fact reconciliation first |
| Comparison period clean for those platforms: no day with zero or sharply partial spend (a monthly line within 2% can still hide one) | Back to the fact-reconciliation skill for that platform before comparing |

## Inputs

| Input | Source | Default |
|-|-|-|
| Client type | Progress record | — |
| Where they look today | Account profile (previous tool, inferred), confirmed in Step 1 | — |
| The 1–2 numbers they check most | Ask, prefilled from the old tool's reports where known | Each must be a number: channel + metric + period + the value they're used to + where it came from. "ROAS looks off" isn't one yet — ask until it is |
| Which channels have a lift test (triangulation only) | `lift-test-list` | — |

## Before Step 1 — say how this part goes

Open with what this part is for and how it goes, in three numbered steps — understand their current source of truth · compare WorkMagic with what they use today (so they can move to WorkMagic knowing how its numbers relate to theirs) · they choose the model, and any choice works — then ask the first question in the same message. Once they answer, say in one or two sentences what step 2 means on their path. Wording: card 5 in references/cards.md.

Ask the questions in Steps 1–2 (and the old-tool settings and data request in the third-party-reconciliation skill) **one at a time**, each opened with one or two sentences on why it's asked. Never send them as one form.

## Step 1 — Ask for their source of truth, then branch

Before anything else, find out which numbers the client treats as the source of truth when optimizing ads. The branch decides what runs next, how to explain, and which model is closest.

1. Start from the account profile. The previous tool may already be inferred from landing-page parameters on the pixel (e.g. `tw_source` / `tw_adid` → Triple Whale; `nbt` / `nb_klid` → Northbeam).
2. Ask in one question, with what was inferred or confirmed earlier as the first option: *"When you optimize your ads today, which numbers do you treat as the source of truth?"* Options: the known tool · ad platforms (Ads Manager, Google Ads…) · Shopify or blended numbers only · I'll go with WorkMagic's recommendation (<default model>). Anything else comes through the card's free-text answer. When no tool was inferred, the last option is **Another tool** (Triple Whale, Northbeam, GA…) with a field for its name.
3. If they use more than one, the primary source is the one whose numbers go to the budget decision. The others are context only.

| They look at | Branch | What runs |
|-|-|-|
| No attribution model (Shopify / MER only), or "I'll go with WorkMagic's recommendation (<default model>)" | **No model** | Nothing to compare against, so skip Steps 2–5. Explain how the default model works and go straight to Step 6 |
| Third-party MTA (Northbeam, Triple Whale, …) or GA / Amplitude / Converge | **Third-party** | Steps 2–3 here, then the third-party-reconciliation skill (closest model, comparison, explanation); then explain how the default model works and go to Step 6 |
| Platform-reported (Ads Manager, Google Ads, …) | **Platform-reported** | Steps 2–7 here. Their number is WorkMagic's synced platform-reported number; it's compared with the default model. The closest model (offered in Step 6) is Platform-reported (Ads page) |

Record the branch and the primary source in the progress record.

## Step 2 — Pin the numbers and the period

- **Numbers**: 1–2. Prefer the one that goes to their boss or drives budget. If the user lists more, ask which one matters most and compare that first; offer the rest afterwards only if they ask. One well-explained number builds more trust than five rushed ones.
- **Period**: the last full 30 days that have matured (period end + attribution window ≤ today). If a number the user named has its own period, use that.
- **Scope**: one sales platform per row. Never mix Shopify and Amazon in one number.
  - **Third-party branch: DTC only.** Old tools (Northbeam, Triple Whale, GA, …) measure the DTC site only. Measuring Amazon and other marketplaces is WorkMagic-only, so there's nothing to compare against: compare WorkMagic's DTC numbers with the old tool's. If it comes up, mention marketplace coverage as something WorkMagic adds, not as a gap.
  - **Platform-reported branch: DTC and marketplaces.** Compare each sales platform with the ad platform that reports on it — e.g. Meta or Google vs WorkMagic DTC, Amazon Ads vs WorkMagic Amazon. Never compare an ad platform's number with a sales platform it doesn't report on.
- **Metric**: the one they quote. If they say ROAS, ask which (DTC or blended) once.
- **Options offered** (card 5, question 2): up to three platform + metric pairs, plus Something else. Rank platforms by the last 30 days' spend. Leave out platforms that aren't valid for the branch (third-party: ad platforms that sell only on marketplaces, e.g. TikTok GMV Max, Amazon Ads) and platforms that aren't reconciled. When the progress record can't be read (e.g. no account records yet), also leave out platforms whose attribution readiness is not optimal or not ready, and say so. One platform may appear with two metrics (e.g. ROAS and CAC) when the client's lift tests or goals point to both.
- **Period when the old tool's window isn't known yet** (third-party: the period goes into the data request, before the settings are asked): the latest 30 days ending at least 20 days before today. That has settled for any window up to 20 days; a longer or lifetime window becomes the window bridge step, and the period stays.

## Step 3 — Pick the models to compare

### Default recommendation, by client type

| Client type | Default recommended model | Why |
|-|-|-|
| Triangulation | **iDDA** | Has lift test results, so iDDA is calibrated to incrementality |
| MTA only | **DDA** | No lift test yet, so iDDA isn't available. Switch to iDDA once a lift test is done and iDDA is produced |
| Package without DDA | **Last Paid Click** | DDA isn't in the package |

The default depends only on what the client can use, never on what they used in their old tool. The old tool decides the closest model, not the default.

### How the default models work

Source: methodology-faq knowledge base (attribution model comparison, iDDA calibration), client-safe parts only. Used in Step 5, Step 6 (No model branch) and whenever the user asks how a model works.

**Short version, for chat:**

- **DDA**: looks at every touchpoint on each customer's path and splits the credit for the order across them, by how much each one tends to matter before a purchase. A view without a click counts for less than a click. It shows what's *associated* with your sales.
- **iDDA**: starts from the same journeys, then reweights the credit using your own lift tests, so each channel's credit reflects what it actually *caused*.
- One line, if they want just one: *DDA shows what's associated with your sales; iDDA shows what caused them — your lift tests are what get you there.*

**Longer version, when they ask for more** — use only the points their question needs:

| They ask | Say |
|-|-|
| How the models differ | A ladder. Rule-based models (last click, any click, platform-reported) follow a fixed rule and move with tracking. DDA splits credit across the whole journey with machine learning, but stays correlational. iDDA is corrected by your lift tests — the number to make budget decisions on |
| Is iDDA a multiplier on DDA? | No. It's a model-driven reweighting based on what your lift tests measured, not a fixed multiplier |
| Why iDDA and DDA differ on a channel | By design once you've tested. Channels that collect clicks but drive little extra (e.g. branded search) tend to come down; channels that drive sales without many clicks (view-heavy) tend to come up. The gap is the calibration working |
| Why one test moved my other channels too | Channels share credit on the same orders, and the total doesn't change. Proving one channel's real impact moves credit to or from the channels it overlaps with |
| Why numbers restate | Two kinds: small day-to-day settling as conversions mature (normal), and a step change when a lift test result is applied (by design). Which past dates change depends on the calibration settings (Step 7) |
| Is an old test still valid? | A test is a snapshot. Real impact drifts as spend, creative and season change, so retest the big channels about quarterly. Without a recent test, iDDA drifts back toward DDA |
| Channels with no clicks (CTV, audio, OOH) | Measured mainly through the relationship between spend and sales; where a platform sends view data, impressions are matched to orders too. Marketplace sales (Amazon, TikTok Shop) use a separate halo model |
| (MTA only) Why don't I have iDDA? | iDDA opens up once you've run a lift test. Until then the numbers show what's associated with your sales; one test turns that into what caused them |

**Don't say** (internal only, or not confirmed):

- How the reweighting works inside (per order, how weights are normalised), or that DDA and iDDA are separate models for DTC.
- Any accuracy figure for DDA or iDDA vs lift tests, or the internal calibration and staleness thresholds.
- Which platforms send full view logs.
- Why a specific channel drops near zero under iDDA — not until the algorithm team confirms it.
- That a channel which tested at ~0 "does nothing": no detectable lift isn't the same as no lift.
- Anything comparing a named competitor's accuracy.

Beyond these, don't improvise: say it's being checked and hand the question to DS.

### Closest to how they worked before

| Looked at numbers in | Closest model |
|-|-|
| No attribution model (Shopify / MER only) | None — the default is recommended directly (Step 6). Only if they push back: a rule-based model (e.g. Last Click, Linear) if they find the default opaque; triangulation only, DDA if they don't accept calibration |
| Third-party MTA (Northbeam, Triple Whale, …) or GA / Amplitude / Converge | Picked in the third-party-reconciliation skill (model mapping) |
| Platform-reported (Ads Manager, Google Ads, …) | Platform-reported |

If the closest model is the same as the default (e.g. an MTA-only client coming from Northbeam's default model → DDA), compare only the default and the old number, and say so.

Before recommending the closest model (any branch) — so before card 8 is shown — check:

- The model has data on this tenant (probe with a query).
- The model exists in **both** the dashboard and goal model lists — the lists differ, and the chosen model is used for saved views and goals.
- On a non-DTC sales platform (Amazon, TikTok Shop), only iDDA, DDA and Platform-reported are valid. Don't map a click model onto it; say so once.

## Step 4 — Build the comparison (platform-reported branch)

Tool: `attribution-model-comparison` (one query for all models; never one query per model); until it exists, `database-query-run` on the ad-level attribution view.

**Stage 1 — parity.** WorkMagic already syncs each ad platform's own reporting, so don't ask the user for their number. Show the synced platform-reported row for the pinned metric and period — spend, conversion value, conversions, and the metric — and ask in one question card whether it matches what they see (Yes / No, it shows something different / Not sure). On "No", ask for their number and their attribution setting, then label the gap as below.

Label each gap:

| Label | Meaning |
|-|-|
| **Definition** | Same rule, different settings: window, view-through, date basis (click date vs order date), revenue definition, timezone, scope |
| **Unexplained** | Not a definition difference → DS, with period, figures and what was ruled out. Tell the user it's being looked into. Never guess a cause |

**Stage 2 — the default model, side by side.** Only after parity. A two-row table for the pinned number: their platform's number and the default model's number (iDDA for triangulation, DDA for MTA only), same period and, where the model has one, the platform's default window.

**Before showing iDDA**, look up the channel's most recent completed lift test (`lift-test-list`, `lift-test-readout`, DTC row) for the evidence block in Step 5. Show the comparison as it is; don't hold it.

A gap that turns out to be a data issue (spend or orders don't match) isn't a model difference. Go back to the fact-reconciliation skill for that platform.

## Step 5 — Explain the difference (platform-reported branch)

**Stage 1 — parity.** One sentence: WorkMagic reads their platform's results exactly as their dashboard does. If the user said No, 2–4 numbered definition differences (window, view-through, date basis, sync timing), one sentence each, with the share of the gap where it can be measured.

**Stage 2 — why the numbers differ, by how each gives credit.** Explain the mechanisms; don't break the gap into views, clicks and a remainder.

- **The platform's own count**: credits itself in full for any purchase within its click and view windows, can't see the other channels in the same purchase (so several platforms can claim the same order in full), and counts sales that would have happened anyway.
- **iDDA** (triangulation): starts from actual store orders, follows each customer's whole path across every channel so each order is counted once and credit is shared (a view counts for less than a click), then is adjusted using their own lift tests, so a channel's credit reflects the sales it caused, not just the ones it was present for. **DDA** (MTA only): the same without the lift-test adjustment — it shows what's associated with sales; a lift test turns that into what caused them.
- **Evidence** (triangulation): their most recent completed test on that channel, in business terms — dates, spend, incremental sales on the DTC row, incremental ROAS and the confidence score — as what iDDA is built on. Don't say iDDA should equal the test result (the periods differ) and don't quote an incrementality factor.
- **Why it's the number to budget on**: every channel measured by the same rules on the same orders, each order counted once, anchored to what their own tests measured — so channels can be compared and budget moved between them. Platform numbers each use their own rules and overlap. Say "the better number to set budgets on", never an accuracy figure.

Only add a tenant-wide fact (e.g. platform-reported conversions summed vs store orders) when the data for this tenant shows it and every platform in the sum is reconciled.

## Step 6 — Ask the user to choose

Script: *"Choose the attribution model you want to use day to day. Any choice works: your views and goals will follow it."*

Options:

1. **[Default recommended model]** — iDDA for triangulation, DDA for MTA only, marked Recommended
2. **[Closest model]** — named, with one line on why it's closest to how they worked before (left out if it's the same as the default)
3. **Not sure yet**

**No model branch** (including "go with WorkMagic's recommendation"): recommend the default directly, in one question card — how the model works in two or three sentences, then "Shall I set <default> as your daily model?" → Use <default> / Not sure yet. One line on why it's the default for them (triangulation: calibrated by their lift test results; MTA only: the best model available before a lift test), and two or three sentences on how it gives credit (see How the default models work). Options: the default · not sure yet. If they push back, offer the alternative from Step 3 and, if there's a specific number they're unsure about, explain that one (triangulation: check with `lift-test-list` whether the channel is calibrated and compare iDDA vs DDA on it — the difference is the calibration; MTA only: how DDA gives credit on that channel).

**Attribution window and date type** — confirmed with the model, in the same question card (two more questions). They decide how every view and goal reads the model:

- **Attribution window**: 30 days (Recommended) / 7 days / 1 day — how far back from the order a touch can get credit. If the comparison ran on the old tool's or the platform's window (e.g. 7-day click), mark that option "same as <tool / dashboard>".
- **Date type**: Order date (Recommended; `event_date`) — sales land on the day the order was placed, so totals match the store / Click date (`src_date`) — sales are credited back to the day of the ad touch. Mark "same as <tool / dashboard>" when that's how their source reports.
- Not sure yet, or skipped → 30 days and order date, marked provisional with the model.
- Never pick a window or date type to make numbers look closer to another tool; matching it for the comparison is fine, keeping it is the user's choice.

**Third-party branch**: before the options, two or three sentences on how the default model gives credit (How the default models work, short version) and, for the channels compared, the "What changes with the default model" line from the third-party-reconciliation skill — no default-model number set against their old tool's.

Rules:

- Never choose for the user. Mark the default as Recommended, but don't pre-select it.
- A user who rejected the default without seeing the comparison may be shown it once. If they still decline, accept it and don't re-argue.
- If brand and agency look at different numbers, the choice belongs to whoever decides budget; note the other side in the progress record.

## Step 7 — Act on the choice

### iDDA

1. Hand use cases and reporting needs to Build routines (views use iDDA).
2. Calibration settings (`idda-calibration-settings-get` first). Two settings:
   - **Apply method**: Automatic (each lift test result is applied about 3 days after it's ready) or Batch (ready results are applied together on fixed dates, every N months). **Default: Automatic.**
   - **Time coverage**: Historical (the result also recalibrates past numbers, back to the test's start) or Forward (it applies from the applied-on date on; numbers before that date stay as they are). **Default: Historical.**

   **Settings already saved** (`setupCompleted`): show what's set in plain words — apply method (with the next batch date), time coverage, and any results waiting for the next batch — then one question: Keep these settings / Review them. Keep → nothing to write. Review → the two questions below.

   **Not set yet, or Review** — ask two questions (one question card) before recommending anything:

   - *"How often do you report numbers to stakeholders — on a fixed cycle (e.g. monthly or quarterly), or ad hoc?"*
   - *"How often do you run lift tests — continuously, or now and then?"* Prefill from `lift-test-list` (how many completed, since when).

   The answers pick the combination:

| | Historical | Forward |
|-|-|-|
| **Automatic** | **Default.** Occasional testers who are fine with past numbers changing. Fastest to reflect a result, most complete calibration, least stable reporting | Occasional testers who want the newest read quickly but can't rewrite history |
| **Batch** | Continuous testers who want the calibrated view of the test period and can live with restatement, as long as it lands on one known date per cycle | Continuous testers who report to stakeholders on a cycle. Most stable reporting, longest uncalibrated stretch |

   If the answers don't point clearly away from the default, keep Automatic + Historical. If the recommendation is what's already saved, say so ("I'd keep what you have").

   Say on the card, in plain words — the business implication, not the setting names:
   - **What it means**: when a new test result updates iDDA, and whether numbers already reported will change, and when.
   - **For your reporting**: the "who it fits" line from the table above, tied to their two answers (e.g. "last month's report never gets rewritten; periods before a test lands stay on the older calibration").
   - **vs the default** (when recommending something else): what Automatic + Historical would do differently — fastest and most complete calibration, but figures already shared can change whenever a test lands. When recommending the default: what they'd give up with the closest alternative instead.
   - Both settings can be changed later.
   - No setting fixes an out-of-date test: keeping each major channel's test fresh is what keeps calibration current.

   **Switching from Batch to Automatic with results waiting for the next batch**: before saving, ask whether to apply those results now or skip them (skipped results are never applied), naming the tests. Suggest applying them.

   **No answer** (the user skips or picks "No preference"): explain the options once, with a suggestion and a "keep what you have" option. Still no answer → change nothing, keep the saved settings (or the defaults, for a first setup), record it as pending, and don't ask again in this round.

   Don't state staleness rules unless product docs confirm them (`product-article-search`).

Tool: `idda-calibration-settings-set`, only after the user confirms the card.

### Another model (including Platform-reported)

Record the choice. Nothing else to set up here.

### Not sure yet

Use the closest model (the recommended alternative) for views and goals, marked **provisional** in the progress record. If there's no separate closest model — no attribution model before, or the closest model is the same as the default — use the default recommended model instead, also provisional. Ask again at the next review. Until then, don't treat Trust as complete.

## MTA-only clients

No iDDA and no lift test results.

- Default recommended model is DDA. iDDA isn't offered.
- Calibration doesn't apply. When the client later completes a lift test and iDDA is unlocked, offering iDDA is a next step after onboarding, not part of this flow.

## Outputs

1. Platform-reported branch: comparison table + numbered reasons for each of the 1–2 numbers (third-party branch: from the third-party-reconciliation skill)
2. Model choice card (default · closest · not sure yet), with the attribution window and date type
3. Calibration proposal card (iDDA only)
4. Account records:
   - Daily model (or `provisional:<model>`), attribution window and date type, who chose them, date
   - Branch and primary source
   - Platform-reported branch: for each number, the platform metric and settings, the WorkMagic equivalent in the chosen model, and the ratio between them in the comparison period (baseline for the "ratio stable for 3 weeks" check in Build routines). If the chosen model is Platform-reported, the ratio is 1 by definition: record `ratio_stable_weeks: n/a`. Third-party branch: recorded by the third-party-reconciliation skill
   - Unexplained gaps handed to DS

## Rules to keep

- Facts before models. Don't explain a number whose platform hasn't been reconciled.
- Compare by path: ad platforms → confirm the synced number, then the default model side by side, by mechanism; third-party → their model vs the closest WorkMagic model, and only a short word on the default model before the choice. Never reconcile a rule-based number to iDDA step by step.
- The user chooses the model. Never pre-select, never re-argue after a decline.
- Never tune a model, window or scope to make WorkMagic match another tool. Running a comparison with the old tool's window and date basis is fine; that's comparing like with like, not tuning. Promise that every difference is explained or looked into, never that the numbers will match.
- Unknown old-tool settings stay unknown. Unexplained gaps stay unexplained.
- Business language: model names as shown in the UI (iDDA, DDA, Last Click, First Click, Linear, Any Click, Platform-reported). No tool names or internal settings names in chat.
