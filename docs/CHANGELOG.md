# Changelog and Decision Log

## 2026-12-21 — Phase 0 scaffolding
- Created repo structure, templates, mapping CSV, data dictionary draft, validation plan.
- Decisions carried from spec §2 (daily grain, 5 pages, 6-page PDF, Power BI + Power Query, one account, hybrid creative assets).

## Open decisions (spec §22) — capture during Phase 0
| # | Item | Answer | Date |
|---|---|---|---|
| 1 | Account timezone | India — Asia/Kolkata (user-stated, not verifiable in files) | 2026-12-21 |
| 2 | Reporting currency | INR (from export headers) | 2026-12-21 |
| 3 | Account-level reach export available? | OPEN: not supplied | |
| 4 | Attribution setting to standardise | OPEN: varies per ad set in data; policy needed per objective | 2026-12-21 |
| 5 | Meta objective labels in use | | |
| 6 | Optimisation goals | | |
| 7 | Actual action_type strings | | |
| 8 | Conversion values available? | | |
| 9 | Stable creative IDs? | | |
| 10 | Durable image/video URLs? | | |
| 11 | Geography needed weekly? | | |
| 12 | Min-delivery thresholds for ranking | | |
| 13 | Week definition and cut-off | | |
| 14 | PDF branding | | |
| 15 | Local vs Power BI Service | | |

## 2026-12-21 — Real exports reviewed
- See `docs/PHASE0_FINDINGS.md`.
- Ads paused 12–16 Dec (payment issue, user-stated); zero-delivery days are valid, not missing.
- 'Campaign Daily' file supplied was ad-set level; campaign-level export still needed for campaign reach.
