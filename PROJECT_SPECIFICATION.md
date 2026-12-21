# Meta Ads Weekly Reporting Dashboard
## Full Project Specification, Product Requirements, Data Architecture and VS Code Build Plan

**Document purpose:** This is the single source of truth for an AI coding assistant working in VS Code to plan, build, test and document the Meta Ads reporting system.

**Project status:** Planning decisions finalised; implementation not yet started.  
**Primary platform:** Power BI Desktop  
**Data preparation:** Power Query  
**Input:** Meta Ads Manager CSV / Excel exports  
**Storage:** Local, structured folders containing immutable raw exports and curated master data  
**Reporting cadence:** Daily data, reviewed weekly; monthly comparisons also required  
**Output:** Interactive Power BI report and a six-page weekly PDF  
**Account scope:** One Meta Ads account  
**Expected scale:** Fewer than 100 active ads  
**Currency / timezone:** Must be read from the ad account and confirmed during initial setup. Do not assume or hard-code these values.

---

# 1. Executive Summary

Build a reliable, maintainable Meta Ads reporting solution that turns manual Meta Ads Manager exports into an interactive Power BI dashboard and a repeatable weekly management report.

The system must serve two audiences:

1. **Campaign optimiser:** Needs detailed campaign, ad set, ad, creative, audience, placement and conversion analysis to decide what to change.
2. **Management:** Needs a concise view of spend, outcomes, efficiency, movement against comparison periods, key risks and next actions.

The dashboard must support multiple campaign objectives and different conversion actions. A traffic campaign, lead-generation campaign and sales campaign must not be treated as if they have the same definition of success.

The system will ingest daily-grain exports at multiple Meta reporting levels. It will preserve each reporting grain in a separate fact table because metrics such as reach and frequency are not safely additive across ads, ad sets, campaigns or dates.

Creative previews will use a hybrid process:
- Use a stable, accessible image URL where available.
- If no usable URL exists, manually save the asset and map it through a master file.
- Do not assume Meta CSV exports always contain permanent, reusable creative URLs.

The solution should be built in phases, with data correctness and auditability established before dashboard styling.

---

# 2. Finalised Product Decisions

These decisions are confirmed and should not be reopened unless a real implementation constraint is discovered.

| Decision | Final choice |
|---|---|
| Reporting date grain | Daily |
| Campaign objectives | Multiple objectives with different conversion actions |
| Audience | Campaign optimiser and management |
| Primary usage | Weekly review and management reporting |
| Visual theme | Hybrid: dark navigation/sidebar, light report content |
| Detail level | Executive summary plus detailed drill-down |
| Comparisons | Previous week, previous month and previous four-week average |
| Creative previews | Yes, actual creative thumbnails |
| Analysis levels | Campaign, Ad Set and Ad |
| Data source | Meta Ads Manager CSV / Excel exports |
| Dashboard platform | Power BI |
| Data preparation | Power Query |
| Final deliverables | Interactive Power BI report and weekly PDF |
| Ad accounts | One |
| Scale | Fewer than 100 active ads |
| Creative asset handling | Hybrid: URL plus manual fallback |

---

# 3. Project Goals and Success Criteria

## 3.1 Business goals

- Reduce manual effort in weekly Meta Ads reporting.
- Create one consistent view of account performance.
- Identify winning and underperforming campaigns, ad sets, ads and creatives.
- Understand performance by audience and placement.
- Compare performance with previous periods.
- Make objective-aware decisions based on the right conversion event.
- Produce a consistent management-ready PDF every week.
- Preserve enough raw data and metadata to audit where every reported number came from.

## 3.2 Functional success criteria

The project is successful when:

1. A user can place new approved Meta exports into the correct folders and refresh the Power BI model.
2. Power Query can combine multiple daily CSV exports without requiring manual copy/paste.
3. Re-exported date ranges do not create duplicate reporting records.
4. Campaign, ad set and ad performance can be analysed independently.
5. Reach and frequency are represented at the correct reporting scope.
6. Different objectives use different primary KPIs and conversion events.
7. Creative thumbnails display where assets are mapped.
8. Broken or missing creative URLs fall back to manually stored assets.
9. WoW, MoM and previous-four-week comparisons work correctly.
10. The dashboard contains the five agreed analytical pages.
11. The weekly report can be exported as a six-page PDF.
12. Data-quality issues are visible before the report is circulated.

## 3.3 Non-goals for the first release

Do not add these unless the core version is stable:
- Direct Meta Marketing API integration.
- Paid third-party marketing connectors.
- Cloud database or data warehouse.
- Automated campaign editing or budget changes.
- Automated creative downloading from private or expiring URLs.
- Multi-account consolidation.
- Predictive modelling or machine-learning optimisation.
- Automated email distribution of the PDF.
- A custom web application replacing Power BI.

The first release should remain practical, inexpensive and maintainable for a single account with fewer than 100 active ads.

---

# 4. Users and Use Cases

## 4.1 Campaign optimiser

Needs to:
- Identify campaigns consuming budget without delivering their intended outcome.
- Compare ad sets within a campaign.
- Compare individual ads and creative concepts.
- Review CPC, CTR, CPM, CPA, ROAS and relevant conversion volume.
- Identify audience or placement pockets with stronger or weaker efficiency.
- Detect frequency increases and possible creative fatigue.
- Find actionable next steps for the next reporting week.

## 4.2 Management

Needs to:
- Understand overall spend and delivery.
- See results against the appropriate campaign objectives.
- Know what improved or deteriorated.
- Understand major drivers behind performance changes.
- Review key wins, risks and opportunities.
- Receive a concise action plan.

## 4.3 Core user journeys

**Weekly review**
1. Download Meta exports for the required reporting period.
2. Save exports in their matching folders.
3. Register export metadata and mark files approved.
4. Refresh Power BI.
5. Review the Data Health checks.
6. Review the Executive Overview.
7. Drill into campaigns, ad sets, ads and creatives.
8. Review audience and placement analysis.
9. Finalise insights and next-week actions.
10. Export the six-page PDF.

**Creative review**
1. Open Creative & Ad Performance.
2. Filter by date, objective or campaign.
3. Review thumbnails and creative-level metrics.
4. Open a creative/ad detail view.
5. Compare winners and losers using minimum-delivery thresholds.
6. Add or update creative tags in the master data.

---

# 5. Dashboard Information Architecture

The dashboard will have five primary pages. Global filters must behave consistently across pages.

## 5.1 Global navigation and controls

Use a dark navy sidebar/navigation region and light report canvas.

