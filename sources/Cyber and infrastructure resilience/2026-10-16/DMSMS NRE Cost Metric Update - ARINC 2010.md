---
type: "source"
kind: "report"
title: "Final Report: Diminishing Manufacturing Sources and Material Shortages (DMSMS) Non-Recurring Engineering (NRE) Cost Metric Update"
author: ["Shaw, William","Speyerer, Fred","Sandborn, Peter"]
issued: "2010"
publisher: "ARINC Engineering Services, LLC, for Defense Microelectronics Activity"
link: "https://www.bis.gov/media/documents/cost-metric-final1.pdf"
report-number: "Contract H94003-10-F-0109"
accessed: "2026-10-16"
license: "Copyright 2010 ARINC Engineering Services, LLC; notice specifies U.S. Government reproduction under DFAR 252.227-7013 (1988)"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Sustaining legacy components and independent replacement supply"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Final Report: Diminishing Manufacturing Sources and Material Shortages (DMSMS) Non-Recurring Engineering (NRE) Cost Metric Update

**Provenance.** Contractor analysis of Commerce’s 2009 survey, found through BIS’s Industrial Base Assessments archive. Read §§1–3.4, the cost-scope and lifecycle discussion in Appendix C, and relevant ontology definitions. Verified Table 1 against the image of printed p.3 (physical p.11), because both extraction modes misaligned its rows. Cover says September 2010.

**Who is behind it.** ARINC engineers Shaw and Speyerer, with University of Maryland consultant Sandborn, working for DMEA. A government-commissioned practitioner metric, not an independent tender or a controlled comparison of competing methods. Individual respondents’ underlying records are not public here.

**Reproduction.** Printed p.ii says the material “may be reproduced by or for the U.S. Government” under the stated DFAR copyright license. A broader library reproduction basis was not established; no full-text companion made.

## Facts

- The estimates are “for NRE only” (§3.1, p.3): procurement, production, administration and DMSMS programme infrastructure are excluded. Data cover FY2007–FY2009, treated as FY2008 and escalated by 1.0354 to FY2011 dollars. Original survey analysis, September 2010. ^f1
- Table 1’s “Weeks to Resolve (Avg)” column accompanies the NRE means below (p.3). These are resolution durations, **not repeat-order manufacturing or shipping lead times**. Original analysis, September 2010; all rows/columns visually checked. ^f2

| Method | Mean NRE per resolution, FY2011 USD | 90% confidence limits for mean | Average weeks to resolve |
| --- | ---: | ---: | ---: |
| Reclamation | $20,000 | $1,000–$39,000 | 12 |
| Alternate source | $41,000 | $0–$92,000 | 11 |
| Administrative substitute | $3,000 | $1,000–$5,000 | 4 |
| Desktop substitute | $5,000 | $0–$10,000 | 8 |
| Normal substitute | $34,000 | $22,000–$46,000 | 25 |
| Complex substitute | $423,000 | $122,000–$724,000 | 40 |
| Emulation | $73,000 | $29,000–$117,000 | 26 |
| Aftermarket manufacture | $33,000 | $0–$58,000 | 21 |
| Redesign using COTS | $1,118,000 | $82,000–$2,154,000 | 42 |
| Redesign of a custom part | $1,094,000 | $542,000–$1,646,000 | 61 |
| Redesign of a peculiar next higher assembly | $1,010,000 | $654,000–$1,366,000 | 64 |

- The emulation cost row comes from DLA’s historical GEM/GEM AME costs, rather than Commerce’s survey, and excludes integration into the receiving assembly/system (Table 1 footnote 2, p.3). Table label: “Emulation”. Original DLA input reported by ARINC, September 2010; no unit prices are provided. ^f3

## Views

- ARINC says older surveys cannot establish a trend because resolution definitions and coverage changed (§3.3, pp.5–7). The wide intervals and reclassification effort reduce precision; the mean is a fallback when programme-specific costs are absent. ^v1
- Sandborn’s Appendix C argues that meaningful lifecycle comparison must add recurring manufacture/procurement, inventory, lifetime/bridge buys, refresh and requalification to the NRE calculation. Its illustrative infrastructure amount is invented for the example, not a measured Aegis programme budget. ^v2

## Summary

The report revises standard obsolescence-resolution estimates using cleaned Commerce responses. Its main contribution is a cost and duration table with an explicit FY2011 basis. Specialist aftermarket manufacture averages $33,000 in NRE; DLA emulation averages $73,000 before integration; redesign categories average roughly $1.01–$1.12 million. These are different populations with different qualification and design work, not prices for the same component obtained by alternative methods.

The analysis required substantial recategorization and respondent follow-up. It warns against inferring trends from earlier tables and separates NRE from the recurring costs that decide the economics over decades. A lifetime inventory purchase or a production guarantee cannot be costed by multiplying these case-resolution averages by the number of installed assets.

## Key numbers

- Complete checked means, confidence limits and case-resolution durations: Table 1 above; dollars are FY2011.
- Procurement unit price, original-maker annual capacity charge, design-rights price and repeat-order lead time: **not reported as separate observed metrics**.

## Methods and limits

Survey responses were reviewed, clarified with 23 organizations and reclassified into a revised ontology (§§2–3.1). Confidence intervals concern population means, not the range a new case will cost. The supplemental DLA emulation row has a different evidence base. Full PDF is publicly downloadable but bears the contractor reproduction notice quoted above. No claim that these figures price a fixed-function relay production line.
