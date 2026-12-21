# Phase 0 Checklist — Project Setup and Source Validation

Legend: [x] done, [ ] open, **(you)** needs the user, **(me)** assistant can do once input exists.

## Scaffolding
- [x] Repo structure created
- [x] Spec committed as `PROJECT_SPECIFICATION.md`
- [x] README, `.gitignore`
- [x] Canonical CSV templates (`data/templates/`)
- [x] Export→canonical mapping CSV (labels blank = pending)
- [x] Data dictionary draft
- [x] Export metadata template
- [x] Validation plan, export instructions, decision log

## Blocked on real data
- [ ] **(you)** Confirm account ID, timezone, currency, attribution setting (spec §22 items 1–4)
- [ ] **(you)** Export one sample per type with identical date range/settings: Campaign, Ad Set, Ad, Placement, Demographics, Geography (optional), Actions
- [ ] **(you)** Register each export in `Export_Metadata`
- [ ] **(me)** Compare actual headers vs canonical; fill `meta_export_label` + `availability`
- [ ] **(me)** List actual `action_type` strings; draft `Objective_Action_Map`
- [ ] **(me)** Confirm: result_type, conversion value, attribution window exportable?
- [ ] **(me)** Confirm: creative_id and image/video URLs exposed? Durable?
- [ ] **(me)** Update data dictionary with confirmed availability; list optional exports to support
- [ ] **(you)** Decide open items: geography weekly?, week definition, min-delivery thresholds, branding, local vs Service

## Acceptance (spec §17 Phase 0)
- [ ] Every required fact has a representative sample
- [ ] Required columns and natural keys confirmed
- [ ] Missing/unsupported fields documented, not guessed
