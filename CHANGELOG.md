# Changelog

Customer-facing changes to WorkMagic Public Skills, newest first.

## 1.0.20270101051226 (2027-01-01)

- data-intake: the data checklist page now shows how to connect WorkMagic to Claude, ChatGPT, Claude Code or Codex, with a prompt to copy.

## 1.0.20261231085413 (2026-12-31)

- data-needs-check: questions it can't settle now go to WorkMagic support, who reply by email; a plain "how do I connect this" question gets the steps right away.

## 1.0.20261231062339 (2026-12-31)

- data-needs-check: walks you through connecting an account, sending a file or answering a question one step at a time, with the steps for each platform taken from the Help Center.

## 1.0.20261230140449 (2026-12-30)

- When one required item is left, the data checklist page opens on it, and you can answer with one click.
- Optional items are folded until you open them, and setup steps such as an API key update are no longer counted as data sources.
- The page shows when it was last updated, and can carry extra steps, tables and notes for your team.

## 1.0.20261230122802 (2026-12-30)

- The data checklist page no longer shows the MCP setup and copy-prompt options. Use Ask Justin AI on the page to reply or send files.

## 1.0.20261230115310 (2026-12-30)

- Self-serve data checklists can now show spend trends, differences in reporting coverage and next steps. You can draft a reply in Ask Justin AI and review it before sending.

## 1.0.20261230082453 (2026-12-30)

- The checklist page no longer shifts when you answer a second item, and its hints read correctly on a phone.

## 1.0.20261230073121 (2026-12-30)

- The data checklist page has a new layout: exact counts of ready, required and optional items, and one action card per open item with steps to finish it.
- The page now shows the status of each data source, and what is ready to measure or still waiting.
- You can copy a prompt with your open items and work through them in Claude, Claude Code or Codex with the WorkMagic MCP.

## 1.0.20261229083128 (2026-12-29)

- The data checklist page now checks the format of channel ids and dates before it looks up your latest data.

## 1.0.20261228080333 (2026-12-28)

- lift-test-creation: the skill no longer records the conversation while it helps you build a lift test. Everything else works as before.

## 1.0.20261226085326 (2026-12-26)

- The data checklist page now shows a clear title when WorkMagic has one question about what you want to learn.
- The contact line at the bottom of the data checklist page reads more naturally.

## 1.0.20261225061823 (2026-12-25)

- data-intake: Your data checklist page is now kept up to date by WorkMagic directly. Justin links to it and no longer edits it.

## 1.0.20261224160615 (2026-12-24)

- `data-needs-check`: before leaving dates out of a request, checks that the data already in has the detail your test needs, such as ZIP code.

## 1.0.20261224152755 (2026-12-24)

- New skill `data-needs-check`: ask whether your data is enough for your test, what is still missing, and what can wait. The answer compares what we asked you for with what is in your account today.
- `data-intake`: questions you raise between rounds are now answered from what was already asked for.

## 1.0.20261224131340 (2026-12-24)

- data-intake 0.2.3: Clearer wording on the data checklist page for what we can measure now and what we can't measure yet.

## 1.0.20261224125341 (2026-12-24)

- data-intake 0.2.2: The data checklist page can now show what your data can measure so far, and what isn't ready yet.

## 1.0.20261224121250 (2026-12-24)

- data-intake: The data checklist page stays limited to signed-in members of your team.

## 1.0.20261224115744 (2026-12-24)

- data-intake: Justin can now publish a data checklist page for your team. It shows what we have received, what is still open and what happens next.
- data-intake: The checklist page checks data dates and account connections when you open it, and lets you connect an account without leaving the page.

## 1.0.20261223082026 (2026-12-23)

- Added data-intake: how Justin walks your team through getting data into WorkMagic, from confirming the goal to fixing a file (available in Justin).

## 1.0.20261222063818 (2026-12-22)

- attribution-data-query: stop retrying a field the data engine reports as "cannot be resolved" after two failures, and query each table separately instead of joining tables.

## 1.0.20261222063724 (2026-12-22)

- lift-test-creation: point conceptual PTM / LTM questions to `database-query-ask` (the current name of the data knowledge tool).

## 1.0.20261222021228 (2026-12-22)

- Google lift tests are now available in Spain, by province. Google can't share a test with Meta or Reddit in Spain; they run as separate tests.
- TikTok lift tests are now available in Germany at district (Kreis) level.

## 1.0.20261215072700 (2026-12-15)

- MBO scenario creation now uses the same default reference period as the app (the last 7 days of available data, extended to the length of the plan) instead of asking you to pick one. The dates used are shown in the preview, and you can change them.

## 1.0.20261215043523 (2026-12-15)

- Added six onboarding skills: fact-reconciliation, choose-model, third-party-reconciliation, onboarding-goal-setup, use-case-saved-view and legacy-report-migration (available through the WorkMagic MCP).

## 1.0.20261209093247 (2026-12-09)

- The README now explains how to report issues, and a CHANGELOG.md lists customer-facing changes for each release.
