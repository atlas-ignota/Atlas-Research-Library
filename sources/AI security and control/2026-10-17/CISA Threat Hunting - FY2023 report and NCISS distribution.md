---
type: "source"
kind: "report"
author: ["Cybersecurity and Infrastructure Security Agency"]
publisher: "U.S. Department of Homeland Security"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Incident severity scoring and crisis escalation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Threat Hunting: Fiscal Year 2023 Report to Congress"
issued: "2023-07-13"
link: "https://www.dhs.gov/sites/default/files/2023-08/23_0713_cisa_threat_hunting.pdf"
---

# Threat Hunting: Fiscal Year 2023 Report to Congress

**Provenance.** Congressional report found through searches for NCISS reassessment evidence. Read cover, director’s message, scoring/incident services pp.7–10. Visually verified Figure 3 on printed p.8 against a rendered PDF page; the original helper text omits the embedded table. FY2023 report title and FY2022 observation period are different clocks.

**Who is behind it.** CISA reporting to congressional appropriators under FY2023 DHS appropriations direction; signed by Director Jen Easterly. Original administrative activity data and institutional description, not an outside audit or a census of all US cyber incidents.

## Facts

- Figure 3 is headed "FY 2022 Incidents Reported to TH (Categorized by NCISS Score)" (p.8). Totals below are the table’s Totals row, not all federal incidents or a count of re-ratings. Original CISA FY2022 records. ^f1

| Report label | Score range | FY2022 incidents |
| --- | --- | --- |
| Baseline | 0–29 | 283 |
| Minimal | 30–49 | 312 |
| Low | 50–59 | 60 |
| Medium | 60–74 | 7 |
| High | 75–84 | 0 |
| Severe | 85–94 | 0 |
| Emergency | 95–100 | 0 |
| Total Tickets | — | 662 |

- Text immediately above Figure 3 says each incident requires a "cyber analyst to review" received information, gather more and assign services (p.8). Its Minimal label differs from the Baseline–Minor language in the defining NCISS publication; do not silently merge their labels/editions. Original FY2023 procedural account. ^f2
- CISA explicitly says "It is expected that scores change over time" as incident details emerge (p.10, Incident Response Engagements). NCISS and the Engagement Risk Matrix together prioritize affected entities and services. This is an expectation of revision, not a count of revised first scores. Original 13 July 2023 account. ^f3
- Incident Response service can be used for confirmed/suspected incidents, insufficient victim capabilities, or enduring intelligence value for protecting others (p.10); one criterion is whether CISA can derive "enduring information value". Thus support is not described as a score-only automatic entitlement. Original procedural account. ^f4

## Views

- CISA argues its persistent-visibility model makes simple incident/engagement counts less informative for total response capacity (executive summary). Institutional interpretation; no controlled measure of improved containment or rating accuracy. ^v1

## Summary

This report adds a dated operational view to the generic NCISS methodology. The FY2022 Threat Hunting queue contains 662 scored/tracked tickets; almost all are below Medium, and none occupy High or above. That describes this particular reporting stream and period, not the absence of major cyber incidents elsewhere.

The source is especially useful because it states that scores evolve, shows analyst review and publishes actual numeric bands. It still provides neither initial/final score pairs nor revision timing. CISA also considers the affected entity’s capabilities and what a response can teach defenders when assigning service.

## Key numbers

- FY2022 queue: 662 tickets; 283 Baseline, 312 Minimal, 60 Low, 7 Medium; 0 in each higher band (Figure 3, p.8).
- Score boundaries: 30 / 50 / 60 / 75 / 85 / 95 (same table).
- No first-to-final rating-change numerator or denominator located.

## Methods and limits

Administrative snapshot plus service description. The Figure 3 row/column alignment was checked visually; no inference that its distribution represents national incidence, underlying risk or CISA’s initial assessments.
