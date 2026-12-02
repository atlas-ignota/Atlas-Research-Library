---
type: "source"
accessed: "2026-10-16"
areas: ["AI security and control"]
topics: ["AI auditor incentives and market levers"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "dataset"
title: "Inspection Data for U.S. Global Network Firms"
author: ["Public Company Accounting Oversight Board"]
publisher: "PCAOB"
link: "https://pcaobus.org/oversight/inspections/inspection-data-us-global-network-firms"
tier: 2
---
# Inspection Data for U.S. Global Network Firms

**Provenance.** Official rolling dashboard, checked 2026-10-16. Read its definitions and 2025 infographic, then the executive summaries, scope and historical-data sections of all six underlying 2025 inspection reports. Rendered each report's printed pp.6–7 locally and visually checked all counts below. This note treats the dashboard as one dataset and links its original inputs rather than creating six repetitive report notes. Bulk JSON/CSV downloads failed or returned a bot challenge; no bulk historical panel was recovered.

**Who is behind it.** The statutory overseer reports its own inspection findings. This is primary regulatory evidence of selected audit-work deficiencies. Its claims about what inspection achieves are institutionally interested; the counts themselves do not identify the counterfactual effect of inspections.

## Facts

- Part I.A means the firm "had not obtained sufficient appropriate audit evidence" (dashboard, Part I.A Deficiencies; original regulator definition, accessed 2026-10-16). This concerns support for a financial-statement and/or internal-control opinion. It is not automatically a demonstrated material misstatement, fraud or subsequent loss. ^f1
- Selection is expressly not a "representative sample" (dashboard contextualization; original description, accessed 2026-10-16). Inspections review portions of selected engagements; both selection and focus change across years and firms. In the 2025 reports, the audited fiscal years generally end in 2024 (each report p.4). ^f2
- The table records audits with at least one Part I.A deficiency / audits reviewed, followed by the regulator's rounded percentage. The charts' legend reads "Audits with Part I.A deficiencies" (each underlying report pp.6–7; original counts for inspection years 2023–2025). Numerators, denominators, column years and chart colors were visually checked. ^f3

| U.S. firm | 2023 inspection | 2024 inspection | 2025 inspection |
|---|---:|---:|---:|
| Deloitte & Touche | 12/56 (21%) | 9/63 (14%) | 3/64 (5%) |
| Ernst & Young | 22/59 (37%) | 18/64 (28%) | 3/64 (5%) |
| KPMG | 15/58 (26%) | 13/64 (20%) | 8/64 (13%) |
| PricewaterhouseCoopers | 10/57 (18%) | 10/64 (16%) | 6/64 (9%) |
| BDO USA | 25/29 (86%) | 18/30 (60%) | 10/29 (34%) |
| Grant Thornton | 15/28 (54%) | 13/27 (48%) | 9/27 (33%) |

- For 2025 Deloitte, all three deficient engagements came from risk-based selections; its selection table gives 48 risk-based, 12 random and four target-team reviews out of 64 (pp.6–7, quote "all of the audits", original 2025 inspection). Selection-specific denominators matter: the overall deficiency percentage is not the random-sample percentage. ^f4
- Remediation can follow discovery: the reports say review may examine remedies "on a sample basis" (Deloitte p.7; original process description, May 2026). Listing a finding does not show that it remains unfixed, and this public series does not establish verified closure of every item. ^f5

## Views

- PCAOB cautions that changing selection makes results unsuitable as simple overall ratings or clean comparisons over time. This warning qualifies apparent improvement; it does not erase the documented counts. ^v1

## Summary

The dashboard supplies a compact regulator-produced record of insufficiently supported audit opinions at the six large U.S. firms. The accompanying report tables allow the denominator to remain attached to each percentage. All six firms' published deficiency percentages decline between 2023 and 2025, but the records do not identify how much comes from better work, changed selection, different focus areas or other factors. Missing evidence in audit work, an incorrect opinion, a subsequently discovered accounting error and harm are separate outcomes. The dashboard also distinguishes other standards failures and apparent independence violations from Part I.A.

## Key numbers

The complete six-firm panel above covers inspection years 2023–2025, not report-publication years. For example, Deloitte's 2025 inspection report is dated May 21, 2026; EY's is July 22, 2026. These are public-company audits, excluding the separate broker-dealer inspection programme.

## Methods and limits

Targeted inspection, partial engagement review and changing audit mix prevent a population audit-miss rate. Zero findings cannot establish absence of missed fraud. The rolling dashboard may change; the retained values were checked against the following dated PDFs. Earlier annual data are a follow-up, not silently inferred from later trends.

## Original inputs read

- [Deloitte, 104-2026-085](https://assets.pcaobus.org/pcaob-dev/docs/default-source/inspections/reports/documents/104-2026-085-deloitte.pdf), May 21, 2026.
- [EY, 104-2026-089](https://assets.pcaobus.org/pcaob-dev/docs/default-source/inspections/reports/documents/104-2026-089-e-y.pdf), July 22, 2026.
- [KPMG, 104-2026-087](https://assets.pcaobus.org/pcaob-dev/docs/default-source/inspections/reports/documents/104-2026-087-kpmg.pdf), May 21, 2026.
- [PwC, 104-2026-088](https://assets.pcaobus.org/pcaob-dev/docs/default-source/inspections/reports/documents/104-2026-088-pwc.pdf), June 12, 2026.
- [BDO, 104-2026-084](https://assets.pcaobus.org/pcaob-dev/docs/default-source/inspections/reports/documents/104-2026-084-bdo.pdf), May 21, 2026.
- [Grant Thornton, 104-2026-086](https://assets.pcaobus.org/pcaob-dev/docs/default-source/inspections/reports/documents/104-2026-086-gt.pdf), May 21, 2026.