Global filters:
- Reporting date range / reporting week.
- Campaign objective group.
- Campaign.
- Publisher platform / placement where relevant.
- Comparison mode: WoW, MoM or previous four-week average.

Optional filters:
- Campaign status.
- Ad set.
- Ad.
- Creative format.
- Primary KPI / action type.

Filters should not produce confusing or invalid cross-filtering between different fact grains. A breakdown visual should use its corresponding fact table.

## 5.2 Page 1 — Executive Overview

**Purpose:** Answer “How did the account perform, what changed, and what needs attention?”

Components:
- KPI cards:
  - Spend
  - Impressions
  - Reach at an explicitly labelled reporting scope
  - Link clicks
  - Link CTR
  - Link CPC
  - Primary outcomes, displayed by objective/action
  - Cost per primary outcome
  - ROAS where valid
- Daily trend charts for spend, impressions, clicks and selected outcomes.
- Objective-wise performance matrix.
- Comparison indicators for WoW, MoM and four-week baseline.
- Weekly highlights:
  - Best-performing objective/campaign.
  - Largest positive movement.
  - Largest deterioration.
  - Important anomalies.
- Data freshness indicator.

Important:
- Do not show one generic “Results” KPI that adds leads, purchases, landing page views and other unlike events.
- Label reach with its scope. Account-level reach must not be calculated by summing campaign reach.
- If no valid account-level reach export exists, do not present a fabricated account unique reach value.

## 5.3 Page 2 — Campaign & Ad Set Analysis

**Purpose:** Understand performance hierarchy and identify where spend and outcomes are concentrated.

Components:
- Campaign performance table.
- Campaign objective and primary KPI.
- Spend, impressions, clicks, CTR, CPC, CPM.
- Reach/frequency only from the matching reporting scope.
- Objective-specific result count and cost per result.
- WoW/MoM/four-week movement.
- Drill path: Campaign → Ad Set → Ad.
- Campaign trend chart.
- Ad set comparison table.
- Budget and spend context where budget fields are available.

The page must preserve the selected objective/action context. Campaigns with different result types should not be ranked together by a generic cost-per-result field.

## 5.4 Page 3 — Creative & Ad Performance

**Purpose:** Identify which ads and creative concepts are driving results.

Components:
- Creative gallery with actual thumbnails.
- Ad name and campaign/ad set context.
- Creative format and concept tags.
- Spend.
- Impressions.
- Link clicks.
- Link CTR.
- Link CPC.
- Primary action count.
- Cost per primary action.
- Frequency where the ad-level export supports it.
- Video plays / ThruPlays for video ads when available.
- Top and bottom performers.
- Creative detail drill-through.

Ranking rules:
- Apply minimum-delivery thresholds before labelling an ad a winner or loser.
- A low-spend ad with one conversion should not automatically be declared the best performer.
- Show “insufficient delivery” when the minimum threshold is not met.
- Do not compare different primary action types in one ranking unless the metric is explicitly normalised and the limitations are labelled.

Creative source priority:
1. `image_url` from Creative Master if stable and accessible.
2. `thumbnail_path` for a manually saved preview.
3. `manual_asset_path` as a fallback source.
4. If no asset is mapped, show a neutral placeholder and flag it in Data Health.

## 5.5 Page 4 — Audience & Placement

**Purpose:** Understand where delivery and performance are strongest.

Components:
- Placement performance by publisher platform and platform position.
- Device platform where available.
- Age breakdown.
- Gender breakdown.
- Geography by country/region.
- Spend, impressions, reach, clicks and relevant results.
- CTR, CPC, CPM and cost per selected action, recalculated from underlying totals.
- Audience/placement efficiency comparisons.

Cautions:
- Breakdown exports may not reconcile perfectly to non-breakdown totals due to Meta reporting behaviour, privacy thresholds or export differences.
- Reach is non-additive across breakdown rows.
- Do not combine different breakdown fact tables into a single aggregate without controlling for their different grains.

## 5.6 Page 5 — Insights & Recommendations

**Purpose:** Turn reporting into decisions.

Sections:
- What improved.
- What deteriorated.
- What is unusual.
- What opportunities exist.
- Recommended next-week actions.
- Owner / status / due date fields if an action log is later added.

Initial insights can be rule-based and manually reviewed. Do not claim causation based only on correlation.

Example rule patterns:
- Spend increased while primary outcome volume decreased.
- Cost per primary action deteriorated beyond a configured threshold.
- CTR fell while frequency rose.
- One placement has materially higher cost per action than the account/campaign benchmark.
- A creative has high spend but low primary action volume.
- A campaign has insufficient delivery to make a reliable judgement.

All insight thresholds should be configurable and documented, not hidden in arbitrary DAX expressions.

## 5.7 Data Health / Refresh information

This can be a dedicated hidden/admin page or a visible panel.

Show:
- Last successful refresh.
- Latest date loaded per fact table.
- Missing date coverage.
- Duplicate natural keys.
- Unapproved exports ignored.
- Unknown action types.
- Missing creative mappings.
- Broken or unavailable asset references where detectable.
- Schema errors.
- Currency/timezone/attribution mismatches.

---

# 6. Weekly PDF Specification

Produce a six-page PDF designed for management review.

| PDF page | Content |
|---|---|
| 1 | Executive overview and account highlights |
| 2 | Objective-wise performance |
| 3 | Campaign and ad set ranking |
| 4 | Creative winners and underperformers |
| 5 | Audience and placement analysis |
| 6 | Insights, risks and next-week action plan |

PDF rules:
- Use the selected reporting period and clearly state its dates.
- State comparison methodology.
- Include currency and attribution context.
- Keep tables readable.
- Avoid showing too many low-level rows.
- Use the same metric definitions as the interactive report.
- Include data freshness and caveats where relevant.
- Do not present a PDF until Data Health checks are reviewed.

Power BI PDF export is the initial delivery mechanism. Automated scheduled distribution is out of scope for the first release.

---

# 7. Visual Design System

## 7.1 Theme

Hybrid design:
- Dark navigation/sidebar.
- Light main content.
- White cards.
- Restrained accent colours.
- Clear typography and spacing.
- Prioritise readability over decoration.

## 7.2 Colour palette

| Use | Colour | Hex |
|---|---|---|
| Sidebar / deep navy | Dark navy | `#172438` |
| Main canvas | Off-white / light grey | `#F3F5F8` |
| Cards | White | `#FFFFFF` |
| Primary accent | Blue | `#2563EB` |
| Positive movement | Green | `#16A36A` |
| Negative movement | Red | `#DC4545` |
| Caution / watch | Amber | `#E5A32B` |
| Secondary text | Slate grey | `#64748B` |

