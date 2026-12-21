# Sample-Data Validation Plan (Phase 0)

Goal: confirm the real export structure **before** writing production Power Query.

## Inputs needed
One CSV per report type (same account, dates, settings), plus the Export_Metadata rows. A 7-day range is enough. Please anonymise nothing in structure; real values are fine locally but are not to be committed.

## Checks per file
1. **Headers:** list actual columns; map each to a canonical field in `export_to_canonical_mapping.csv`; record unmapped extras and missing canonicals.
2. **Encoding/format:** delimiter, BOM, quoting, date format, decimal/thousands separators, currency symbols in numeric cells, `%` in rate fields.
3. **IDs:** present for campaign/adset/ad? Read as text without scientific-notation loss?
4. **Natural key:** unique on the documented key? If not, what extra dimension exists?
5. **Totals row / footer:** does Meta append a summary row that must be excluded?
6. **Nulls vs zeros:** how are not-reported metrics shown?
7. **Settings echoed in file** (attribution, currency, timezone): where visible?

## Cross-file checks
- Spend/impressions/link clicks for the same period roughly reconcile across Campaign, Ad Set, Ad (record variance; don't force).
- Breakdown files reconcile to Ad Daily within a documented tolerance; reach is **not** expected to reconcile.
- Actions: list distinct `action_type` values; identify which carry values; whether attribution windows appear as separate rows or columns.
- Creative: is `creative_id` or any asset URL present? Test whether URLs load unauthenticated.

## Outputs
Filled mapping CSV · updated data dictionary · confirmed action list · open-issues list in `docs/CHANGELOG.md` · go/no-go per optional export.

## Rule
Anything not observed in a real file stays `pending_validation`. No guessing.
