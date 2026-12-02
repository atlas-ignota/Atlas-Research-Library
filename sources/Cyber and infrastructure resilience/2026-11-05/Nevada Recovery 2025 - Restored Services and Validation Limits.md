---
type: "source"
kind: "report"
title: "After Action Report – 2025 Statewide Cyber Incident"
author:
  - "Mark A. Hellbusch"
  - "Info-Tech Research Group"
issued: "2025-10-28"
publisher: "State of Nevada Governor's Technology Office"
link: "https://www.oem.nv.gov/siteassets/oem.nv.gov/public-meetings/public-meetings-2026/homeland-security-2026/5.1_gto-statewide-cyber-event-aar-final.pdf"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas:
  - "Cyber and infrastructure resilience"
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# After Action Report – 2025 Statewide Cyber Incident

## Provenance
Imported from dot escher 2026-11-05\Nevada Recovery 2025 - Restored Services and Validation Limits.md; original document fetched and relevant quoted facts checked on 2026-11-05. State of Nevada Governor's Technology Office after action report, October 28th, 2025; footer names Info-Tech Research Group. Consultant/state self-report, favorable framing.

## Who is behind it
Nevada Governor's Technology Office account with Info-Tech Research Group; favorable self-review framing. Underlying confidential Mandiant deliverable not read.

## Facts
- CIO reports recovery of "approximately 90% of the impacted data"; the remaining 10% was unnecessary for essential services and still under risk review (p.4). Exact excerpt: "recovered approximately 90% of the impacted data" (p. 4, Statement From the CIO). Other endpoint excerpts: "was not required to restore essential services and is being reviewed on a risk-basis" (p. 4, remaining 10% sentence). As of 2025-10-28 report. Original source findings/account. ^f1
- Day 28 milestone states "data integrity checks were completed and issues addressed"; staged restoration announcements followed validation and rollback preparation (pp.18–19). Exact excerpt: "data integrity checks were completed and issues addressed" (p. 19, Day 28 milestone). As of 2025-10-28 report. Original source findings/account. ^f2
- Mandiant analysis concluded September 9; its confidential report arrived October 10. The account says "no persistence was observed post-remediation" (pp.7–8). Exact excerpt: "no persistence was observed post-remediation, and enhanced monitoring continues" (p. 8, Investigation). As of 2025-10-28 report. Original source findings/account. ^f3

## Views
No additional source recommendation was independently checked in this import.

## Summary
Nevada's public after-action report describes a statewide ransomware response and reports restored services after approximately 28 days. The CIO states that about 90% of impacted data was recovered; the remaining 10%, still under state control, was unnecessary to restore essential services and remained under risk review. Recovery milestones describe completed integrity checks, addressed issues and staged validation, while the investigation account says no persistence was observed after remediation and enhanced monitoring continued. These are state and consultant assertions, supported in the report by an investigation whose detailed Mandiant deliverable was confidential and unavailable for this review. The report supplies neither a clear data-volume denominator nor exposed acceptance-test results. It should therefore distinguish service restoration, data recovery and eradication confidence. Favorable framing and the absence of observed persistence do not establish permanent eradication or current conditions.

## Key numbers
- CIO reports recovery of "approximately 90% of the impacted data"; the remaining 10% was unnecessary for essential services and still under risk review (p.4). (p. 4, Statement From the CIO)
- Day 28 milestone states "data integrity checks were completed and issues addressed"; staged restoration announcements followed validation and rollback preparation (pp.18–19). (p. 19, Day 28 milestone)
- Mandiant analysis concluded September 9; its confidential report arrived October 10. The account says "no persistence was observed post-remediation" (pp.7–8). (p. 8, Investigation)

## Methods and limits
- It should therefore distinguish service restoration, data recovery and eradication confidence. Favorable framing and the absence of observed persistence do not establish permanent eradication or current conditions.
- Selective source verification, not replication or a present-day follow-up audit.
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Reproduction status
No document-specific redistribution prohibition found in public 30-page AAR. Reference to confidential Mandiant report describes another document and does not mark this public AAR confidential. No licence established.
