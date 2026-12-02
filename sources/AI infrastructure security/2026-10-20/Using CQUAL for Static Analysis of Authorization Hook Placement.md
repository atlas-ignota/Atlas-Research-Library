---
type: "source"
kind: "paper"
title: "Using CQUAL for Static Analysis of Authorization Hook Placement"
author: ["Zhang, Xiaolan","Edwards, Antony","Jaeger, Trent"]
issued: "2002"
publisher: "USENIX Association, 11th USENIX Security Symposium"
link: "https://www.usenix.org/legacy/event/sec02/full_papers/zhang/zhang_html/"
original: "https://www.cs.ucr.edu/~trentj/papers/usenix_sec2002.pdf"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Linux authorization-hook placement and mediation coverage"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Using CQUAL for Static Analysis of Authorization Hook Placement

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Using CQUAL for Static Analysis of Authorization Hook Placement.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://www.cs.ucr.edu/~trentj/papers/usenix_sec2002.pdf); this is a source reading, without experimental replication.

## Who is behind it

IBM security researchers evaluate their own verification tooling: relevant expertise, not independent certification.

## Facts

- A structure-member assignment case remains an acknowledged false-negative source because the interim fix is unimplemented. Exact excerpt: "this source of false-negatives remains in our results" (section 3.2.5, author manuscript p.7). As of 2002. Original methods limitation. ^f1
- The analysis of four Linux subsystems generates 524 CQUAL type-inference conflicts, not 524 confirmed security vulnerabilities. Exact excerpt: "524 type errors" (section 4 Results, author manuscript p.8). As of 2002. Original experiment. ^f2

## Views

- The authors argue that simple type-based tools plus supplementary analyses can support complex kernel mediation checks. ^v1

## Summary

The approach uses CQUAL type qualifiers and GCC-assisted analysis to check whether selected controlled operations are preceded by Linux Security Module authorization hooks. It evaluates filesystem, virtual-memory, networking and IPC code in Linux 2.4.9 with the September 2001 LSM patch. The reported 524 type errors are candidate inference conflicts requiring categorization and manual handling, rather than a vulnerability count. Global variables are omitted, and a structure-member assignment pattern remains an explicit false-negative case. Checking that an operation is mediated is also narrower than checking that every required permission is correct. The paper supports bounded static-analysis evidence, without establishing complete durable logging or current-kernel protection.

## Methods and limits

USENIX HTML metadata and author PDF front matter, sections 3.2.1, 3.2.5 and 4.

Publisher HTML fetched only abstract/TOC; substantive checks use author PDF dated June 10, 2002. No artifact run, exploit reproduced or figure inspection.

## Import checks and corrections

- Preserve publisher URL as canonical; list author-hosted manuscript as read edition.

**Full-text handling.** Tier 2; no restrictive notice observed in manuscript.

## Source and versions

- https://www.cs.ucr.edu/~trentj/papers/usenix_sec2002.pdf
