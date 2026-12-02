---
type: source
kind: dataset
title: "DOE 2025 AI Use Case Inventory - April 3, 2026 revision"
author: ["Department of Energy"]
issued: 2026-04-03
publisher: "Department of Energy"
link: "https://www.energy.gov/cet/doe-ai-use-case-inventory"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Government AI procurement and audit"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# DOE 2025 AI Use Case Inventory - April 3, 2026 revision

## Provenance
Official individual-use workbook, April 3, 2026 version linked by DOE. Read worksheet headers and selected records; counted all populated records from original XLSX cell coordinates. Current file: https://www.energy.gov/sites/default/files/2026-04/DOE%202025%20AI%20Use%20Case%20Inventory_PublicReportingV2.xlsx . Earlier January version: https://www.energy.gov/sites/default/files/2026-01/DOE%202025%20AI%20Use%20Case%20Inventory_PublicReporting.xlsx . The older file underlies OMB's 29-high-impact compilation; this revision counts differently.

## Who is behind it
DOE compiles programme and national-laboratory self-reports. These are agency classifications and declarations, not independent tests or the underlying CAIO waiver decision.

## Facts
- In the April 3 revision, local counting finds 340 named records and 27 labelled "a) High-impact" (FINAL worksheet, B3:B342 and F3:F342). Among those 27, 21 are pre-deployment and 6 pilot; none is deployed or retired (E/F columns). Original agency data; calculation on 2026-10-19. ^f1
- DOE-434, "NLCOO AI for Lessons Learned tool", is a deployed LANL use producing a "Search list of relevant documents" (FINAL, A44:C44, E44, L44). The classification is "c) Not high-impact" with justification "General purpose business system" (F44:G44). Original April 3, 2026 record, retrieved 2026-10-19. ^f2
- Its independent-review answer says "Agency CAIO has waived this minimum practice and reported such waiver to OMB" (FINAL, AB44; AB2 identifies the independent-review question). Original reported waiver, April revision. Neither this row nor the reviewed landing page supplies the waiver's reason, decision date, duration or actual written determination. G44 explains non-high-impact classification, not the waiver. ^f3
- The same row answers "Yes" for testing and impact assessment (Y44:Z44), while fail-safe and appeal are "Not applicable" (AE44:AF44). Original reported practices, April revision; a filled field does not resolve the classification/waiver inconsistency. ^f4

## Views
- DOE-434's owner claims the application makes enterprise lessons easier to find (AA44). This is a qualitative benefit claim, without a measured effect or explanation for waiving independent review. ^v1

## Summary
DOE's revised 2025 inventory is a concrete primary record of a reported waiver, but not a complete public waiver decision. The deployed Los Alamos lessons-learned search application, DOE-434, marks independent review as waived by the CAIO and reported to OMB. The record also says the use is not high impact because it is a general-purpose business system. Its other practice fields include affirmative testing, assessment, monitoring and training answers and not-applicable fail-safe and appeal answers.

These fields must remain separate. The classification justification is not the system-specific justification for waiving a minimum practice. The workbook supplies no decision date, term, expiry or attached written risk assessment. Nor does it explain why a non-high-impact use received a waiver in a field designed for deployed high-impact applications. The statement is evidence of what DOE publicly reported, with an unresolved inconsistency.

The April revision contains 340 records, including 27 high-impact cases, all in pre-deployment or pilot status. That differs from the 29 high-impact entries in OMB's compilation of the earlier DOE file. The inventory's edition therefore changes the applicable denominator. This note records the April count rather than replacing the earlier compilation's historical count.

The reviewed data does not identify a high-impact use retired for failing safeguards. Absence of a named retirement reason or separate waiver register is a disclosure gap in this reading, not evidence that no private decision exists.

## Key numbers
- April 3, 2026 revision: 340 records; 27 high-impact = 21 pre-deployment + 6 pilots; zero deployed high-impact (FINAL columns B/E/F).
- One row reports an independent-review waiver (AB44), outside those 27 high-impact entries.

## Methods and limits
- Parsed XLSX shared strings and worksheet XML, retaining cell references; no flattened PDF table inference. Working receipt: doe-analysis.json in the run folder named in the lane log.
- The original waiver assessment, reason and term were not found. No causal inference from a changed classification to a noncompliance termination.
