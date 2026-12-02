---
type: "source"
kind: "report"
title: "Confidential Space Security Assessment"
author: ["Pey, Carles","Gazdag, Viktor","Costa, Daniele"]
issued: "2025-07-14"
publisher: "NCC Group Security Services, Inc."
link: "https://www.fox-it.com/media/aurjc5bs/ncc_group_google_e017098_report_2025-07-14_v13.pdf"
accessed: "2026-10-15"
license: "Copyright NCC Group; no reuse license stated"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
commissioned-by: "Google LLC"
edition: "Version 1.3"
reviewed-url: "https://www.fox-it.com/media/aurjc5bs/ncc_group_google_e017098_report_2025-07-14_v13.pdf"
---

# Confidential Space Security Assessment

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Full 45-page v1.3 report read from Fox-IT's public NCC copy.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://www.fox-it.com/media/aurjc5bs/ncc_group_google_e017098_report_2025-07-14_v13.pdf>).

Full-text restriction: The public Fox-IT copy nevertheless says "cannot be copied" (cover) and is marked "Client Confidential" (page footers). No full text made.

## Who is behind it
Google-commissioned NCC assessment; an external commercial review, not independent sponsorship.

## Facts
- Three assessors used "34 person-days"; seven low and five informational issues exclude two false-positive entries (pp.12–13). As of 2026-10-15 reading; original source account. ^c2i1209-18-f1
- A deliberately exporting workload enabled external token reuse and decrypt-capable service-account impersonation: "This was confirmed" (E94, pp.40–41). This was not an enclave escape. As of 2026-10-15 reading; original source account. ^c2i1209-18-f2
- Debug-image exclusion depends on AWS IAM claim checks; misconfiguration has "No existing control" (pp.4,11). As of 2026-10-15 reading; original source account. ^c2i1209-18-f3
- Twelve findings remain "Reported"; no remediation retest is documented (p.13). As of 2026-10-15 reading; original source account. ^c2i1209-18-f4

## Methods and limits
Source-assisted dynamic testing of Launcher v0.3.2. Summary says "production" with pre-production features; dashboard says "Pre-production" (pp.3,12). TDX itself was excluded (p.11).

## Views
NCC "did not identify any major vulnerabilities"; this does not establish downstream token confinement (p.3; E94). ^c2i1209-18-v1

## Summary

NCC evaluated Confidential Space’s Intel TDX, attestation and AWS integration through source-assisted dynamic testing. It reported no major design vulnerabilities, but identified twelve low or informational issues. A deliberate token-export test shows that valid attestation credentials can be exchanged outside the protected environment; their confinement depends on workload behavior and downstream policy. Debug-image exclusion also depends on correct IAM claims. Assessment success therefore does not prove token custody or deployed remediation.

## Key numbers

- 3 consultants, 34 person-days, May 5–June 2 2025 (p 12).
- 7 low + 5 informational =12 substantive findings; 2 false positives excluded (pp 12–13).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at p. 12 Dashboard and E94 pp40–41. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

