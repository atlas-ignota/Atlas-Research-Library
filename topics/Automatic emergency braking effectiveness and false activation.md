---
type: topic
title: "Automatic emergency braking effectiveness and false activation"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Automatic emergency braking effectiveness and false activation

**Scope.** Observed AEB crash associations, prescribed performance tests, unexpected braking investigations, temporary disablement and software remedies. Separates warnings, AEB and other driver-assistance deceleration; allegations, defect findings, population counts and exposure rates retain their own endpoints. Neighbours: [[Product recalls and safety-stop implementation]], [[Autonomous-vehicle incident reporting and permit enforcement]] and [[Compulsory evidence for incident investigations]]. These are transport safety comparators, without an assumed transfer to AI shutdown design.

**Read this first.** These are attributed readings of existing library source notes, including the parallel reading summaries reviewed by this organizer. Original publications were not reopened here; their source notes preserve edition, reading scope, verification status and uncertainty.

## Overview

- **Cicchino finds substantial rear-end crash reductions alongside a rear-struck association.** The 2010–2014 observational comparison associates FCW+AEB with 50% fewer rear-end-striking crashes and 20% more rear-end-struck involvements; it does not classify the latter as false braking ([Cicchino 2017 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Cicchino%202017%20-%20forward%20collision%20warning%20and%20AEB%20crash%20rates.md)).
- **Performance depends on conditions and endpoints.** Cicchino's pedestrian study finds a 27% adjusted rate reduction overall but no demonstrated reduction in dark unlighted conditions; PARTS estimates 49% fewer front-to-rear crashes with a different control design ([Cicchino 2022 f3, f5](../sources/AI%20security%20and%20control/2026-10-19/Cicchino%202022%20-%20pedestrian%20AEB%20crash%20risk.md); [PARTS 2025 f2–f5](../sources/AI%20security%20and%20control/2026-10-19/PARTS%20MITRE%202025%20-%20real-world%20ADAS%20effectiveness.md)).
- **NHTSA's prescribed false-activation tests cover two scenarios.** Its 2024 rule rejects additional deceleration of 0.25 g or more in those tests and acknowledges that they are not comprehensive; its later response assumes unchanged fleet false-positive rates rather than measuring them ([NHTSA 2024 f7, v1](../sources/AI%20security%20and%20control/2026-10-19/FMVSS%20127%20-%20automatic%20emergency%20braking%20final%20rule%202024.md); [reconsideration f3, f4](../sources/AI%20security%20and%20control/2026-10-19/FMVSS%20127%20-%20response%20to%20reconsideration%20petitions%202024.md)).
- **Investigation closure and repair completion have bounded meanings.** Tesla's 2026 closure concerns ADAS deceleration distinct from AEB and is no finding that a defect cannot exist; Volvo's reported remedied total includes inspections and inventory returns ([ODI 2026 f1–f4, v2](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20PE22002%20-%20Tesla%20phantom-braking%20closure%202026.md); [Volvo 2023 f2, f4](../sources/AI%20security%20and%20control/2026-10-19/Volvo%2020V144%20-%20reported%20recall%20completion%202023.md)).

## Facts

### Observed crash associations and comparison designs

- Cicchino's 22-state, 2010–2014 analysis uses insured vehicle years and associates FCW+AEB with 50% fewer rear-end-striking crashes. The 20% higher rear-end-struck involvement rate is an association without false-braking classification or a causal mechanism finding ([Cicchino 2017 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Cicchino%202017%20-%20forward%20collision%20warning%20and%20AEB%20crash%20rates.md)).
- Cicchino's MY 2017–2020 pedestrian study uses 18 states' 2017–2020 crashes and finds 27% lower adjusted insured-year pedestrian-crash rates. It demonstrates no reduction in dark unlighted conditions, high speed-limit subgroups or turns; the serious/fatal estimate is inconclusive ([Cicchino 2022 f1–f5](../sources/AI%20security%20and%20control/2026-10-19/Cicchino%202022%20-%20pedestrian%20AEB%20crash%20risk.md)).
- PARTS/MITRE links equipment records for about 98 million vehicles with 2016–2023 crashes in 16 states. It estimates 49% fewer front-to-rear crashes (95% CI 48–50%) using rear-end-struck controls; all AEB vehicles also have FCW, and enabled/activated state is unavailable. Its 9% PAEB estimate uses a nonmotorist injury endpoint ([PARTS f1–f5](../sources/AI%20security%20and%20control/2026-10-19/PARTS%20MITRE%202025%20-%20real-world%20ADAS%20effectiveness.md)).

