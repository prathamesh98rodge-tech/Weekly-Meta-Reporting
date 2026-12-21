# Export Instructions (DRAFT — refine after first real exports)

Menu paths and column names in Ads Manager change; record exactly what you used in `Export_Metadata`. Do not rely on this document for exact labels.

## Settings that must be identical across all exports in a set
Account · date range · **daily** breakdown (time: Day) · attribution setting · currency · timezone · export format (CSV).

## Reports to export
| Report | Level | Extra breakdown | Folder |
|---|---|---|---|
| Campaign Daily | Campaign | Day | `01_RAW_EXPORTS/Campaign_Daily/` |
| Ad Set Daily | Ad Set | Day | `AdSet_Daily/` |
| Ad Daily | Ad | Day | `Ad_Daily/` |
| Placement | Ad | Day + Platform + Placement (+ Device) | `Placement/` |
| Demographics | Ad | Day + Age + Gender | `Demographics/` |
| Geography (optional weekly) | Ad | Day + Country + Region | `Geography/` |
| Actions | Ad | Day + action type, attribution context | `Actions/` |

## Naming
`META_<REPORTTYPE>_<ACCOUNTID>_<YYYYMMDD>_<YYYYMMDD>_<EXPORTDATETIME>.csv`
e.g. `META_AD_DAILY_ACT123_20261201_20261207_20261208T093000.csv`.
Filename is a convenience only; the metadata register is the source of truth.

## Rules
1. Never edit an exported file. Fix problems in mappings or Power Query.
2. One row in `Export_Metadata` per file; set `approved` only after verifying settings.
3. Never commit real exports. They are git-ignored.
4. If any setting changes (attribution, currency, timezone, breakdown), note it — it is a new reporting configuration and must not be merged silently.