## 7.3 Metric colour logic

Never colour every positive numeric movement green and every negative movement red.

Examples:
- Lower CPC is generally favourable.
- Lower CPA is generally favourable.
- Higher CTR is generally favourable, subject to campaign context.
- Higher ROAS is generally favourable.
- Higher spend is not automatically favourable or unfavourable.
- Higher frequency may be expected for some objectives but may indicate fatigue in others.
- More impressions are not automatically better if outcomes deteriorate.

Use objective-aware and metric-aware conditional formatting.

---

# 8. Source Export Specification

All source exports should be daily-grain and use a consistent reporting period, account, timezone, currency, attribution setting and export configuration.

The CSV templates in the companion starter pack define canonical field names. Meta Ads Manager may use different labels or may not expose every field in every account/report. Power Query must map the actual downloaded labels to the canonical schema.

## 8.1 Required exports

### A. Campaign Daily

**Meta reporting level:** Campaign  
**Breakdown:** Daily date only  
**Purpose:** Campaign-level performance and campaign-scope reach/frequency.

Canonical fields:
- `report_date`
- `campaign_id`
- `campaign_name`
- `objective`
- `buying_type`
- `campaign_status`
- `delivery_status`
- `daily_budget`
- `lifetime_budget`
- `amount_spent`
- `impressions`
- `reach`
- `frequency`
- `clicks_all`
- `link_clicks`
- `outbound_clicks`
- `landing_page_views`
- `link_ctr`
- `link_cpc`
- `cpm`
- `results`
- `result_type`
- `cost_per_result`
- `reporting_currency`
- `account_id`

### B. Ad Set Daily

**Meta reporting level:** Ad Set  
**Breakdown:** Daily date only  
**Purpose:** Ad set delivery, budget and performance analysis.

Canonical fields:
- `report_date`
- `campaign_id`
- `campaign_name`
- `adset_id`
- `adset_name`
- `optimization_goal`
- `billing_event`
- `adset_status`
- `delivery_status`
- `daily_budget`
- `lifetime_budget`
- `amount_spent`
- `impressions`
- `reach`
- `frequency`
- `link_clicks`
- `outbound_clicks`
- `landing_page_views`
- `link_ctr`
- `link_cpc`
- `cpm`
- `results`
- `result_type`
- `cost_per_result`
- `reporting_currency`
- `account_id`

### C. Ad Daily

**Meta reporting level:** Ad  
**Breakdown:** Daily date only  
**Purpose:** Ad-level performance and creative analysis.

Canonical fields:
- `report_date`
- `campaign_id`
- `campaign_name`
- `adset_id`
- `adset_name`
- `ad_id`
- `ad_name`
- `creative_id`
- `ad_status`
- `delivery_status`
- `amount_spent`
- `impressions`
- `reach`
- `frequency`
- `clicks_all`
- `link_clicks`
- `outbound_clicks`
- `landing_page_views`
- `link_ctr`
- `link_cpc`
- `cpm`
- `results`
- `result_type`
- `cost_per_result`
- `video_plays`
- `thruplays`
- `video_plays_3s`
- `reporting_currency`
- `account_id`

### D. Placement Daily

**Meta reporting level:** Ad with breakdown  
**Breakdown:** Publisher platform + platform position; device platform if available  
**Purpose:** Compare placement performance.

Canonical fields:
- `report_date`
- `campaign_id`
- `adset_id`
- `ad_id`
- `publisher_platform`
- `platform_position`
- `device_platform`
- `amount_spent`
- `impressions`
- `reach`
- `link_clicks`
- `outbound_clicks`
- `results`
- `result_type`
- `reporting_currency`
- `account_id`

### E. Demographics Daily

**Meta reporting level:** Ad with breakdown  
**Breakdown:** Age + gender  
**Purpose:** Compare audience demographics.

Canonical fields:
- `report_date`
- `campaign_id`
- `adset_id`
- `ad_id`
- `age_range`
- `gender`
- `amount_spent`
- `impressions`
- `reach`
- `link_clicks`
- `outbound_clicks`
- `results`
- `result_type`
- `reporting_currency`
- `account_id`

### F. Geography Daily

**Meta reporting level:** Ad with breakdown  
**Breakdown:** Country + region; DMA where available  
**Purpose:** Geographic delivery and efficiency analysis.

Canonical fields:
- `report_date`
- `campaign_id`
- `adset_id`
- `ad_id`
- `country`
- `region`
- `dma`
- `amount_spent`
- `impressions`
- `reach`
- `link_clicks`
- `outbound_clicks`
- `results`
- `result_type`
- `reporting_currency`
- `account_id`

### G. Actions Daily

**Meta reporting level:** Ad with action/conversion breakdown  
**Breakdown:** Action type; retain attribution context  
**Purpose:** Support multiple objectives and conversion actions.

Canonical fields:
- `report_date`
- `campaign_id`
- `adset_id`
- `ad_id`
- `action_type`
- `action_value`
- `action_attribution_window`
- `conversion_value`
- `conversion_value_currency`
- `reporting_currency`
- `account_id`

Examples of action types may include leads, purchases, add-to-cart, initiate checkout, registrations, landing page views or other events. The exact action names and fields must be confirmed from the real Meta export. Do not hard-code an assumed action list as if every account will expose it.

## 8.2 Export configuration governance

For every export, record:
- Original filename.
- Export timestamp.
- Reporting start date.
- Reporting end date.
- Reporting scope.
- Breakdown dimensions.
- Attribution setting.
- Ad account ID.
- Currency.
- Account timezone.
- Source platform.
- Export schema/configuration version.
- Whether the file is approved for refresh.

If attribution, currency, timezone, breakdown or scope changes, treat the export as a different reporting configuration. Never silently merge unlike configurations.

## 8.3 Export period and re-export strategy

- Export daily records for the reporting period.
- Re-export overlapping dates when Meta data may have updated.
- Preserve every original export in the raw archive.
- In curated facts, retain the latest approved row per complete natural key, but only within the same reporting configuration.
- Record which file supplied the retained record.
- Keep the weekly review window consistent.

---

# 9. Folder Structure

Use the following project structure. The root folder path should be configurable and not hard-coded in multiple queries.