### Prescribed performance, dates and evidence limits

- NHTSA's May 2024 FMVSS 127 specifies general compliance in September 2029 and September 2030 for named special manufacturers. Its steel-plate/pass-through false-activation tests use 0.25 g additional deceleration, constrain deactivation controls and require default restoration with stated exceptions; the agency adopted no event-storage duty and says the tests are incomplete ([NHTSA f3, f7–f9, v1](../sources/AI%20security%20and%20control/2026-10-19/FMVSS%20127%20-%20automatic%20emergency%20braking%20final%20rule%202024.md)).
- NHTSA's January 2025 notice delays the November reconsideration amendment's effective date to March 20, 2025. It does not change the separate manufacturer-compliance deadline ([NHTSA delay f1, f2](../sources/AI%20security%20and%20control/2026-10-19/FMVSS%20127%20-%20January%202025%20effective-date%20delay.md)).
- OIRA's record, checked October 19, 2026, places RIN 2127-AM 69 at proposed-rule review, received September 10. The agenda proposes two more years and temporary repeated-trial flexibility; neither is an adopted change in this record ([OIRA f1, f2](../sources/AI%20security%20and%20control/2026-10-19/FMVSS%20127%20-%20planned%20amendments%20under%20OIRA%20review%202026.md)).
- NHTSA's November 2024 reconsideration response grants clarifications and denies other requests. It acknowledges insufficient frequency/dynamics data for false positives and models their rate as unchanged; that assumption excludes them from incremental costs and benefits, rather than demonstrating invariance ([NHTSA reconsideration f1, f3–f6](../sources/AI%20security%20and%20control/2026-10-19/FMVSS%20127%20-%20response%20to%20reconsideration%20petitions%202024.md)).

### Software defects, temporary disablement and repair reporting

- Honda's 15V301 filing describes roadside fences/guardrails triggering unexpected braking in a 19,502-vehicle recalled population. Its chronology records 94 unsuccessful reproduction tests before later reproduction; owners could turn CMBS off pending a free dealer software repair. Neither population nor testing count is a field failure rate ([Honda 2015 f1, f2, f4, f6](../sources/AI%20security%20and%20control/2026-10-19/Honda%2015V301%20-%20false%20CMBS%20braking%20and%20temporary%20disablement.md)).
- Volvo's March 2020 20V144 filing identifies missing software incompatible with new hardware, so AEB may not engage in a recalled 121,605-vehicle population. External testing led to a March 11 field-action decision and a free software upgrade; no related customer field cases were reported at filing ([Volvo recall f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Volvo%2020V144%20-%20AEB%20missing%20software%20code%20recall.md)).
- Volvo's completion report records actual April 9, 2020 notice and, in April 2023, 120,598 Total Remedied out of 121,605 recalled products. The definition includes inspection without needed remedy and return to inventory, so this is manufacturer administrative completion rather than independently verified successful installations ([Volvo completion f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Volvo%2020V144%20-%20reported%20recall%20completion%202023.md)).

### Investigation scope, complaints and closure

