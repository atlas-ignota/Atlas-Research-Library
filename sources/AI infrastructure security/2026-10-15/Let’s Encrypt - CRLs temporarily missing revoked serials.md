---
type: "source"
kind: "report"
title: "Let's Encrypt: CRLs Temporarily Missing Revoked Serials"
author: ["Porada, Phil","Kiel C"]
publisher: "Mozilla Bugzilla"
link: "https://bugzilla.mozilla.org/show_bug.cgi?id=2044788"
edition: "Public incident thread, including full report and closure summary"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://bugzilla.mozilla.org/show_bug.cgi?id=2044788"
---

# Let's Encrypt: CRLs Temporarily Missing Revoked Serials

## Provenance

Dot Escher draft checked against the full self-reported Bugzilla incident report, Impact and UTC Timeline sections. Attachment CSV and implementation changes were not audited. Posting dates were not established, so issued is omitted.

## Who is behind it

Let’s Encrypt operators report their own compliance incident in a public Mozilla issue. It is a primary operator account subject to public questioning, not an independent forensic reconstruction.

## Facts

- The report counts "2791 revoked certificates" across 6,295 incorrect-removal events, not that many distinct certificates (Impact). Original source; as of 2026-06-03. ^f1

- Its UTC timeline separates deficient publication/detection at 06:30, paging at 06:31, mitigation at 11:04, and restored inclusion of the last affected serials at "11:28" (Timeline). Original source; as of 2026-06-03. ^f2

## Views

- Library assessment: distinguish alert, mitigation, restored publication and receiving-client enforcement. An incident-report closure is not an independent assurance certificate. ^v1

## Summary

The incident report separates the number of distinct certificates from repeated incorrect-removal events. It also records an immediate detection and paging sequence followed by several hours before restoration of the final affected entries. A detector firing quickly therefore does not establish that revocation information remained continuously available. Conversely, temporarily missing status entries are not evidence that the certificates were formally unrevoked. The import preserves the operator’s clocks and counts with their provenance. A downstream claim would require checking whether affected relying parties actually accepted certificates, and a lasting-remediation claim would require validation of the new safeguards. Issue closure alone establishes neither.

## Key numbers

2,791 certificates, 6,295 incorrect-removal events (Impact; f1). June 3, 2026: 06:30 detection, 06:31 paging, 11:04 mitigation and 11:28 final restored inclusion (Timeline; f2).

## Methods and limits

Operator timeline and retrospective impact analysis. This pass checked published statements, not historical CRL archives, affected-client behavior or independent retesting.
