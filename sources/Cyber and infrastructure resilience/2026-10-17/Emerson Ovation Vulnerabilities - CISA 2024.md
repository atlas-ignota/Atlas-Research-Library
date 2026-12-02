---
type: "source"
kind: "report"
title: "Emerson Ovation"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: "2024-06-06"
publisher: "CISA"
link: "https://www.cisa.gov/news-events/ics-advisories/icsa-24-158-02"
report-number: "ICSA-24-158-02"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Emerson Ovation

**Provenance.** Original CISA advisory, discovered and read by the parallel platform reader; parent checked the fetched agency text. Emerson Ovation Vulnerabilities - CISA 2024 - Full text preserves its substantive sections.

**Who is behind it.** CISA reports Forescout researchers Daniel dos Santos and Jos Wetzels and Emerson's mitigations. Government dissemination of the same OT:ICEFALL discoveries, not separate physical-safety testing.

## Facts

- Version 3.8.0 Feature Pack 1 and earlier is affected (§3.1). Protocols have “no authentication” (§3.2.1), allowing configuration changes or denial of service. As of June 6, 2024; CISA repeats original Forescout research, CVE-2022-29966. ^f1
- Firmware has “no authentication of firmware signing” (§3.2.2); the advisory describes malicious-image loading, denial of service or code execution, CVE-2022-30267. Same date and origin. ^f2

## Views

- Emerson recommends 3.8.0 Feature Pack 3 for “many of the identified vulnerabilities” (§4), plus considering OCR3000 controllers. This does not promise complete remediation. ^v1

## Summary

The vulnerabilities concern controller authority and firmware trust. The advisory supplies no demonstration that an independent overspeed module, safety controller or final hydraulic trip is defeated. Its HTML's CVE-2022-30267 score conflicts with its own vector and the agency CSAF record; this note does not rely on that score.

## Key numbers

- Affected through 3.8.0 FP1; FP3 recommended (§§3.1,4).

## Methods and limits

Notice, not a fleet survey or physical damage experiment.