```text
META_ADS_ANALYTICS/
│
├── 01_RAW_EXPORTS/
│   ├── Campaign_Daily/
│   ├── AdSet_Daily/
│   ├── Ad_Daily/
│   ├── Placement/
│   ├── Demographics/
│   ├── Geography/
│   └── Actions/
│
├── 02_MASTER_DATA/
│   ├── Campaign_Master.csv
│   ├── AdSet_Master.csv
│   ├── Ad_Master.csv
│   ├── Creative_Master.csv
│   ├── Objective_Action_Map.csv
│   └── Export_Metadata.csv
│
├── 03_ASSETS/
│   ├── Images/
│   ├── Videos/
│   └── Thumbnails/
│
├── 04_POWER_BI/
│   └── Meta_Ads_Weekly.pbix
│
├── 05_REPORTS/
│   ├── Weekly/
│   └── Monthly/
│
├── 06_DOCUMENTATION/
│   ├── Data_Dictionary.xlsx
│   ├── Metric_Definitions.xlsx
│   ├── Export_Instructions.md
│   └── Data_Quality_Log.xlsx
│
└── 07_ARCHIVE/
```

Folder rules:
- Raw exports are immutable. Never edit source CSVs to fix a problem.
- Correct mappings in master files or transformation logic.
- Keep assets under the assets folder if manually downloaded.
- Keep generated PDFs separate from raw source files.
- Do not commit account exports, personal information or private assets to a public Git repository.

---

# 10. Master Data Design

## 10.1 Campaign Master

Fields:
- `campaign_id` — stable Meta ID; primary key.
- `campaign_name_canonical` — reporting-friendly campaign name.
- `objective_group` — business category such as Awareness, Traffic, Engagement, Leads, Sales.
- `primary_kpi` — the key outcome for this campaign.
- `business_owner` — optional internal owner.
- `active_from`
- `active_to`
- `notes`

## 10.2 Ad Set Master

Fields:
- `adset_id` — stable Meta ID.
- `campaign_id`
- `adset_name_canonical`
- `audience_name`
- `audience_type` — e.g. Broad, Interest, Custom, Lookalike, Retargeting.
- `targeting_notes`
- `active_from`
- `active_to`
- `notes`

Do not store sensitive personal data in targeting notes.

## 10.3 Ad Master

Fields:
- `ad_id` — stable Meta ID.
- `adset_id`
- `campaign_id`
- `ad_name_canonical`
- `creative_id`
- `landing_page_url`
- `utm_campaign`
- `utm_content`
- `active_from`
- `active_to`
- `notes`

## 10.4 Creative Master

Fields:
- `creative_id`
- `creative_name`
- `creative_format` — image, video, carousel, etc.
- `creative_concept`
- `message_angle`
- `product_or_service`
- `image_url`
- `video_url`
- `manual_asset_path`
- `thumbnail_path`
- `asset_owner`
- `first_used_date`
- `last_used_date`
- `notes`

If Meta does not expose a reliable creative ID in the export, manually map the ad ID to a creative ID through Ad Master.

## 10.5 Objective Action Map

Fields:
- `objective_group`
- `meta_objective`
- `optimization_goal`
- `action_type`
- `action_label`
- `is_primary_kpi`
- `include_in_roas`
- `notes`

This table is central to multi-objective reporting. It defines which action should be used as the primary KPI for each relevant objective/optimisation context.

Do not assume that every action type should contribute to ROAS. Only value-bearing conversion actions intended for revenue reporting should be included.

---

# 11. Data Model and Fact Table Architecture

## 11.1 Critical modelling principle

Do not create one giant fact table by appending campaign, ad set and ad reporting exports together.

Each Meta report level has its own metric scope. Reach and frequency are especially sensitive to scope. Keep each fact table separate.

## 11.2 Fact tables

### `fact_Campaign_Daily`
Grain: one row per `report_date + campaign_id`.

Contains campaign-level spend, impressions, reach, frequency, clicks and Meta result metrics.

Natural key:
- `report_date`
- `campaign_id`

### `fact_AdSet_Daily`
Grain: one row per `report_date + adset_id`.

Natural key:
- `report_date`
- `adset_id`

### `fact_Ad_Daily`
Grain: one row per `report_date + ad_id`.

Natural key:
- `report_date`
- `ad_id`

### `fact_Placement`
Grain: one row per date, ad, publisher platform and platform position. Add device platform to the key if it is included in the export.

Natural key:
- `report_date`
- `ad_id`
- `publisher_platform`
- `platform_position`
- `device_platform` when present

### `fact_Demographics`
Grain: one row per date, ad, age range and gender.

Natural key:
- `report_date`
- `ad_id`
- `age_range`
- `gender`

### `fact_Geography`
Grain: one row per date, ad, country and region. Add DMA if it is part of the selected breakdown.

Natural key:
- `report_date`
- `ad_id`
- `country`
- `region`
- `dma` when present

### `fact_Actions`
Grain: one row per date, ad, action type and attribution window. If Meta provides additional action dimensions, include them in the grain.

Natural key:
- `report_date`
- `ad_id`
- `action_type`
- `action_attribution_window`

## 11.3 Dimensions

Recommended dimensions:
- `dim_Date`
- `dim_Campaign`
- `dim_AdSet`
- `dim_Ad`
- `dim_Creative`
- `dim_ObjectiveAction`
- Optional `dim_Placement`
- Optional `dim_Geography`
- Optional `dim_Action`

## 11.4 Relationships

- Dimensions should filter facts through one-to-many relationships.
- Prefer single-direction filtering from dimensions to facts.
- Avoid fact-to-fact relationships.
- Avoid unnecessary bidirectional relationships.
- Use stable IDs as keys, not names.
- Use a proper Date dimension for time intelligence.
- Ensure every fact has the correct date relationship.

Campaign, ad set and ad hierarchy should be represented through dimensions and their IDs. Do not create ambiguous many-to-many relationships just to make drill-down work.

## 11.5 Account-level reach

If account-level unique reach is required, use an account-level Meta export at account scope.

Do not calculate account unique reach by summing:
- Ad reach.
- Ad set reach.
- Campaign reach.
- Daily reach.

Those values overlap because the same person can be reached by multiple ads, ad sets, campaigns and on multiple dates.

If no account-level report is available, omit account unique reach or label a scope-specific reach measure clearly.

---

# 12. Metric Definitions and DAX Requirements

Create a dedicated `Measures` table in Power BI to hold DAX measures.

The following are conceptual patterns. Final DAX must be adapted to the actual canonical column names, relationships and action mapping.

## 12.1 Additive base measures

```DAX
Total Spend =
SUM ( fact_Ad_Daily[amount_spent] )

Total Impressions =
SUM ( fact_Ad_Daily[impressions] )

Total Link Clicks =
SUM ( fact_Ad_Daily[link_clicks] )

Total Outbound Clicks =
SUM ( fact_Ad_Daily[outbound_clicks] )
```

