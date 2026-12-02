---
type: source
kind: report
title: "PG&E 2023 General Rate Case: Electric Distribution Relay and Station Battery Replacement"
author: ["Pacific Gas and Electric Company"]
issued: 2022-02-25
publisher: "California Public Utilities Commission"
link: "https://docs.cpuc.ca.gov/PublishedDocs/SupDoc/A2106021/4584/455004601.pdf"
report-number: "A.21-06-021; Exhibit PG&E-4"
accessed: 2026-10-11
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection","Installed OT patchability and replacement cycles","Supply and qualification of independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# PG&E 2023 General Rate Case: Electric Distribution Relay and Station Battery Replacement

**Provenance.** One note for the same rate-case work's relevant volumes: Electric Distribution workpapers, chapters 14–23, volume 2, 2022-02-25 errata/supplemental edition (canonical link); [testimony volume 3, 2021-11-05](https://docs.cpuc.ca.gov/PublishedDocs/SupDoc/A2106021/4258/421051063.pdf); [earlier workpaper version](https://docs.cpuc.ca.gov/PublishedDocs/SupDoc/A2106021/4501/447264199.pdf). Cost reader directly read relay table, battery scope and cover; parent read testimony and earlier-version indexed relay table. Repeated workpaper retrieval timed out.

On 2026-10-11 claude-1 downloaded the 497-page workpaper volume. claude-1 made an excerpt full text of the pages this note relies on: the cover, PDF p. 79, pp. 85–86 and pp. 131–132. Transcribing the whole tabular volume was not practical. claude-1 read those pages directly:
- f2's figures match WP 16-17/16-18 (PDF pp. 131–132).
- f3's battery scope and $300,000 match WP 15-43 (PDF p. 86).
- The 2023 battery unit cost of $324,961 now reads directly from Workpaper Table 15-35, which sits on PDF p. 79 under the page footer "WP 15-36".

The testimony volume was not re-read. Full text (excerpts): PG and E 2023 General Rate Case - Distribution Relay and Station Battery Replacement - Full text.

**Who is behind it.** PG&E seeks cost recovery and justifies renewal; chapter 16 witness David Carroll. Primary inventory and cost-basis evidence, not an independent audit or an immutable-layer bid.

## Facts
- PG&E reports "approximately 14,985 distribution electromechanical relays" (testimony p. 16-14, PDF p. 23), including about 2,408 transformer-protection relays averaging 27 years. Original utility inventory as represented in 2021 testimony. ^f1
- Forecast basis is "approximately $1,000,000 per terminal" (WP 16-18, PDF p. 132), using historical work and engineering judgment. Six bank examples contain 19 relays; average per relay $317,059; high-/low-complexity terminal averages $1,221,846/$579,340, labelled nominal dollars. Original 2022 workpapers; not independently verified invoices. ^f2
- Battery scope includes "battery itself and associated battery monitoring system" (WP 15-43, PDF p. 86), estimated about $300,000 each, ten replacements annually in 2022–26. Original forecast basis, 2022. ^f3

## Views
- PG&E proposes microprocessor replacement with integrated protection/automation/control and prioritizes by age and criticality. These goals differ from an immutable backup layer (testimony p. 16-14). ^v1

## Summary
This rate case joins utility inventory, scope and cost assumptions in one primary record. WP 16-17 allows associated building expansion, battery, grounding and HVAC work. Stand-alone relay programmes therefore need not resemble a bare relay purchase.

**Library interpretation:** the scope information is more useful than treating the high and low terminal averages as a universal retrofit range. These are conventional distribution-transformer modernization comparators. A high-consequence transmission site or generating unit may need different sensing, isolation, actuation and outage arrangements. Conversely, adding one independent permissive could be narrower than replacing a complete panel.

The legacy inventory proves electromechanical protection remained substantial at one large utility. It does not prove software-independent final trips, enabled Aurora protection or today's national fleet composition. The same filing proposes migration toward integrated numerical equipment, which further cautions against using inventory age as a continuing coverage measure.

For a pilot cost model, separate device purchases, engineering, wiring, construction, station power, outage/commissioning and programme overhead. Match quotations to that scope before comparing them with these figures. The record offers stronger anchors than an unsupported planning estimate, but cannot validate the earlier report's national budget or its ±50% uncertainty.

## Key numbers
- Relay examples: $514,600–$1,348,180 total project costs used in the forecast basis; terminal averages above.
- 2023 battery forecast: $324,961/unit (Workpaper Table 15-35, PDF p. 79), escalated from ~$300,000; forecast 10 units a year in 2022–2026 at $302,476–$352,008 each. Recorded battery replacements, 2016–2020: 2, 0, 4, 0 and 2 units, at $141,024–$565,311 a unit.
- Low-complexity terminal average as printed ($579,340) does not equal the mean of the three low-complexity per-terminal values ($586,810); a possible error in the workpaper (WP 16-18).
- Nominal US-dollar relay basis; no conversion to 2026 dollars.

## Methods and limits
Operator forecasting and historical project examples; eventual paid costs and commission adoption not checked. Battery forecast table rechecked directly on 2026-10-11. No independent cyber-protection specification or turbine retrofit price.
