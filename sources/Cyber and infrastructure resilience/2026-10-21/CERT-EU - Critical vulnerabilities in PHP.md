---
type: source
kind: report
title: "Critical Vulnerabilities in PHP"
author: ["CERT-EU"]
issued: 2026-10-21
publisher: "CERT-EU"
link: "https://cert.europa.eu/publications/security-advisories/2026-018/"
report-number: "2026-018"
accessed: 2026-10-21
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Defensive preparation during coordinated disclosure and restricted AI access"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Critical Vulnerabilities in PHP

## Provenance
Official Security Advisory 2026-018, reached through EPO's Further information link while checking its draft. Read the original Summary, Recommendations and publication/history fields in the browser and helper text. The page records v1.0 and v1.1 on October 21; the inspected updated page is the edition used here. No DOI or arXiv identifier is stated.

## Who is behind it
CERT-EU, the cybersecurity service for Union institutions, bodies, offices and agencies. This is institutional operational advice, not independent evaluation of remediation outcomes.

## Facts
- CERT-EU reports PHP fixes released on "21 October 2026 at 13:30 UTC" (Summary). As of October 21, 2026; repeats the PHP release announcement. The [PHP archive entry](https://www.php.net/archive/2026.php#2026-10-21-5) was read and corroborates date and versions, but not that precise time in the inspected text. ^f1
- CERT-EU advises isolation where immediate patching is infeasible "until a fix is applied and verified" (Summary). As of October 21, 2026; original evidence of its stated verification condition, not proof that operators met it. ^f2

## Views
- CERT-EU recommends prompt updating and checking vendor packages for embedded or unsupported installations (Recommendations). It does not report uptake or a successful remediation test. ^v1

## Cross-check and limits
[[Joint statement on critical PHP vulnerabilities]] gives 13:40 UTC, ten minutes later than this advisory's reported release. [[PHP security release - Maintainer bottlenecks and disclosure]] instead states a planned 14:00 UTC release. The actual release minute remains unresolved. No underlying release log, operator verification record, live exploitation or fix efficacy was independently established.