These measures are examples for the ad-level context. Use the matching fact table for campaign- or ad-set-level visuals.

## 12.2 Ratio measures

```DAX
Link CTR =
DIVIDE ( [Total Link Clicks], [Total Impressions] )

Link CPC =
DIVIDE ( [Total Spend], [Total Link Clicks] )

CPM =
DIVIDE ( [Total Spend] * 1000, [Total Impressions] )
```

Never average exported CTR, CPC or CPM row values for an aggregate. Recalculate from the underlying numerator and denominator.

## 12.3 Reach and frequency

Use reach from the fact table matching the reporting scope.

Campaign-scope example:
```DAX
Campaign Reach =
SUM ( fact_Campaign_Daily[reach] )

Campaign Frequency =
DIVIDE (
    SUM ( fact_Campaign_Daily[impressions] ),
    [Campaign Reach]
)
```

This campaign measure is only valid when the selected campaign context is appropriate. Do not use it as unique account reach by summing across campaigns.

Frequency should be calculated at a matching scope and should not be summed. Daily frequency should not be averaged without weighting.

## 12.4 Action measures

The exact raw `action_type` strings must be confirmed from real Meta exports and mapped through Objective Action Map.

Conceptual example:
```DAX
Total Leads =
CALCULATE (
    SUM ( fact_Actions[action_value] ),
    dim_ObjectiveAction[action_label] = "Lead"
)

Total Purchases =
CALCULATE (
    SUM ( fact_Actions[action_value] ),
    dim_ObjectiveAction[action_label] = "Purchase"
)
```

Cost per action:
```DAX
Cost Per Lead =
DIVIDE ( [Total Spend], [Total Leads] )

Cost Per Purchase =
DIVIDE ( [Total Spend], [Total Purchases] )
```

The spend measure must be filtered to the same entity/date context as the action measure. Ensure the relationship model supports the action context correctly.

ROAS:
```DAX
ROAS =
DIVIDE ( [Purchase Conversion Value], [Total Spend] )
```

Only include mapped conversion values and ensure conversion currency aligns with spend currency. Document the attribution window.

## 12.5 Video measures

```DAX
Total Video Plays =
SUM ( fact_Ad_Daily[video_plays] )

Total ThruPlays =
SUM ( fact_Ad_Daily[thruplays] )

Cost Per ThruPlay =
DIVIDE ( [Total Spend], [Total ThruPlays] )
```

Only show video measures where relevant and available.

## 12.6 Comparison periods

### Week over week
Selected reporting period versus the immediately preceding equal-length period. For a standard weekly review, compare one seven-day block with the preceding seven-day block.

### Month over month
- For completed months: compare full calendar month with previous full calendar month.
- For an incomplete current month: compare elapsed days in the current month with the same elapsed-day range in the previous month.
- Clearly label partial-month comparisons.

### Previous four-week average
Compare the selected completed week against the average of the previous four completed weeks. Exclude the current selected week from the baseline.

Example patterns only:
```DAX
Spend Previous Week =
CALCULATE (
    [Total Spend],
    DATEADD ( dim_Date[Date], -7, DAY )
)

Spend WoW Change % =
DIVIDE (
    [Total Spend] - [Spend Previous Week],
    [Spend Previous Week]
)
```

Production implementation must handle date selection, week boundaries, partial weeks and incomplete months explicitly. Add `WeekStart`, `WeekEnd`, `MonthStart`, `MonthLabel`, `Year` and related columns to `dim_Date`.

## 12.7 Favourable/unfavourable movement

Metric direction must be configured by metric:
- Higher is generally better: CTR, ROAS, conversion volume (when quality and spend are considered).
- Lower is generally better: CPC, CPA, CPM (depending on objective and context).
- Context-dependent: spend, impressions, reach, frequency.

Do not use a single generic rule that marks all positive changes green.

---

# 13. Power Query Implementation Architecture

## 13.1 Parameters

Create parameters for:
- `pRootFolder`
- `pAccountId`
- `pAccountTimezone`
- `pReportingCurrency`
- `pApprovedExportVersion` or equivalent configuration control

Avoid hard-coding the same folder path in multiple queries.

## 13.2 Staging queries

Create connection-only staging queries:
- `stg_Campaign_Raw`
- `stg_AdSet_Raw`
- `stg_Ad_Raw`
- `stg_Placement_Raw`
- `stg_Demographics_Raw`
- `stg_Geography_Raw`
- `stg_Actions_Raw`
- `stg_Export_Metadata`

Each staging query should:
- Read all CSV files from its dedicated folder.
- Combine files with compatible schemas.
- Retain source filename.
- Retain source folder and import timestamp where practical.
- Preserve original source columns for audit.
- Avoid loading staging tables to the model unless required for debugging.

## 13.3 Reusable Power Query functions

Recommended functions:
- `fx_ImportCsv`
- `fx_NormaliseMetaExport`
- `fx_ValidateSchema`
- `fx_KeepLatestApproved`
- Optional `fx_ParseDate`
- Optional `fx_ParseNumber`

Functions should be documented and reusable, not duplicated with slightly different logic for every export type.

## 13.4 Standardisation

For every export:
- Rename actual Meta column labels to canonical names.
- Trim text fields.
- Preserve IDs as Text.
- Parse dates using explicit locale and account timezone rules.
- Parse numeric values using explicit culture/locale.
- Preserve blanks as null.
- Standardise currency codes.
- Standardise objective and status values only through explicit mapping tables.
- Do not discard unknown source fields in staging.

## 13.5 Validation

Validate:
- Required columns exist.
- IDs are not null where required.
- Dates are valid.
- Spend is not negative unless a documented adjustment explains it.
- Impressions are non-negative.
- Natural keys are unique after deduplication.
- Currency is consistent.
- Timezone is consistent.
- Attribution configuration matches.
- Action types are mapped or flagged.
- Creative IDs are mapped or flagged.
- Date coverage is within the expected export period.

Do not silently drop invalid rows. Send them to a QA/error output where possible.

## 13.6 Deduplication and replacement

Exports may overlap. Keep raw files unchanged.

For the curated data:
1. Build the complete natural key for each fact.
2. Join export metadata.
3. Partition only records with the same account, scope, breakdown, attribution setting, currency, timezone and export version.
4. Within each compatible partition, sort by export timestamp / approval timestamp.
5. Keep the latest approved row for each natural key.
6. Retain source filename and export timestamp on the curated record.

If export settings differ, do not replace one configuration with another. Quarantine or separate the configuration and request a decision.

## 13.7 Curated queries

