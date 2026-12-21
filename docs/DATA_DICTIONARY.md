# Data Dictionary (DRAFT — Phase 0)

> **Status:** every field below is a *canonical* name from the spec. Actual Meta export labels, availability and parsing rules are **pending validation** against real exports. Nothing here is confirmed until the `Status` column says so.

Machine-readable source: `data/templates/export_to_canonical_mapping.csv` (regenerate this file from it, don't hand-edit field tables).

## Conventions
- IDs are **text**, never numbers.
- `null` = not reported; `0` = reported as zero.
- Lineage columns added by Power Query to every curated fact: `source_file`, `export_timestamp`.
- Reach/frequency are non-additive. CTR/CPC/CPM are always recomputed.


## fact_Campaign_Daily

- Export folder: `01_RAW_EXPORTS/Campaign_Daily/`
- Meta reporting level: Campaign
- Natural key: `report_date+campaign_id`

| Canonical field | Type | Meta label | Status | Notes |
|---|---|---|---|---|
| `report_date` | date | _TBD_ | pending_validation |  |
| `campaign_id` | text | _TBD_ | pending_validation |  |
| `campaign_name` | text | _TBD_ | pending_validation |  |
| `objective` | text | _TBD_ | pending_validation |  |
| `buying_type` | text | _TBD_ | pending_validation |  |
| `campaign_status` | text | _TBD_ | pending_validation |  |
| `delivery_status` | text | _TBD_ | pending_validation |  |
| `daily_budget` | decimal | _TBD_ | pending_validation |  |
| `lifetime_budget` | decimal | _TBD_ | pending_validation |  |
| `amount_spent` | decimal | _TBD_ | pending_validation |  |
| `impressions` | whole number (nullable) | _TBD_ | pending_validation |  |
| `reach` | whole number (nullable) | _TBD_ | pending_validation | NON-ADDITIVE: never sum across dates/entities |
| `frequency` | decimal | _TBD_ | pending_validation | NON-ADDITIVE: recompute impressions/reach at matching scope |
| `clicks_all` | whole number (nullable) | _TBD_ | pending_validation |  |
| `link_clicks` | whole number (nullable) | _TBD_ | pending_validation |  |
| `outbound_clicks` | whole number (nullable) | _TBD_ | pending_validation |  |
| `landing_page_views` | whole number (nullable) | _TBD_ | pending_validation |  |
| `link_ctr` | decimal | _TBD_ | pending_validation | Recompute from link_clicks/impressions; do not average |
| `link_cpc` | decimal | _TBD_ | pending_validation | Recompute from spend/link_clicks |
| `cpm` | decimal | _TBD_ | pending_validation | Recompute from spend*1000/impressions |
| `results` | whole number (nullable) | _TBD_ | pending_validation | Meta-defined; meaning depends on result_type/objective |
| `result_type` | text | _TBD_ | pending_validation |  |
| `cost_per_result` | decimal | _TBD_ | pending_validation | Recompute; only comparable within one result_type |
| `reporting_currency` | text | _TBD_ | pending_validation | Validate against pReportingCurrency |
| `account_id` | text | _TBD_ | pending_validation | Validate against pAccountId |

## fact_AdSet_Daily

- Export folder: `01_RAW_EXPORTS/AdSet_Daily/`
- Meta reporting level: Ad Set
- Natural key: `report_date+adset_id`

| Canonical field | Type | Meta label | Status | Notes |
|---|---|---|---|---|
| `report_date` | date | _TBD_ | pending_validation |  |
| `campaign_id` | text | _TBD_ | pending_validation |  |
| `campaign_name` | text | _TBD_ | pending_validation |  |
| `adset_id` | text | _TBD_ | pending_validation |  |
| `adset_name` | text | _TBD_ | pending_validation |  |
| `optimization_goal` | text | _TBD_ | pending_validation |  |
| `billing_event` | text | _TBD_ | pending_validation |  |
| `adset_status` | text | _TBD_ | pending_validation |  |
| `delivery_status` | text | _TBD_ | pending_validation |  |
| `daily_budget` | decimal | _TBD_ | pending_validation |  |
| `lifetime_budget` | decimal | _TBD_ | pending_validation |  |
| `amount_spent` | decimal | _TBD_ | pending_validation |  |
| `impressions` | whole number (nullable) | _TBD_ | pending_validation |  |
| `reach` | whole number (nullable) | _TBD_ | pending_validation | NON-ADDITIVE: never sum across dates/entities |
| `frequency` | decimal | _TBD_ | pending_validation | NON-ADDITIVE: recompute impressions/reach at matching scope |
| `link_clicks` | whole number (nullable) | _TBD_ | pending_validation |  |
| `outbound_clicks` | whole number (nullable) | _TBD_ | pending_validation |  |
| `landing_page_views` | whole number (nullable) | _TBD_ | pending_validation |  |
| `link_ctr` | decimal | _TBD_ | pending_validation | Recompute from link_clicks/impressions; do not average |
| `link_cpc` | decimal | _TBD_ | pending_validation | Recompute from spend/link_clicks |
| `cpm` | decimal | _TBD_ | pending_validation | Recompute from spend*1000/impressions |
| `results` | whole number (nullable) | _TBD_ | pending_validation | Meta-defined; meaning depends on result_type/objective |
| `result_type` | text | _TBD_ | pending_validation |  |
| `cost_per_result` | decimal | _TBD_ | pending_validation | Recompute; only comparable within one result_type |
| `reporting_currency` | text | _TBD_ | pending_validation | Validate against pReportingCurrency |
| `account_id` | text | _TBD_ | pending_validation | Validate against pAccountId |

## fact_Ad_Daily

- Export folder: `01_RAW_EXPORTS/Ad_Daily/`
- Meta reporting level: Ad
- Natural key: `report_date+ad_id`

| Canonical field | Type | Meta label | Status | Notes |
|---|---|---|---|---|
| `report_date` | date | _TBD_ | pending_validation |  |
| `campaign_id` | text | _TBD_ | pending_validation |  |
| `campaign_name` | text | _TBD_ | pending_validation |  |
| `adset_id` | text | _TBD_ | pending_validation |  |
| `adset_name` | text | _TBD_ | pending_validation |  |
| `ad_id` | text | _TBD_ | pending_validation |  |
| `ad_name` | text | _TBD_ | pending_validation |  |
| `creative_id` | text | _TBD_ | pending_validation | May not be exposed; fallback = manual map in Ad_Master |
| `ad_status` | text | _TBD_ | pending_validation |  |
| `delivery_status` | text | _TBD_ | pending_validation |  |
| `amount_spent` | decimal | _TBD_ | pending_validation |  |
| `impressions` | whole number (nullable) | _TBD_ | pending_validation |  |
| `reach` | whole number (nullable) | _TBD_ | pending_validation | NON-ADDITIVE: never sum across dates/entities |
| `frequency` | decimal | _TBD_ | pending_validation | NON-ADDITIVE: recompute impressions/reach at matching scope |
| `clicks_all` | whole number (nullable) | _TBD_ | pending_validation |  |
| `link_clicks` | whole number (nullable) | _TBD_ | pending_validation |  |
| `outbound_clicks` | whole number (nullable) | _TBD_ | pending_validation |  |
| `landing_page_views` | whole number (nullable) | _TBD_ | pending_validation |  |
| `link_ctr` | decimal | _TBD_ | pending_validation | Recompute from link_clicks/impressions; do not average |
| `link_cpc` | decimal | _TBD_ | pending_validation | Recompute from spend/link_clicks |
| `cpm` | decimal | _TBD_ | pending_validation | Recompute from spend*1000/impressions |
| `results` | whole number (nullable) | _TBD_ | pending_validation | Meta-defined; meaning depends on result_type/objective |
| `result_type` | text | _TBD_ | pending_validation |  |
| `cost_per_result` | decimal | _TBD_ | pending_validation | Recompute; only comparable within one result_type |
| `video_plays` | whole number (nullable) | _TBD_ | pending_validation |  |
| `thruplays` | whole number (nullable) | _TBD_ | pending_validation |  |
| `video_plays_3s` | whole number (nullable) | _TBD_ | pending_validation |  |
| `reporting_currency` | text | _TBD_ | pending_validation | Validate against pReportingCurrency |
| `account_id` | text | _TBD_ | pending_validation | Validate against pAccountId |

## fact_Placement

- Export folder: `01_RAW_EXPORTS/Placement/`
- Meta reporting level: Ad + placement breakdown
- Natural key: `report_date+ad_id+publisher_platform+platform_position(+device_platform)`

| Canonical field | Type | Meta label | Status | Notes |
|---|---|---|---|---|
| `report_date` | date | _TBD_ | pending_validation |  |
| `campaign_id` | text | _TBD_ | pending_validation |  |
| `adset_id` | text | _TBD_ | pending_validation |  |
| `ad_id` | text | _TBD_ | pending_validation |  |
| `publisher_platform` | text | _TBD_ | pending_validation |  |
| `platform_position` | text | _TBD_ | pending_validation |  |
| `device_platform` | text | _TBD_ | pending_validation |  |
| `amount_spent` | decimal | _TBD_ | pending_validation |  |
| `impressions` | whole number (nullable) | _TBD_ | pending_validation |  |
| `reach` | whole number (nullable) | _TBD_ | pending_validation | NON-ADDITIVE: never sum across dates/entities |
| `link_clicks` | whole number (nullable) | _TBD_ | pending_validation |  |
| `outbound_clicks` | whole number (nullable) | _TBD_ | pending_validation |  |
| `results` | whole number (nullable) | _TBD_ | pending_validation | Meta-defined; meaning depends on result_type/objective |
| `result_type` | text | _TBD_ | pending_validation |  |
| `reporting_currency` | text | _TBD_ | pending_validation | Validate against pReportingCurrency |
| `account_id` | text | _TBD_ | pending_validation | Validate against pAccountId |

## fact_Demographics

- Export folder: `01_RAW_EXPORTS/Demographics/`
- Meta reporting level: Ad + age/gender breakdown
- Natural key: `report_date+ad_id+age_range+gender`

| Canonical field | Type | Meta label | Status | Notes |
|---|---|---|---|---|
| `report_date` | date | _TBD_ | pending_validation |  |
| `campaign_id` | text | _TBD_ | pending_validation |  |
| `adset_id` | text | _TBD_ | pending_validation |  |
| `ad_id` | text | _TBD_ | pending_validation |  |
| `age_range` | text | _TBD_ | pending_validation |  |
| `gender` | text | _TBD_ | pending_validation |  |
| `amount_spent` | decimal | _TBD_ | pending_validation |  |
| `impressions` | whole number (nullable) | _TBD_ | pending_validation |  |
| `reach` | whole number (nullable) | _TBD_ | pending_validation | NON-ADDITIVE: never sum across dates/entities |
| `link_clicks` | whole number (nullable) | _TBD_ | pending_validation |  |
| `outbound_clicks` | whole number (nullable) | _TBD_ | pending_validation |  |
| `results` | whole number (nullable) | _TBD_ | pending_validation | Meta-defined; meaning depends on result_type/objective |
| `result_type` | text | _TBD_ | pending_validation |  |
| `reporting_currency` | text | _TBD_ | pending_validation | Validate against pReportingCurrency |
| `account_id` | text | _TBD_ | pending_validation | Validate against pAccountId |

## fact_Geography

- Export folder: `01_RAW_EXPORTS/Geography/`
- Meta reporting level: Ad + country/region breakdown
- Natural key: `report_date+ad_id+country+region(+dma)`

| Canonical field | Type | Meta label | Status | Notes |
|---|---|---|---|---|
| `report_date` | date | _TBD_ | pending_validation |  |
| `campaign_id` | text | _TBD_ | pending_validation |  |
| `adset_id` | text | _TBD_ | pending_validation |  |
| `ad_id` | text | _TBD_ | pending_validation |  |
| `country` | text | _TBD_ | pending_validation |  |
| `region` | text | _TBD_ | pending_validation |  |
| `dma` | text | _TBD_ | pending_validation |  |
| `amount_spent` | decimal | _TBD_ | pending_validation |  |
| `impressions` | whole number (nullable) | _TBD_ | pending_validation |  |
| `reach` | whole number (nullable) | _TBD_ | pending_validation | NON-ADDITIVE: never sum across dates/entities |
| `link_clicks` | whole number (nullable) | _TBD_ | pending_validation |  |
| `outbound_clicks` | whole number (nullable) | _TBD_ | pending_validation |  |
| `results` | whole number (nullable) | _TBD_ | pending_validation | Meta-defined; meaning depends on result_type/objective |
| `result_type` | text | _TBD_ | pending_validation |  |
| `reporting_currency` | text | _TBD_ | pending_validation | Validate against pReportingCurrency |
| `account_id` | text | _TBD_ | pending_validation | Validate against pAccountId |

## fact_Actions

- Export folder: `01_RAW_EXPORTS/Actions/`
- Meta reporting level: Ad + action breakdown
- Natural key: `report_date+ad_id+action_type+action_attribution_window`

| Canonical field | Type | Meta label | Status | Notes |
|---|---|---|---|---|
| `report_date` | date | _TBD_ | pending_validation |  |
| `campaign_id` | text | _TBD_ | pending_validation |  |
| `adset_id` | text | _TBD_ | pending_validation |  |
| `ad_id` | text | _TBD_ | pending_validation |  |
| `action_type` | text | _TBD_ | pending_validation | Raw string preserved; map via Objective_Action_Map |
| `action_value` | decimal | _TBD_ | pending_validation |  |
| `action_attribution_window` | text | _TBD_ | pending_validation |  |
| `conversion_value` | decimal | _TBD_ | pending_validation |  |
| `conversion_value_currency` | text | _TBD_ | pending_validation |  |
| `reporting_currency` | text | _TBD_ | pending_validation | Validate against pReportingCurrency |
| `account_id` | text | _TBD_ | pending_validation | Validate against pAccountId |

## Master data
See `data/templates/*_Master_template.csv` and `Objective_Action_Map_template.csv`; field meanings are in spec §10.

