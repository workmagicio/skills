# Changelog

Customer-facing changes to WorkMagic Public Skills, newest first.

## 1.0.20261224045709 (2026-12-24)

- Added data-intake: how Justin walks your team through getting data into WorkMagic, from confirming the goal to fixing a file (available in Justin).

## 1.0.20261222071611 (2026-12-22)

- Google lift tests are now available in Spain, by province. Google can't share a test with Meta or Reddit in Spain; they run as separate tests.
- TikTok lift tests are now available in Germany at district (Kreis) level.
- lift-test-creation: point conceptual PTM / LTM questions to `database-query-ask` (the current name of the data knowledge tool).
- attribution-data-query: stop retrying a field the data engine reports as "cannot be resolved" after two failures, and query each table separately instead of joining tables.

## 1.0.20261216062629 (2026-12-16)

- MBO scenario creation now uses the same default reference period as the app (the last 7 days of available data, extended to the length of the plan) instead of asking you to pick one. The dates used are shown in the preview, and you can change them.

## 1.0.20261215044726 (2026-12-15)

- Added six onboarding skills: fact-reconciliation, choose-model, third-party-reconciliation, onboarding-goal-setup, use-case-saved-view and legacy-report-migration (available through the WorkMagic MCP).

## 1.0.20261210063026 (2026-12-10)

- The README now explains how to report issues, and a CHANGELOG.md lists customer-facing changes for each release.