Load:
- `fact_Campaign_Daily`
- `fact_AdSet_Daily`
- `fact_Ad_Daily`
- `fact_Placement`
- `fact_Demographics`
- `fact_Geography`
- `fact_Actions`

Dimensions:
- `dim_Date`
- `dim_Campaign`
- `dim_AdSet`
- `dim_Ad`
- `dim_Creative`
- `dim_ObjectiveAction`

---

# 14. Creative Asset Management

## 14.1 Hybrid asset workflow

Creative images may not be available as stable URLs in a normal Ads Manager export. Build a resilient mapping workflow.

1. Load ad-level export.
2. Read `creative_id` if available.
3. Join Ad Master to Creative Master.
4. Use `image_url` when it is a stable and accessible URL.
5. If unavailable, save the asset manually in `03_ASSETS/Images` or `03_ASSETS/Thumbnails`.
6. Populate `manual_asset_path` and/or `thumbnail_path`.
7. If the ad has no creative ID, manually map `ad_id` to `creative_id` in Ad Master.
8. Display a placeholder if no asset is mapped.
9. Include missing asset mappings in Data Health.

Do not use a short-lived authenticated preview URL as the only permanent asset reference. Respect account permissions and platform terms when saving assets.

## 14.2 Creative taxonomy

Recommended tags:
- Format: Static, Video, Carousel, Collection, Other.
- Concept: Product demo, Testimonial, Offer, Lifestyle, Educational, UGC, Brand, Seasonal, Other.
- Message angle: Price, Quality, Convenience, Trust, Feature, Benefit, Urgency, Other.
- Product/service: internal category or product label.

Use controlled vocabulary where possible so creative reporting remains consistent.

---

# 15. Data Quality and Reconciliation

## 15.1 Data quality checks

Create a QA table or output with:
- Missing IDs.
- Missing dates.
- Duplicate natural keys.
- Negative spend.
- Unexpected currency.
- Inconsistent account timezone.
- Attribution mismatch.
- Unknown action types.
- Unmapped campaigns/ad sets/ads.
- Missing creative mapping.
- Broken or unavailable creative asset.
- Unexpected schema changes.
- Date gaps.
- Unapproved files.

## 15.2 Reconciliation checks

Compare the same reporting period across the campaign, ad set and ad exports for additive metrics such as spend, impressions and clicks where the definitions and report settings align.

Differences may occur due to:
- Export timing.
- Attribution/reporting updates.
- Different selected columns or settings.
- Missing or filtered entities.
- Breakdown-specific reporting behaviour.

Create tolerance thresholds and flag variances. Do not force data to reconcile by altering raw exports.

Reach is not expected to reconcile by summation across reporting levels.

## 15.3 Missing values

- Null means unavailable or not reported.
- Zero means the metric was reported and its value was zero.
- Never replace every blank with zero automatically.
- Measures should handle division by zero safely.

---

# 16. Git and VS Code Project Practices

Although Power BI Desktop is the primary report authoring tool, use VS Code for documentation, Power Query M code drafts, DAX snippets, data validation scripts if later needed, and version control.

Recommended repository layout:

```text
meta-ads-weekly-reporting/
├── README.md
├── PROJECT_SPECIFICATION.md
├── .gitignore
├── docs/
│   ├── DATA_DICTIONARY.md
│   ├── EXPORT_INSTRUCTIONS.md
│   ├── METRIC_DEFINITIONS.md
│   ├── POWER_QUERY_PLAN.md
│   ├── QA_CHECKLIST.md
│   └── CHANGELOG.md
├── data/
│   ├── templates/
│   └── sample_data/
├── powerquery/
│   ├── parameters/
│   ├── functions/
│   ├── staging/
│   ├── curated/
│   └── dimensions/
├── dax/
│   ├── base_measures.dax
│   ├── action_measures.dax
│   ├── comparison_measures.dax
│   └── insight_measures.dax
├── assets/
│   ├── images/
│   ├── thumbnails/
│   └── creative_mapping/
├── powerbi/
│   └── Meta_Ads_Weekly.pbix
└── tests/
    ├── schema_checks/
    ├── reconciliation/
    └── sample_expected_results/
```

## 16.1 Git hygiene

- Do not commit live ad account exports unless the repository is private and approved for that data.
- Do not commit credentials, access tokens or personal information.
- Keep sample data synthetic or anonymised.
- Ignore generated temporary files and local configuration.
- Commit project documentation, M code, DAX and templates.
- Version the PBIX deliberately; binary diffs are not useful.
- Keep a changelog for metric definition and schema changes.

Suggested `.gitignore` entries:
```gitignore
# Private source data
data/raw/
META_ADS_ANALYTICS/01_RAW_EXPORTS/
META_ADS_ANALYTICS/03_ASSETS/

# Local configuration / secrets
.env
*.secret
local.settings.json

# Temporary / generated files
*.tmp
*.bak
~$*
.DS_Store
Thumbs.db
```

---

# 17. Phased Delivery Roadmap

## Phase 0 — Project setup and source validation

**Objective:** Confirm the real Meta export structure before implementing transformations.

Tasks:
1. Create the project folder and repository.
2. Copy the CSV templates into the data/template area.
3. Download a representative sample for each required export type from Meta Ads Manager.
4. Use the same account, reporting dates, currency, timezone and attribution settings.
5. Record export metadata.
6. Compare actual Meta column names with canonical template columns.
7. Confirm which action types are present.
8. Confirm whether result type, conversion value and attribution window can be exported as required.
9. Confirm whether creative IDs or asset URLs are exposed.
10. Update the data dictionary with actual source labels and availability.
11. Decide which optional exports can be supported reliably.

Deliverables:
- Sample exports.
- Actual-to-canonical column mapping.
- Confirmed action type list.
- Confirmed export settings.
- Updated data dictionary.
- Open issues list.

Acceptance criteria:
- Every required fact has at least one representative sample.
- Required columns and natural keys are confirmed.
- Missing/unsupported fields are documented rather than guessed.

## Phase 1 — Folder ingestion and Power Query staging

**Objective:** Ingest raw CSV exports reliably.

Tasks:
1. Create root folder parameter.
2. Create folder connector for each export type.
3. Combine files within each folder.
4. Add source filename and export metadata.
5. Build staging queries.
6. Preserve source columns.
7. Disable load for staging queries.
8. Handle empty folders gracefully.
9. Handle files with extra columns without silently corrupting the model.
10. Create a schema validation output.

Deliverables:
- Power Query staging layer.
- Folder parameters.
- Schema validation logic.
- Documentation of refresh process.

