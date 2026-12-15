# Legacy report migration

## What it does

Rebuild the reports the client used every day in their old tool (Northbeam, Triple Whale) inside WorkMagic, so switching off the old tool doesn't mean losing their routine. Justin reads each report, translates it into WorkMagic terms, and builds the ones the user picks, in the form the user picks. Every rebuilt report uses the daily model chosen in Trust — this file rebuilds the layout, not the old numbers.

## When it runs

- Third-party branch only, inside the Saved views step of the onboarding-build-routines skill, when the user picks **Build from my old reports** over **Build from recommended use cases**. The old tool is already known from the choose-model skill Step 1.
- Also when the user asks on their own ("Can you rebuild my Northbeam view?", "I need my Triple Whale daily report here"), or drops a bookmark export into the chat.
- Not for GA / Amplitude reports, and not for the ad platforms' own reports — those aren't a routine the client is switching off.

## Getting the reports

The choice between old reports and use cases is offered in one message (the onboarding-build-routines skill (Saved views)). Once they pick old reports, ask: *"Which 1–3 reports do you open most in <old tool>? I can rebuild them here."* Don't offer to migrate everything; reports nobody opens stay behind.

Then, in one message, say how to get each report to you, by report type:

| Report | What the user does |
|-|-|
| Triple Whale Moby report | Share it from Moby and paste the public link (`pages.app.triplewhale.com/…`). No Triple Whale login or connector needed — the page is public (see Reading a Moby share page) |
| Anything else — Triple Whale Summary, custom dashboards, Attribution presets; every Northbeam page | Send screenshots: the full report, plus its settings panel (model, window, accounting mode) in the same message — a table screenshot alone doesn't show them |

The Triple Whale connector isn't an option to offer, and the user never needs to connect it for this: it returns data, not report definitions. If it's already connected (e.g. from Trust), check it first for Moby share links (Reading Triple Whale through its MCP) and don't ask for those links again.

A CSV/PDF export of the report also works, with a screenshot of its settings panel.

The export bookmark isn't offered for now (not tested on Northbeam or Triple Whale yet). If a user drops a bookmark export in anyway, read it as below and confirm every field.

Never ask for the client's password or a seat in the old tool.

## Reading Triple Whale through its MCP

What the Triple Whale connector can and can't give (verified 2026-11-24 on a live client; the tool names may carry a workspace prefix such as `cm-<n>-`):

| Need | Readable? | How |
|-|-|-|
| Summary page layout, custom dashboards, Attribution page presets | No | No tool or table holds them. `get-summary-kpis` returns ~600 metric values, not which tiles are shown. `pixel-attribution` takes model / window / breakdown as inputs; it can't read what the user saved |
| Moby report (artifact) definition | Only through its public share page | Find the link (step 1 below), then read the page (Reading a Moby share page) |
| Shop default model and window | Yes | `get-shop-info` → `attributionModel`, `attributionWindow` |
| The shop's custom metric formulas | Yes | `get-table-schemas` on `summary_metrics_tvf`: custom metrics are listed with their full SQL. Input for `custom-metric-create` |
| What Moby chats were about | Titles only | `moby_conversations_table`. Message text is not stored (`moby_conversation_messages_table` is metadata only) — not a source for a report's definition |

Steps:

1. `list-stores` → shopId. `get-table-schemas` on `moby_action_history_table` (columns change; check before writing SQL).
2. Find the public share links Moby created. Every query needs an `event_date` filter; the conversation id is `session_id`:

   ```sql
   SELECT session_id, created_at, title,
          arrayJoin(extractAll(action_description, 'https://pages\\.app\\.triplewhale\\.com/[A-Za-z0-9]+')) AS share_url
   FROM moby_action_history_table
   WHERE event_date >= '2025-01-01' AND tool_name = 'create_file_share_link'
   ORDER BY created_at DESC
   ```

   A link is recorded only when Moby wrote it into the action's description — many approved shares have none. Keep the latest link per `session_id`; it's the latest snapshot.
3. No row for a report the user named → ask for its public link (Getting the reports). Don't search `moby_*` further — the link isn't stored anywhere else.

## Reading a Moby share page

`https://pages.app.triplewhale.com/<id>` is a self-contained HTML snapshot, readable without a Triple Whale login. Fetch it (web fetch) and read three places:

| Where in the page | What it gives |
|-|-|
| `<base href>` | `/<id>/shops/<shop>/sessions/<moby session id>/<report slug>/` — confirms the shop and which Moby chat built it |
| First `<script>` (a JSON object, before `"rows"`) | The fixed settings: `startDate`, `endDate`, `model`, `attribution_window`, `accountingMode` / `useClickDate`, `timezone`, `capturedAt` |
| Visible text | Report title and scope line, filter controls with their options, one heading per section with its table headers (= breakdown and columns), and **Definitions and report notes**: each metric's formula plus the filters applied (e.g. ad-name contains, excluded campaigns, zero-delivery rule) |

