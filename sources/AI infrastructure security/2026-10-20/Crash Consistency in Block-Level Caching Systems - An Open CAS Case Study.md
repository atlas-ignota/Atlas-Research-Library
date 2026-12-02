---
type: "source"
kind: "paper"
title: "Crash Consistency in Block-Level Caching Systems: An Open CAS Case Study"
author: ["Duan, Shaohua","Chen, Youmin"]
issued: "2025-07"
publisher: "USENIX Association, 2025 USENIX Annual Technical Conference"
link: "https://www.usenix.org/conference/atc25/presentation/duan-shaohua"
original: "https://www.usenix.org/system/files/atc25-duan-shaohua.pdf"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Crash Consistency in Block-Level Caching Systems: An Open CAS Case Study

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Crash Consistency in Block-Level Caching Systems - An Open CAS Case Study.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://www.usenix.org/system/files/atc25-duan-shaohua.pdf); this is a source reading, without experimental replication.

## Who is behind it

Publisher original. WSU/SJTU authors evaluate their WLOT framework; Chinese government grants support the work (acknowledgments, p.761). No independent replication checked.

## Facts

- The original experiment pins Open CAS 22.03.2, Linux 5.4.0-144-generic and Red Hat enterprise server 7.9. Exact excerpt: "Open CAS (version 22.03.2)" (section 5.1.1, printed p.755). As of 2025. Original experiment. ^f1
- Except for write-around mode, authors observe bad data after synthetic crashes interrupt write cache hits. Exact excerpt: "returns bad data to users if a crash happens during a write cache hit" (section 5.3, Observation 3, printed p.757). As of 2025. Original experiment. ^f2

## Views

- The authors recommend coordinated reliability design between persistent caching layers and filesystems, and tests of implicit cache operations. ^v1

## Summary

The authors study Open CAS with workload-oriented crash tests that target cache operations, including implicit cleaning and eviction. Their pinned configuration uses persistent cache storage, but test crashes are synthetic unmount and stop operations. Cache-only experiments leave the backend filesystem alive. Within that scope, acknowledged operations recover correctly in their tests, while crashes during certain write-cache-hit updates can lead to bad data. The distinction matters because post-acknowledgment durability and interrupted-operation consistency are different guarantees. The paper also examines compatibility with filesystem recovery, but extracted table alignment was not independently checked here. These results should not be treated as physical power-cut measurements or current-version fleet reliability.

## Methods and limits

Publisher cover/byline, introduction, sections 5.1-5.3 and selected compatibility passages.

No physical power-cut equivalence or modern-version guarantee; tables 2 and 3 not visually verified; no replication.

## Import checks and corrections

- Do not assert Btrfs/XFS table rows as visually verified. Source's unusual RHEL/kernel combination is recorded as stated.

**Full-text handling.** Tier 2; publisher cover states open access and extracted PDF shows no restrictive notice.

## Source and versions

- https://www.usenix.org/system/files/atc25-duan-shaohua.pdf