Acceptance criteria:
- Multiple CSVs per folder combine successfully.
- Empty folders do not break unrelated facts.
- A malformed file is flagged, not silently loaded.
- Source filename is traceable.

## Phase 2 — Standardisation, validation and deduplication

**Objective:** Create clean canonical datasets.

Tasks:
1. Map actual Meta labels to canonical fields.
2. Set correct data types.
3. Standardise date and numeric parsing.
4. Preserve IDs as text.
5. Join export metadata.
6. Validate required columns and IDs.
7. Detect duplicate natural keys.
8. Implement latest-approved-record replacement for overlapping exports.
9. Separate incompatible reporting configurations.
10. Create QA exception tables.
11. Retain source lineage.

Deliverables:
- Reusable M functions.
- Clean curated fact queries.
- QA exceptions output.
- Deduplication documentation.

Acceptance criteria:
- Re-exporting the same date range does not duplicate curated records.
- Incompatible attribution configurations are not merged.
- Invalid rows are visible in QA.
- Raw source files remain untouched.

## Phase 3 — Data model and dimensions

**Objective:** Build the star-schema-style semantic model.

Tasks:
1. Build Date dimension.
2. Build Campaign, Ad Set, Ad and Creative dimensions.
3. Build Objective Action mapping dimension.
4. Build separate fact tables at their defined grains.
5. Create relationships.
6. Validate filter propagation.
7. Ensure no fact-to-fact joins.
8. Test hierarchy drill-down.
9. Test action mapping by objective.
10. Confirm reach scope.

Deliverables:
- Power BI model.
- Relationship diagram.
- Dimension and fact documentation.

Acceptance criteria:
- Campaign, Ad Set and Ad visuals use the correct facts.
- Filters behave predictably.
- No accidental many-to-many relationship duplicates totals.
- Reach is scope-labelled and not incorrectly summed.

## Phase 4 — DAX measures and comparison logic

**Objective:** Build reusable, correct measures.

Tasks:
1. Create Measures table.
2. Add base spend, impressions, clicks and video measures.
3. Add CTR, CPC and CPM ratio measures.
4. Add scope-specific reach/frequency measures.
5. Add objective-aware action measures.
6. Add CPA and ROAS measures.
7. Add WoW measures.
8. Add MoM measures with partial-month handling.
9. Add previous-four-week baseline measures.
10. Add favourable/unfavourable direction logic.
11. Test edge cases: zero denominator, missing values, partial dates and no previous-period data.

Deliverables:
- DAX measure catalogue.
- Metric definition sheet.
- Comparison validation results.

Acceptance criteria:
- Ratios recalculate from numerator and denominator.
- Action measures select the correct event.
- Comparison periods are correctly aligned.
- No misleading zero or blank treatment.

## Phase 5 — Dashboard UX and visualisation

**Objective:** Build the five-page interactive report.

Tasks:
1. Create theme and navigation.
2. Create global date and objective filters.
3. Build Executive Overview.
4. Build Campaign & Ad Set Analysis.
5. Build Creative & Ad Performance.
6. Build Audience & Placement.
7. Build Insights & Recommendations.
8. Add drill-through and tooltips.
9. Add data freshness and QA indicators.
10. Apply metric-aware conditional formatting.
11. Test desktop layout and common screen sizes.
12. Review visual density and readability.

Deliverables:
- Five-page Power BI report.
- Navigation and filter behaviour.
- Creative gallery.
- Drill-through experience.

Acceptance criteria:
- Every page answers its defined business question.
- Global filters work consistently.
- Different objective types are not misleadingly combined.
- Creative previews use the URL/manual fallback process.
- Drill-down works Campaign → Ad Set → Ad.

## Phase 6 — Insights and management PDF

**Objective:** Turn dashboard outputs into a repeatable management report.

Tasks:
1. Define configurable insight thresholds.
2. Build positive movement rules.
3. Build deterioration rules.
4. Build anomaly flags.
5. Create action recommendation structure.
6. Design six-page PDF layout.
7. Add reporting period, comparison basis and caveats.
8. Export sample weekly PDF.
9. Review with management audience.
10. Refine layout and content hierarchy.

Deliverables:
- Insights page.
- Six-page PDF layout.
- Weekly reporting checklist.

Acceptance criteria:
- PDF matches dashboard numbers.
- Each comparison is labelled.
- Insights are evidence-based and caveated.
- PDF is readable and concise.

## Phase 7 — User acceptance testing and release

**Objective:** Verify reliability before regular use.

Tasks:
1. Test with at least two reporting periods.
2. Test overlapping re-exports.
3. Test missing and malformed files.
4. Test unknown action types.
5. Test missing creative assets.
6. Test partial month comparisons.
7. Reconcile additive metrics across reporting levels.
8. Review reach limitations.
9. Test PDF export.
10. Document refresh and recovery steps.
11. Freeze first-release metric definitions.
12. Tag release version.

Deliverables:
- UAT checklist and results.
- Known limitations.
- Release notes.
- Final operating procedure.

Acceptance criteria:
- No unresolved critical data-quality issues.
- Core metrics pass validation.
- Refresh procedure is repeatable.
- Weekly PDF can be produced without rebuilding the model.

## Phase 8 — Post-release enhancements

Only after the first release is stable, consider:
- Meta Marketing API ingestion.
- Automated asset metadata extraction.
- More sophisticated creative fatigue detection.
- Automated insight narratives.
- Multi-account support.
- Scheduled PDF delivery.
- Power BI Service publishing and access management.
- Additional attribution or website analytics integration.

---

# 18. Testing Strategy

## 18.1 Unit tests / transformation tests

Test:
- Date parsing.
- Numeric parsing.
- ID preservation.
- Column mapping.
- Required-field validation.
- Natural key construction.
- Duplicate resolution.
- Action mapping.
- Creative mapping.

## 18.2 Model tests

Test:
- Dimension-to-fact relationships.
- Campaign hierarchy.
- Date filtering.
- Objective filtering.
- Action type filtering.
- Placement and demographic filtering.
- Reach scope behaviour.
- No duplicate amplification due to joins.

## 18.3 Metric tests

Use hand-calculated sample rows to validate:
- Spend.
- Impressions.
- CTR.
- CPC.
- CPM.
- Frequency.
- CPA.
- ROAS.
- WoW.
- MoM.
- Four-week average.

Example:
- Spend = 1,000
- Impressions = 50,000
- Link clicks = 500
- Purchases = 10
- Purchase value = 5,000

Expected:
- CTR = 1%
- CPC = 2
- CPM = 20
- Cost per purchase = 100
- ROAS = 5.0

These are synthetic test values, not campaign benchmarks.

