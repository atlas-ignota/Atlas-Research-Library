---
type: "source"
kind: "paper"
title: "Finding Crash-Consistency Bugs with Bounded Black-Box Crash Testing"
author: ["Mohan, Jayashree","Martinez, Ashlie","Ponnapalli, Soujanya","Raju, Pandian","Chidambaram, Vijay"]
issued: "2018"
publisher: "USENIX OSDI 2018, pp. 33–50"
link: "https://www.usenix.org/conference/osdi18/presentation/mohan"
accessed: "2026-10-16"
tier: 3
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://www.cs.utexas.edu/~vijay/papers/osdi18-crashmonkey.pdf"
---

# Finding Crash-Consistency Bugs with Bounded Black-Box Crash Testing

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://www.cs.utexas.edu/~vijay/papers/osdi18-crashmonkey.pdf). Scope: Byline, abstract, §§3,5.1 and 6.2.

## Who is behind it

UT Austin and VMware Research authors evaluate their own tools (byline).

## Facts

- CrashMonkey builds reference images by "safely unmounting" the filesystem and compares persisted files/directories after recovery (§5.1). The oracle uses the same filesystem. Original method, 2018. ^f1
- The tools reproduce "24 out of 26" historical crash-consistency bugs (§§3,6.2). Two require excluded special setup; the workload bound counts core operations without dependencies. Original evaluation, 2018. ^f2

## Views

- The authors favor bounded crash exploration for practical coverage (abstract, §3); its oracle is not an independently verified filesystem specification. ^v1

## Reading limits

Selected passages; no independent replication.
