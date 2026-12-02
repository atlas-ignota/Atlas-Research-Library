---
type: "source"
kind: "report"
title: "Caliptra Security Assessment"
author: ["Kisliakov, Andrew","Puncer Kugler, Domen","Boone, Jeremy","Bury, Chris"]
issued: "2023-10-13"
publisher: "NCC Group Security Services, Inc."
link: "https://www.fox-it.com/media/hibegm2e/_ncc_group_microsoft_msft283_report_2023-10-13_v12.pdf"
report-number: "MSFT283; version 1.2"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Caliptra Security Assessment

## Provenance

Imported from `dot escher 2026-10-15/Caliptra - Firmware Integrity and Fault-Injection Assurance.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Microsoft-commissioned NCC specialists; commercial, client-scoped security assessment.

## Facts

- Of 26 issues, 13 informational, tables mark 25 Fixed and DBR "Risk Accepted" (pp.11,13–14). DBR’s retest says "Fixed": intended behavior was documented, not code-corrected (pp.36–38). As of 2023-10-13; original source statement. ^c2imp20261015-12-f1

- YMG allowed verified-image/executed-image divergence. October 9 retesting confirmed image verification moved to an "internal-only SHA-512 peripheral" (pp.52,55). As of 2023-10-13; original source statement. ^c2imp20261015-12-f2

## Views

NCC argues software fault-injection defenses reduce success rates without eliminating attacks; recommends hardware countermeasures (pp.7–9). NCC identifies an unmeasured SoC loader under BMD (p.7). Weight as scoped expert analysis, not measured physical-attack resistance or whole-chip certification. ^c2imp20261015-12-v1

## Summary

The Caliptra assessment contains both technical repairs and accepted design behavior. A finding marked fixed in a retest need not mean that code changed: documenting intended behavior can resolve a report while retaining the underlying behavior. In the image-verification case, the report describes an actual move to an internal-only hashing peripheral. These outcomes should remain separate when counting remediation. The assessment covers a historical firmware revision and cannot establish the security of every later product or deployed device.

## Key numbers

- Of 26 issues, 13 informational, tables mark 25 Fixed and DBR "Risk Accepted" (pp.11,13–14). DBR’s retest says "Fixed": intended behavior was documented, not code-corrected (pp.36–38). As of 2023-10-13; original source statement.

- YMG allowed verified-image/executed-image divergence. October 9 retesting confirmed image verification moved to an "internal-only SHA-512 peripheral" (pp.52,55). As of 2023-10-13; original source statement.

## Methods and limits

Whitebox, code-assisted ROM/FMC/runtime review: 30 person-days, Caliptra v0.9 (pp.3,11; release page). Not all unsafe blocks reviewed; latest DPE specification unavailable (pp.4–5). Findings and retests are dated, not current-2026 vulnerability claims or deployed-fleet assurance.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

Edition notice prohibits copying without NCC Group permission; full text is unavailable for reproduction. The report says "cannot be used or copied (in full or in part)" (copyright notice).

## Versions and access

- https://www.fox-it.com/media/hibegm2e/_ncc_group_microsoft_msft283_report_2023-10-13_v12.pdf