- ODI opened EA 24-002 on April 15, 2024 with an estimated 2,997,604-vehicle Honda scope. Its combined records list 93 injury incidents and 47 crashes, with 112 injuries in the checked table; these remain possible-defect reports. The October 19, 2026 bulk record has no closing date, without supplying current complaint totals ([ODI EA opening f1–f4](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20EA24002%20-%20Honda%20AEB%20engineering%20analysis%20opening%202024.md)).
- ODI's July 18, 2024 Honda request reports 1,397 inadvertent-activation reports and seeks false-positive/ROC requirements, stored event data, false-track handling, brake dynamics and override logic. This documents demanded evidence, without publishing the requested curve or proving compliance ([ODI information request f1–f4](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20EA24002%20-%20Honda%20information%20request%20on%20false%20positives%202024.md)).
- ODI's September 2019 Nissan opening uses a 553,860-vehicle population and 843 deduplicated reports, with 14 reported crashes. It investigates campaign adequacy rather than finding a defect; the October 2026 bulk file's blank closure field does not turn those historical counts into current totals ([ODI Nissan f1–f5](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20PE19010%20-%20Nissan%20false%20AEB%20opening%202019.md)).
- ODI closed Tesla PE 22-002 on June 29, 2026 without manufacturer action, distinguishing the investigated ADAS deceleration from AEB. It identified no collisions in the reviewed record and described accelerator overrides and low demonstrated hazard; closure expressly leaves open the possibility of a safety defect ([ODI Tesla closure f1–f4, v1, v2](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20PE22002%20-%20Tesla%20phantom-braking%20closure%202026.md)).
- Tesla's February 16, 2022 PE opening records 354 complaints over nine months and a 416,000-vehicle estimated scope. Its zero ODI harm rows and manufacturer TBD fields are preliminary; the 2026 retrospective says 314 by that date, an unexplained discrepancy ([ODI Tesla opening f1–f3](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20PE22002%20-%20Tesla%20phantom-braking%20opening%202022.md)).
- Honda PE 22-003 opened February 21, 2022 over 1,732,000 estimated vehicles and 278 complaints. Six reports allege collisions with minor injuries despite a zero Number of Injuries field; the conflicting form fields do not establish an absence of injury ([ODI Honda opening f1–f3](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20PE22003%20-%20Honda%20AEB%20opening%202022.md)).
- Honda's April 18, 2024 PE closure upgrades to engineering analysis and broadens model years. Its combined 84 injury incidents and 40 crash reports use a different scope/snapshot from the April 15 EA opening; the three-day date ordering and changing populations remain explicit ([ODI Honda upgrade f1–f3](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20PE22003%20-%20Honda%20AEB%20upgrade%202024.md)).

## Views

### Contested false-activation and deactivation choices

- The Alliance's June 2024 petition seeks lower test speeds and limited manual deactivation, predicting that earlier intervention increases false positives. Its European deactivation figures and simulations are interested-party submissions, without a measured incremental US false-positive rate ([Alliance f2–f4, v1–v3](../sources/AI%20security%20and%20control/2026-10-19/Alliance%20petition%20to%20reconsider%20FMVSS%20127%20-%20June%202024.md)).

## Contradictions

## Key numbers

Numerical claims retain their units, cohorts, periods and status in the source-specific bullets.

## Open questions

## Gaps

- Exposure-normalized false-activation, override and harm records linking actual deceleration, system state and postrepair performance.
- Final Honda EA 24-002 and Nissan PE 19-010 findings, the original NHTSA FRIA and outcomes of RIN 2127-AM 69; the retained source readings establish their dated status only.