## 18.4 Edge cases

- Zero impressions.
- Zero clicks.
- Zero actions.
- Null action values.
- Missing reach.
- Duplicate date/entity rows.
- Overlapping exports.
- Export schema changed.
- Unknown action type.
- Missing creative.
- Broken image URL.
- Partial month.
- Campaign paused mid-period.
- Campaign renamed.
- Ad moved or recreated under a new ID.
- Currency mismatch.
- Attribution mismatch.

---

# 19. Security, Privacy and Operational Controls

- Store source exports locally in an access-controlled location.
- Do not commit private exports to a public repository.
- Do not store Meta passwords, access tokens or credentials in source code.
- Avoid collecting or exposing personally identifiable audience data.
- Use aggregated audience breakdowns only.
- Restrict access to the PBIX and exported PDFs as appropriate.
- Follow company policies for campaign and commercial data.
- Keep raw source exports for audit, subject to company retention policy.

---

# 20. Operating Procedure

## Weekly routine

1. Select the reporting period in Meta Ads Manager.
2. Export Campaign Daily.
3. Export Ad Set Daily.
4. Export Ad Daily.
5. Export Actions Daily.
6. Export Placement and Demographics.
7. Export Geography if it is required for that week.
8. Save files into the correct raw folders.
9. Add each export to Export Metadata.
10. Verify account ID, date range, currency, timezone, attribution and breakdown.
11. Mark the export approved.
12. Refresh Power BI.
13. Review Data Health.
14. Resolve errors or document exceptions.
15. Review all five dashboard pages.
16. Export the six-page PDF.
17. Save the PDF under `05_REPORTS/Weekly`.
18. Preserve raw exports unchanged.

## File naming convention

Suggested:
```text
META_<REPORTTYPE>_<ACCOUNTID>_<YYYYMMDD>_<YYYYMMDD>_<EXPORTDATETIME>.csv
```

Example:
```text
META_AD_DAILY_ACT123_20261201_20261207_20261208T093000.csv
```

Use the actual account ID and export timestamp. Do not use a filename as the sole source of truth for reporting settings; retain the metadata register.

---

# 21. Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Meta export columns differ from template | Refresh failure or wrong mapping | Validate real samples in Phase 0; centralise mapping |
| Reach incorrectly summed | Misleading audience metrics | Separate facts and scope-specific measures |
| Different objectives combined | Misleading result comparisons | Objective Action Map and result_type |
| Attribution settings change | Invalid comparisons | Track configuration metadata and separate versions |
| Overlapping exports | Duplicate data | Natural-key deduplication and latest approved record |
| Creative URLs expire | Missing previews | Manual asset fallback |
| Action names vary | Incorrect conversion totals | Preserve raw action_type and maintain mapping |
| Missing days | Incomplete weekly report | Date coverage QA |
| Ratio metrics averaged | Incorrect CTR/CPC/CPM | Recalculate from totals |
| Currency mismatch | Incorrect spend/ROAS | Validate currency before load |
| Timezone mismatch | Daily data shifts | Use account timezone consistently |
| PBIX not easily diffable in Git | Versioning difficulty | Version M/DAX/docs and tag PBIX releases |

---

# 22. Open Decisions to Confirm During Implementation

Do not block initial setup on assumptions. Capture these during Phase 0:

1. Actual Meta ad account timezone.
2. Reporting currency.
3. Exact account-level reporting scope available.
4. Attribution setting to standardise on.
5. Actual Meta objective labels in use.
6. Actual optimisation goals.
7. Actual action_type strings.
8. Availability of conversion values.
9. Availability of stable creative IDs.
10. Availability and durability of image/video URLs.
11. Whether Geography is required every week.
12. Minimum delivery thresholds for creative ranking.
13. Exact week definition (e.g. Monday–Sunday) and reporting cut-off.
14. Whether PDF needs a company logo/brand treatment.
15. Whether Power BI report will remain local or be shared through Power BI Service.

Document decisions in `docs/CHANGELOG.md` or a project decision log.

---

# 23. Instructions for the AI Coding Assistant in VS Code

You are the technical implementation assistant for this project. Treat this document as the authoritative product and technical specification.

## 23.1 Working rules

1. Do not attempt to build every phase in one large code dump.
2. Work phase by phase, in the order defined above.
3. Before writing production transformation logic, inspect actual sample Meta exports.
4. Never invent column names, action types or export capabilities. If unknown, ask for a sample or mark the field as pending validation.
5. Preserve the distinction between campaign, ad set and ad fact grains.
6. Never sum reach across ads, ad sets, campaigns or dates.
7. Never average CTR, CPC or CPM to calculate rolled-up values.
8. Keep action types and result types explicit.
9. Keep raw source files unchanged.
10. Build reusable Power Query functions rather than repeated one-off transformations.
11. Add data-quality checks as part of ingestion, not as a later optional task.
12. Document every non-obvious transformation and metric definition.
13. Use synthetic sample data for tests when live exports are not available.
14. Do not add paid services or external dependencies without explicit approval.
15. Do not expose secrets or private exports in Git.
16. If a requirement conflicts with the available Meta export fields, explain the limitation and propose the safest alternative.

## 23.2 Start-up instructions

At the beginning:
1. Inspect the repository and current files.
2. Read this specification fully.
3. Identify what already exists and what is missing.
4. Create a concise implementation checklist for Phase 0.
5. Ask the user for real sample exports only where required.
6. Do not start dashboard styling before the data model and metrics are validated.

## 23.3 Expected response format from the AI assistant

At the end of each phase, report:
- What was created.
- Files changed.
- Decisions made.
- Tests run and results.
- Known limitations.
- Remaining tasks.
- Exact next step.

Do not claim a phase is complete unless its acceptance criteria have been checked.

## 23.4 First task for the AI assistant

Begin with **Phase 0 — Project Setup and Source Validation**.

Create:
- Repository folder structure.
- README.
- Phase 0 checklist.
- Data dictionary draft.
- Export-to-canonical field mapping workbook or CSV.
- Export metadata template.
- Sample-data validation plan.

Then wait for actual Meta exports before finalising production Power Query mappings.

---

# 24. Final Build Principle

The priority order is:

1. Correct source data.
2. Correct grain and relationships.
3. Correct metric definitions.
4. Correct objective/action mapping.
5. Reliable refresh and QA.
6. Useful dashboard analysis.
7. Clear management storytelling.
8. Visual polish and automation.

A visually impressive dashboard built on incorrect reach, attribution or conversion logic is not a successful reporting system. Build the data foundation first, validate it with real Meta exports, and then build the dashboard on top of it.
