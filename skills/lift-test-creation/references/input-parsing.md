## Alias mapping (apply silently)

|User says|Map to|
|---|---|
|"FB", "Facebook", "Meta"|Meta Ads|
|"GA", "Google", "Goggle" (tolerate typos)|Google Ads|
|"TT", "TikTok"|TikTok Ads|
|"Snap"|Snapchat Ads|
|"Pin", "Pinterest"|Pinterest Ads|
|"ChatGPT", "OpenAI", "OpenAI Ads", "ChatGPT ads"|OpenAI Ads (`openaiAds`)|
|"AppLovin", "Axon"|AppLovin (`applovin`)|
|"Reddit"|Reddit Ads (`reddit`)|
|"Roku"|Roku (`roku`)|
|"MNTN", "Mountain"|MNTN (`mntn`)|
|"GMV Max", "TikTok GMV Max"|TikTok GMV Max (`tiktokGMVMax`) — distinct from TikTok Ads|
|"Amazon Ads"|Not an officially supported platform — use it only as listed in scan's `adPlatforms` (an imported "Others" entry, manual); not listed → Data Scope step (SKILL.md §4.D). Don't map it to another platform|
|"UK", "United Kingdom", "Britain"|country `GB`|
|"PTM", "pause", "pause to measure"|PTM|
|"LTM", "launch", "launch to measure"|LTM|

The table only maps spoken names to the canonical platform; which platforms the tenant can actually test is lift-test-scan's platform list — a name that maps but isn't in that list is not available for this account.

Spelling tolerance: "Goggle Ads", "Snapcaht" → silently corrected; surface the canonical name in the Step 4 summary.

## Cell-count parsing

|User says|Parse as|
|---|---|
|"2-cell", "two cell", "a standard test", "simple A/B geo test"|numberOfCells = 2 → 1 impact group + 1 reference group|
|"3-cell", "test two things at once"|numberOfCells = 3 → 2 impact groups + 1 shared reference group|
|"4-cell"|numberOfCells = 4 → 3 impact groups + 1 shared reference group|
|"5-cell"|numberOfCells = 5 → 4 impact groups + 1 shared reference group — the maximum|
|"6-cell" or more|Out of boundary → §3|
|"test Meta and Google"|2 impact groups → 3-cell (one cell each). Do **not** ask the user to pick the number.|
|"…a separate result for each"|one cell each, in one test|
|"…together" / "combined" / "as one"|the same cell (several platforms or targets in one cell)|
|"run separate tests on Meta and Google"|Two independent 2-cell tests — the user asked for separation explicitly|

**Ambiguity rule**: "Meta and Google" alone → default to **one 3-cell test with a shared reference group** and say so in Step 4 ("one test, two cells measured against a shared reference group — say the word if you'd rather have two separate tests"). Confirm, don't re-ask.

## Time-constraint parsing

|User says|Parse as|
|---|---|
|"starts June 1"|testStartTime = June 1 (validate: not in the past)|
|A date without a year ("May 1", "6/15")|Current year (customer-local). If that lands in the past, it is a past date — handle it as the row below; never roll it to next year silently. Echo the full date (YYYY-MM-DD) back in Step 4|
|"finish before July 15" / "ends by July 15"|**Deadline** — back-solve the start date, leaving room for the test period + cooling period. The threshold at that test period: `byLength` for 14 / 21 / 28, else the formula (references/output-templates.md, Which number is the threshold)|
|"run for 4 weeks" / "4-week test"|testPeriod target = 28 days|
|"as fast as possible"|Shortest viable test period — the shortest-length rule (references/output-templates.md, Which number is the threshold), 14 at best; flag the higher daily-budget requirement|
|Past date ("yesterday", "June 1 2024")|**Error out** — don't hard-build. Ask what they meant.|
|*(nothing said about timing)*|**Don't ask.** Leave testStartTime unset; say so in the reply that hands over the draft (Step 7 template).|

**Conflicting constraints** ("finish in 4 weeks + daily spend < $3k + Meta"): surface the conflict, don't silently drop a piece — this is the solve loop's job, not a quiet resolution.

**Budget unit ambiguity** ("under $5k" — daily or total?): clarify once, before design.

## Geo-constraint parsing

|User says|Handle|
|---|---|
|"exclude New York" with geoLevel = DMA|"New York" is ambiguous (city / DMA / state) — **clarify**|
|"exclude New York" with geoLevel = state|Parse as NY state|
|"exclude London" / "only Paris" with geoLevel = city (TikTok, UK / France / Germany)|City level is **counties / unitary authorities (UK), departments (France) or Kreise (Germany)**, not towns. A name that **is** a unit passes as-is ("Paris" is a department, "Greater London" a county). A town that isn't a unit ("London", "Lyon", "Manchester") → **ask the user which unit(s) they mean before calling prepare**, offering the likely ones (London → Greater London; Lyon → Rhone; a metro area may span several units, e.g. Paris + Hauts de Seine + Seine Saint Denis + Val de Marne) — never swap in a unit silently. Unsure whether a name is a unit → pass it; prepare's error lists "Did you mean" units to offer. In Germany a district-free city and the Landkreis around it can share a name (e.g. Augsburg): the name alone is refused and the suggestions come as "Augsburg (code)" — ask which one (or both) and pass that form|
|"exclude Madrid" / "not Barcelona" in Spain|Spain's geo units are the 52 provinces, keyed by the **2-digit postcode prefix** (28 = Madrid, 08 = Barcelona, 46 = Valencia). Pass the 2-digit code — a province name or a full postcode is **not** resolved and would be silently ignored. Unsure of a code → ask the user, never guess.|
|"exclude Texas, Florida, Arizona"|locationSetting = exclude + [TX, FL, AZ]|
|"only run in California"|locationSetting = include + [CA]|
|A geo not in the geo reference|Error out, list closest candidates|
|Anything about which geos get paused / excluded|→ references/constraints.md (a per-test include / exclude binds the treatment side only)|

## Constraint detection

A constraint is any user statement that narrows the design space. Detect and record all of them in Step 1 — the most common regression is parsing the scope and missing the constraint riding along in the same sentence.

|Signal|Constraint type|
|---|---|
|"$", "budget", "spend", "can't go above"|Budget|
|"weeks", "days", "by [date]", "fast"|Test period|
|"CPA", "cost per acquisition", "we run about $X per order"|CPA estimate|
|"holdout", "pause", "% of orders", "how many DMAs"|Treatment geo size|
|"exclude", "only", "avoid", "don't pause", named geos|Geo constraints|
|"other test", "already running", "scheduled", "draft #"|Concurrent-test requirements|