## Sources
- [Federal Motor Vehicle Safety Standards; Automatic Emergency Braking Systems for Light Vehicles](../sources/AI%20security%20and%20control/2026-10-19/FMVSS%20127%20-%20automatic%20emergency%20braking%20final%20rule%202024.md) · tier 1 · standard · 2024
- [Federal Motor Vehicle Safety Standards; Automatic Emergency Braking Systems for Light Vehicles — Response to Petitions for Reconsideration](../sources/AI%20security%20and%20control/2026-10-19/FMVSS%20127%20-%20response%20to%20reconsideration%20petitions%202024.md) · tier 1 · standard · 2024
- [Information Request EA 24002-01 — Honda Collision Mitigation Braking System](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20EA24002%20-%20Honda%20information%20request%20on%20false%20positives%202024.md) · tier 1 · report · 2024
- [ODI Resume PE 19-010 — False Automatic Emergency Braking (Opening)](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20PE19010%20-%20Nissan%20false%20AEB%20opening%202019.md) · tier 1 · report · 2019
- [ODI Resume PE 22002 — Unexpected Brake Activation (Closing)](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20PE22002%20-%20Tesla%20phantom-braking%20closure%202026.md) · tier 1 · report · 2026

- [Petition for Reconsideration of Final Rule NHTSA Docket 2023-0021](../sources/AI%20security%20and%20control/2026-10-19/Alliance%20petition%20to%20reconsider%20FMVSS%20127%20-%20June%202024.md) · tier 2 · report · 2024
- [Effectiveness of forward collision warning and autonomous emergency braking systems in reducing front-to-rear crash rates](../sources/AI%20security%20and%20control/2026-10-19/Cicchino%202017%20-%20forward%20collision%20warning%20and%20AEB%20crash%20rates.md) · tier 2 · paper · 2017
- [Effects of automatic emergency braking systems on pedestrian crash risk](../sources/AI%20security%20and%20control/2026-10-19/Cicchino%202022%20-%20pedestrian%20AEB%20crash%20risk.md) · tier 2 · paper · 2022
- [Federal Motor Vehicle Safety Standards; Automatic Emergency Braking Systems for Light Vehicles — Delay of Effective Date](../sources/AI%20security%20and%20control/2026-10-19/FMVSS%20127%20-%20January%202025%20effective-date%20delay.md) · tier 3 · standard · 2025
- [Amendments to FMVSS No. 127; Light Vehicle Automatic Emergency Braking — RIN 2127-AM 69](../sources/AI%20security%20and%20control/2026-10-19/FMVSS%20127%20-%20planned%20amendments%20under%20OIRA%20review%202026.md) · tier 3 · webpage
- [Part 573 Safety Recall Report 15V-301](../sources/AI%20security%20and%20control/2026-10-19/Honda%2015V301%20-%20false%20CMBS%20braking%20and%20temporary%20disablement.md) · tier 2 · report · 2015
- [ODI Resume EA 24002 — Inadvertent Automatic Emergency Braking (Opening)](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20EA24002%20-%20Honda%20AEB%20engineering%20analysis%20opening%202024.md) · tier 2 · report · 2024
- [ODI Resume PE 22-002 — Unexpected Brake Activation (Opening)](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20PE22002%20-%20Tesla%20phantom-braking%20opening%202022.md) · tier 3 · report · 2022
- [ODI Resume PE 22-003 — Inadvertent Automatic Emergency Braking (Opening)](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20PE22003%20-%20Honda%20AEB%20opening%202022.md) · tier 3 · report · 2022
- [ODI Resume PE 22003 — Inadvertent Automatic Emergency Braking (Closing and Upgrade)](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20PE22003%20-%20Honda%20AEB%20upgrade%202024.md) · tier 3 · report · 2024
- [A Study on Real-world Effectiveness of Model Year 2015–2023 Advanced Driver Assistance Systems](../sources/AI%20security%20and%20control/2026-10-19/PARTS%20MITRE%202025%20-%20real-world%20ADAS%20effectiveness.md) · tier 2 · report · 2025
- [Part 573 Safety Recall Report 20V-144](../sources/AI%20security%20and%20control/2026-10-19/Volvo%2020V144%20-%20AEB%20missing%20software%20code%20recall.md) · tier 2 · report · 2020
- [Recall Annual Report 20V-144 — Automatic Emergency Braking May Not Engage](../sources/AI%20security%20and%20control/2026-10-19/Volvo%2020V144%20-%20reported%20recall%20completion%202023.md) · tier 2 · report · 2023