The second `<script>` holds the metric list (`const metrics=[[key, label, formula]…]`) and the original ClickHouse SQL as templates — use it to settle a definition the notes leave open.

Ignore the embedded `rows`: they are Triple Whale's numbers, and this file rebuilds the layout, not the old numbers. A share page is the client's data on a public URL — read it for the rebuild, don't save it or pass the link on.

Fill the report spec from it (one spec per section that's a table or chart). Settings read from the page are not *Please confirm* — they're the report's own — but the user still picks which sections to rebuild.

## The export bookmark

**Not offered for now** — kept for when the Northbeam and Triple Whale adapters are tested. Prototype v0.1. A browser bookmark (bookmarklet), not an extension: nothing to install from a store, no pairing, no upload.

- **Install page**: `<install page URL — to fill in once hosted>`. Always give it as a link in the message; never paste the bookmark code into the chat.
- **Set up once**: open the install page in Chrome and drag the purple "Export for WorkMagic" button to the bookmarks bar (⌘ + Shift + B / Ctrl + Shift + B shows the bar).
- **Use**: on the report page, click "Export for WorkMagic". A panel shows what it recognised, with unrecognised fields marked; the user checks it, then **Download JSON** or **Copy**, and drags the file or pastes the text into the Justin chat.
- **What it reads**: only the report settings visible on the page and the URL parameters. No API calls, no business numbers, nothing uploaded, the page isn't changed.
- **Page support**: each site needs an adapter. v0.1 has WorkMagic only (for validation). Northbeam and Triple Whale adapters need real page samples — until then, the bookmark still returns the raw capture (below), so read that and confirm with the user; ask for a settings-panel screenshot if the raw capture doesn't show model or window.
- If a page changes and the bookmark can't read it, fall back to export or screenshots and say so; don't stall the onboarding.

### What the bookmark returns

```
exporter: {name: "wm-report-export", version, capturedAt}
tool: "Northbeam" | "Triple Whale" | <hostname if no adapter>
report:   {page, view}
settings: {model, attributionWindow, dateType, dateRange, comparison}
breakdown: [levels, top first]
filters:  [active filters, as shown]
columns:  [table column headers]
raw:      {url, params, pageTitle, controls, columns}   # everything visible, for fields the adapter didn't map
```

A field the adapter couldn't read is empty: treat it as unknown and ask. Map it into the report spec below; the bookmark's output is a source, not the spec itself.

- `columns` holds the **display names** of the table headers ("ROAS (All)", "CAC (All)"), not metric keys — translate them as in Translate → Metrics; never pass them to `saved-view-create` as they are, and never drop them because they don't match a key.
- `columns: []` while the rest is filled usually means the user clicked before the table had loaded (the table renders well after the filters on large accounts). Ask them to wait for the table and click again; don't build the view without columns.

## Read each report into a report spec

One spec per report, whatever the source. Unknown stays unknown — never guess. Fields read from a screenshot, or from the bookmark's raw capture where there's no adapter, are tagged *Please confirm* until the user confirms them.

**Ask for what you couldn't read, before the rebuild card.** One message per report listing every field that's empty or unclear (e.g. "I can't see the attribution window or which channels are filtered — what are they?"). Nothing is built on a guessed field; a field the user can't answer either is said on the rebuild card as not carried over.

| Field | Northbeam | Triple Whale |
|-|-|-|
| Report name and type | Saved view on the Attribution page; Overview; Creative Analytics | Summary; custom dashboard; Moby report (public link `pages.app.triplewhale.com/<id>`) |
| Columns / tiles | Table columns | Tiles, charts, table columns |
| Breakdown | Platform → campaign → ad set → ad; Northbeam breakdowns | Channel → campaign → ad set → ad |
| Model and window | Attribution model, attribution window | Attribution model, window |
| Accounting / date basis | Cash or Accrual | Order date or click date (if shown) |
| Filters | Platforms, breakdown values | Channels, stores |
| Time range and comparison | As saved | As saved |

## Where it lands

Fixed by report type:

| Old report | Rebuilt as | Tools |
|-|-|-|
| Northbeam Attribution saved view | WorkMagic saved view on Ads Channel (All Channels when it mixes non-ad channels) | `saved-view-create` |
| Triple Whale Summary or custom dashboard; Northbeam Overview; Triple Whale Moby report | Justin: a Justin report with the same sections. Claude: a saved view — the main table; tiles and charts that don't fit one table are said as not carried over | Justin: built in chat. Claude: `saved-view-create` |
| Creative Analytics / Creative Cockpit | Not rebuilt in onboarding — say so; point to the creative page | — |

A Northbeam account starts with a standard set of saved views. If the user's view is one of those unchanged, use the prebuilt mapping for it instead of reading every column.

## Translate

- **Model**: the daily model chosen in Trust, always. The old model is shown once next to the link ("was Clicks + Modeled Views, 7-day in Northbeam") and never carried over.
- **Window and date basis**: as agreed in Trust. If they were matched to the old tool there, keep that.
- **Metrics**: map each column or tile with the starter table below, then confirm against the account's metric list (`dashboard-metrics-list`). A formula metric the old tool computes (e.g. a blended ratio) becomes a custom metric — propose it on its own card (`custom-metric-create`); for Triple Whale, take the formula from `summary_metrics_tvf` (Reading Triple Whale through its MCP) or the share page's Definitions. Anything left is unmappable: say which and why on the rebuild card.
  - **Sales-platform suffix**: "(All)", "(Shopify)", "(Amazon)" after a name exist only on accounts with more than one sales platform. On a single-platform account the same metric has no suffix ("ROAS (All)" → "ROAS"). Match without the suffix before calling a column unmappable; on a multi-platform account, a Triple Whale pixel metric over all order sources maps to the "(All)" one.
  - WorkMagic page columns that aren't metrics ("Platform", "Breakdown") are skipped, not reported as unmappable.
- **Breakdowns**: platform, campaign, ad set and ad map directly. Any other grouping (Northbeam breakdowns, Triple Whale channel groupings, a Moby section grouped by a piece of the ad name such as product or concept number) becomes a naming dimension, handled exactly as a dimension picked for use case views: a dimension with a live rule (`naming-convention-list`) goes in now; otherwise build the report without that level, say it'll be added, record it as waiting for that dimension (the mta-onboarding skill (references/trigger-and-state.md)), set the naming rule (the use-case-saved-view skill (references/naming-rules.md)), and once it shows in reports, insert it into the same view and tell the user.
- **Filters**: platform and channel filters carry over. Ad / ad set / campaign name filters carry over as name filters (contains / does not contain) — e.g. "only ad names containing ADBLEND", "campaigns containing awareness excluded". A "skip rows with no spend and no impressions" rule becomes thresholds (Ad spend > 0 or Impressions > 0). Filters on IDs don't — say which.
- **Time range and comparison**: comparison is saved in the view; time range isn't — it goes in the dashboard link as a rolling preset, as in the use-case-saved-view skill. Field rules: Saved view fields in the use-case-saved-view skill.

Starter metric map (old-tool names to be confirmed on the first real samples):

| Old tool shows | WorkMagic metric | Note |
|-|-|-|
| Spend | Ad spend | |
| Revenue / Attributed revenue / Pixel conversion value | Sales | Check the old tool's revenue definition (taxes, shipping, refunds) — pick Sales, Net sales or Sales (excl. shipping/tax) to match |
| ROAS / Pixel ROAS | ROAS | |
| Transactions / Orders / Pixel purchases | Orders | |
| CPA / Cost per purchase | Cost per order | |
| CAC / NC CPA | CAC | New-customer basis |
| New customer revenue / NC ROAS / 1st-time ROAS | New customer sales / New customer ROAS | |
| New customer orders | New customer orders | |
| AOV | AOV | |
| Net profit / POAS | Net profit / POAS | Needs product cost set up |
| Platform-reported ROAS / purchases (e.g. "Facebook ROAS") | Ad platform ROAS / Ad platform orders | |
| Impressions, Clicks, CTR, CPC, CPM | Same names | |
| Outbound CTR / Outbound CPC (Meta) | CTR / CPC | WorkMagic uses all clicks — Meta rows won't match; say so |
| MER / Blended ROAS / NC-ROAS (store level) | Store-level metric or custom metric | To confirm which dataset holds it |
| Sessions / Visits / % new visits | Visitor / New visitor | Not the same definition — label as approximate. "New visit %" = custom metric New visitor ÷ Visitor × 100 |
| Cost per add-to-cart / Add to carts | — | Not in WorkMagic ad data: unmappable, say so |

## Card and build

1. **Rebuild card** (card 12 in references/cards.md): one line per report the user named, "Rebuild '<report name>' → <saved view / Justin report (Justin only)> · <n> of <m> columns carried over"; one confirm. Above the card, one line per report on what won't carry over and why.
2. `saved-view-list` first: if the team already has an equivalent view, link it instead of creating a duplicate.
3. Build each report, shared with the team. You can't set the customer's default view; if they want one, tell them to set it from the View dropdown.
4. Check with `saved-view-list` that each view was saved with the model, window, date type, metrics (columns), breakdown and filters from the spec.
5. **Hand back one link per report**, with "was in <old tool>". For a saved view: the full link that opens it by `viewId`, with the time range (format in the use-case-saved-view skill, Dashboard link).

If the user wants a change after opening it, update the same view or report rather than creating a new one. Delete only when they ask.

## Rules to keep

- Every rebuilt report uses the daily model chosen in Trust. Never pick a model, window or metric to make numbers look closer to the old tool.
- Rebuild only the reports the user named. Nothing is created before they confirm the rebuild card.
- Say what didn't carry over, with the reason. Never silently drop a column.
- Unknown stays unknown: confirm fields read from screenshots.
- Never ask for old-tool credentials; never keep the client's exports beyond the rebuild.
- Business language in chat: the old tool's names on the left, WorkMagic's names on the right, no field keys.
