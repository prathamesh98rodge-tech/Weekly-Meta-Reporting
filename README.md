# Meta Ads Weekly Reporting

Power BI + Power Query reporting system built from Meta Ads Manager CSV/Excel exports (one account, <100 active ads), producing an interactive dashboard and a six-page weekly PDF.

**Source of truth:** [`PROJECT_SPECIFICATION.md`](PROJECT_SPECIFICATION.md). Read it before changing anything.

## Status

| Phase | State |
|---|---|
| 0 — Setup and source validation | **In progress** — scaffolding done; blocked on real Meta exports |
| 1–8 | Not started |

## Repository layout

| Path | Purpose |
|---|---|
| `docs/` | Data dictionary, export instructions, Phase 0 checklist, validation plan, decision log |
| `data/templates/` | Canonical-schema CSV templates and `export_to_canonical_mapping.csv` |
| `data/sample_data/` | Synthetic/anonymised data only |
| `powerquery/` | M code: parameters, functions, staging, curated, dimensions |
| `dax/` | Measure files |
| `tests/` | Schema, reconciliation and expected-result checks |
| `powerbi/` | PBIX (versioned deliberately at releases) |

## Ground rules (from spec §23)

- Work phase by phase; do not build dashboards before the model and metrics are validated.
- Never invent Meta column names, action types or capabilities. Unknown = `pending_validation`.
- Keep campaign / ad set / ad fact grains separate. Never sum reach; never average CTR/CPC/CPM.
- Raw exports are immutable and **never committed**. Only synthetic data goes in `data/sample_data/`.

## Next step

Follow [`docs/PHASE0_CHECKLIST.md`](docs/PHASE0_CHECKLIST.md): export one real sample per report type per [`docs/EXPORT_INSTRUCTIONS.md`](docs/EXPORT_INSTRUCTIONS.md), then validate per [`docs/SAMPLE_DATA_VALIDATION_PLAN.md`](docs/SAMPLE_DATA_VALIDATION_PLAN.md).
