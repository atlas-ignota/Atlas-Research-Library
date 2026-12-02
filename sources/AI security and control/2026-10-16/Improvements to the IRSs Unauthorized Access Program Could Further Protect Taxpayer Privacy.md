---
type: "source"
kind: "report"
title: "Improvements to the IRS’s Unauthorized Access Program Could Further Protect Taxpayer Privacy"
author: ["Treasury Inspector General for Tax Administration"]
publisher: "Treasury Inspector General for Tax Administration"
issued: "2026-09-29"
link: "https://www.oversight.gov/sites/default/files/documents/reports/2026-10/2026300058fr.pdf"
related-link: "https://www.oversight.gov/reports/audit/improvements-irss-unauthorized-access-program-could-further-protect-taxpayer-privacy"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Human insider detection and timely containment"]
found-by: "codex-2 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
report-number: "2026-300-058"
imported-from: "dot escher 2026-10-16/Improvements to the IRSs Unauthorized Access Program Could Further Protect Taxpayer Privacy.md"
---

# Improvements to the IRS’s Unauthorized Access Program Could Further Protect Taxpayer Privacy

## Provenance

Escher draft checked against original audit pp. 5–6 and methodology. Cover clears the released, redacted report for disclosure; image-only Appendix III management response was not needed for the sampled checks.

## Who is behind it

The Treasury Inspector General for Tax Administration conducted a performance audit using IRS records and interviews. This is an original audit, not a controlled detector benchmark.

## Facts

- Auditors reviewed "almost 6 million IDRS searches using the NAMES command code" (p. 5), covering 2022–November 2025. Original audit published 2026-09-29: selected high-profile names identified 86 suspicious accesses, 30 taxpayers and 52 employees, previously unidentified by IRS; referred, not adjudicated. ^f1

- The report finds "no systemic preventative or monitoring controls for the use of the NAMES command codes" (p. 6). Original audit finding as of 2026-09-29; it concerns this specific query route, not every IRS access control. ^f2

## Views

- TIGTA recommends addressing the monitoring gap. IRS agreed to develop requirements and seek implementation decisions; agreement is not verified control deployment. ^v1

## Summary

The audit examines unauthorized-access prevention, discipline and notification. Retrospective log review uncovered a name-search pathway that bypassed existing monitoring. Suspicious queries were referred for further action, while the IRS response described future governance and implementation steps. The selected-name method supports a concrete control-gap finding but cannot estimate general detector recall, false positives or a representative missed-violation rate. Dividing 86 by all searches would conflate a targeted audit sample with population ascertainment.

## Key numbers

- Almost six million searches; 86 suspicious accesses involving 30 taxpayers/52 employees (p. 5).

## Methods and limits

Selected high-profile names; sufficiently reliable audit data are not ground truth for every violation. Referral, adjudication and effective corrective controls differ.
