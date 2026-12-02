---
type: "source"
kind: "report"
title: "curl Security Audit"
author: ["Rogers, Joshua","AISLE Vulnerability Research Team"]
issued: "2026-10"
publisher: "AISLE"
link: "https://curl.se/docs/audit/aisle-security-report.pdf"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# curl Security Audit

## Provenance

Imported from `dot escher 2026-10-15/curl Security Audit - AISLE.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Joshua Rogers/AISLE: original research, with commercial self-evaluation incentives.

## Facts

- curl "accepted 35 of them as vulnerabilities": 34 curl/libcurl, one wcurl; four Medium, 31 Low (p.5). As of 2026-10; original source statement. ^c2imp20261015-3-f1

- "An AISLE researcher reproduced each candidate" before maintainer triage (§3.2, p.7). As of 2026-10; original source statement. ^c2imp20261015-3-f2

## Views

AISLE argues mature-codebase findings demonstrate autonomous analysis’s value (p.53). Maintainer acceptance strengthens usefulness, not comparative superiority. ^c2imp20261015-3-v1

## Summary

AI candidates underwent human reproduction and curl acceptance. The ledger links reports, advisories and fixes, but excludes ordinary bugs, hardening and pending assessments (§3.1). No total candidate denominator, human-effort comparison, systematic retest pass rate or deployed-fleet remediation rate is supplied. Added regression tests are narrower evidence.

## Key numbers

- curl "accepted 35 of them as vulnerabilities": 34 curl/libcurl, one wcurl; four Medium, 31 Low (p.5). As of 2026-10; original source statement.

- "An AISLE researcher reproduced each candidate" before maintainer triage (§3.2, p.7). As of 2026-10; original source statement.

## Methods and limits

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://curl.se/docs/audit/aisle-security-report.pdf
