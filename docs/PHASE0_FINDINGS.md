# Phase 0 Findings — first real export set

Source: one account, daily grain, 2026-11-01 → 2026-12-21. **Structure only; no values, IDs or names are recorded here (repo is data-free).**
Evidence level: observed in the files unless marked *(unverified)*.

## What was supplied
| File | Level / breakdown | Rows | Natural key unique? |
|---|---|---|---|
| Ad Daily | Ad × Day | ~13.1k | Yes |
| Demographics | Ad × Day × Age × Gender | ~38.8k | Yes |
| Placement | Ad × Day × Platform × Placement × Device | ~23.1k | Yes |
| Country | Ad × Day × Country | ~3.3k | Yes |
| "Ads" account export | Same report as Ad Daily, **exported at a different time** | ~13.1k | Yes |

**Not supplied:** Campaign Daily, Ad Set Daily, Actions, Region/DMA geography.

## Confirmed
1. **Daily grain**: `Reporting starts` = `Reporting ends` on every row. Rows are newest-first.
2. **Stable 18-char numeric IDs** for campaign, ad set, ad. Must be read as **text** (precision loss as number). One ad ID ↔ one ad name.
3. **Currency is only in header text** (`Amount spent (INR)`). No currency, account ID or timezone column. Timezone is unknowable from files → comes from account settings / Export_Metadata.
4. **No export timestamp in the file** → `Export_Metadata` register is mandatory for dedup ("latest export wins").
5. **Actions are wide columns, not rows** (Purchases, Purchases conversion value, Adds to cart, Checkouts initiated, Landing page views, Post engagements, Video plays…). `fact_Actions` must be built by unpivoting; a separate Actions export is **not needed** for these events.
6. **`Result indicator` carries the objective's result type** (reach, link_click, landing_page_view, post_interaction, profile/page visit, video ThruPlay, pixel purchase). It is constant per ad set and blank on rows with no result. This is the practical basis for Objective_Action_Map.
7. **4 objectives**: Awareness, Traffic, Engagement, Sales. One objective per campaign.
8. **Attribution setting is a column and varies by ad set** (4 values; Sales uses a different one from Traffic/Awareness; Engagement mixes two). Spec §8.2 assumed a file-level setting. It must be carried as a dimension and shown on every ROAS/CPA view; do not compare across settings silently.
9. **Placement** includes Facebook, Instagram, Threads, WhatsApp and an `Uncategorised` bucket; ~17 placement values.
10. **Country** is ISO-2 plus `unknown`; **no Region/DMA**.
11. Blank ≠ zero is real: counts like Link clicks/Purchases are blank when nothing happened; Reach/Frequency/Results show 0 on dead rows. Zero-impression rows are ~80% of Ad Daily (paused/not-delivering ads) — filter or flag, don't drop silently.

## Reconciliation (additive metrics, vs Ad Daily)
- Spend: breakdown files within ~0.01%. Impressions within ~0.02%. Link clicks within ~0.01%. Differences sit on the most recent day (partial). → set tolerance ~0.1%, flag beyond.
- **Gap:** Demographics, Placement and Country are all missing 2026-12-13 → 12-16 (4 days). Ad Daily has all 51 days. Must be re-exported before those pages are trusted. *Cause unknown (unverified).*

## Re-export behaviour (important for dedup)
Two Ad Daily exports of the same period differ on **2026-12-20 and 2026-12-21 only** (~64 ad-days). Recent days restate. This confirms: re-export the last ~3 days each week and keep the newest approved row per key.

## Spec items that don't match reality
| Spec | Reality | Resolution |
|---|---|---|
| Separate Campaign / Ad Set exports | Not provided | Needed **only** for campaign/ad-set reach & frequency; additive metrics can roll up from Ad |
| `outbound_clicks` | Not present | Add column in Ads Manager or drop |
| `creative_id`, image URLs | Not present | Manual map via Ad_Master/Creative_Master |
| `account_id` | Not present | Parameter + metadata |
| campaign/adset status, buying type, optimisation goal | Not present | Only `Ad delivery`; goal inferred from Result indicator *(unverified)* |
| `Region` | Not present | Country only |

## Open items
- Export the 4 missing days for the three breakdown files.
- Campaign Daily + Ad Set Daily exports (reach scope).
- Confirm account timezone; decide attribution policy per objective.
- Decide purchase definition (`Purchases` vs `Website purchases` vs `Meta purchases` overlap).
- Creative: decide manual vs URL path.
