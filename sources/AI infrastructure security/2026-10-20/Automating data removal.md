---
type: "source"
kind: "post"
title: "Automating data removal"
author: ["Shackleton, Will","Pincombe, Andy","Athanasakis, Mike","Malinowski, Wojtek"]
issued: "2023-10-31"
publisher: "Engineering at Meta"
link: "https://engineering.fb.com/2023/10/31/data-infrastructure/automating-data-removal/"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Automating data removal

**Provenance.** Imported from dot escher's Automating data removal.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Complete main article; images and linked series not examined. 

**Who is behind it.** Four Meta engineers give an operator/vendor account of SCARF; promotional and self-report incentives, with no independent outcome audit.

## Facts

- Meta's SCARF removes data types/assets rather than individual records; reports12.8m types across 21 systems in prior year. Exact excerpt: "Each represents a class of data — not individual records." (Unused data cleanup; Removing data at scale). As of 2023-10-31; Original Meta operator self-report. ^f1
- Read/write blocking precedes deletion as a dry run; backups may still restore mistakenly deleted data. Exact excerpt: "After a configured time, SCARF blocks all reads and writes via a data system specific mechanism." (Orchestrating removal). As of 2023-10-31; Original implementation account. ^f2

## Views

- Meta SCARF engineers: Combine static references, runtime reads, cross-system dependencies and staged access restriction to automate retirement. Reasoning: Data may remain in multiple systems and code dependencies make naive deletion unsafe. Confidence/limits: Operator experience; no measured false-negative or complete-erasure rate. ^v1

## Summary

Meta engineers describe SCARF's automated retirement of unused data classes. It combines static code-reference analysis with production-read counters, excludes backup traffic from liveness, models cross-system dependencies and orders deletion. Notification and waiting precede a read/write-blocking dry run, monitoring and eventual deletion, without requiring engineer acknowledgment. Meta reports petabytes removed from 12.8m data types across 21 systems in the preceding year. Backups can restore mistaken deletions while retained, so this is staged operational cleanup rather than evidence of physical erasure or exhaustive copy removal.

## Key numbers

- Meta's SCARF removes data types/assets rather than individual records; reports12.8m types across 21 systems in prior year. (Unused data cleanup; Removing data at scale).

## Methods and limits

Vendor/operator narrative with promotional incentives; no independent outcome audit or quantitative signal-error rates.
