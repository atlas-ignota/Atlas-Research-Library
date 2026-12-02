---
type: "source"
kind: "paper"
title: "eAudit: A Fast, Scalable and Deployable Audit Data Collection System<sup>*</sup>"
author: ["Sekar, R.","Kimm, Hanke","Aich, Rohit"]
issued: "2024-05-19"
publisher: "2024 IEEE Symposium on Security and Privacy (SP)"
link: "https://doi.org/10.1109/SP54263.2024.00087"
doi: "10.1109/sp54263.2024.00087"
original: "https://www.seclab.cs.sunysb.edu/seclab/pubs/eaudit.pdf"
version: "Read edition shown as 2024; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "https://doi.org/10.15223/policy-009"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# eAudit: A Fast, Scalable and Deployable Audit Data Collection System

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/eAudit - A Fast, Scalable and Deployable Audit Data Collection System.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://www.seclab.cs.sunysb.edu/seclab/pubs/eaudit.pdf); this is a source reading, without experimental replication.

## Who is behind it

Author-hosted conference paper; Stony Brook systems researchers evaluate their own design, with relevant expertise and developer-evaluation incentives.

## Facts

- Across evaluated benchmarks at one to twelve cores, authors report no lost eAudit events; rdwr generated approximately 17 million syscalls per second at twelve cores. Exact excerpt: "None of the benchmarks resulted in any data loss" (section 4.1, PDF p.11). As of 2024. Original benchmark evaluation. ^f1
- The evaluated eLog implementation stores locally, although the design permits a protected remote provenance store. Exact excerpt: "uses a local file" (section 3.3 eLog, PDF p.6). As of 2024. Original implementation description. ^f2

## Views

- The authors argue eBPF, compact records and a tuned two-level buffer substantially improve collection throughput and shorten tampering windows. ^v1

## Summary

eAudit is an eBPF-based system for collecting host audit data without kernel source changes. Its design combines compact records, buffering and a user-space logging component to reduce overhead and data loss. In the authors' evaluated benchmarks, eAudit loses no events across one to twelve cores, including a syscall-intensive workload around seventeen million calls per second. This is a bounded performance result, not a universal guarantee of losslessness. The evaluated implementation writes to a local file; a protected remote store is possible but not the measurement setup. The latency discussion ends at issuing a write call, so durable commit and recovery remain separate assurance questions.

## Methods and limits

Author byline, sections 3.3-3.4, latency model and section 4.1 result prose; relevant surrounding passages.

Author-hosted version; selected methods/results only, no real-attack evaluation or independent replication. A write call does not establish durable storage. No article licence observed.

**Full-text handling.** Tier 2; author manuscript has no restrictive notice observed in extracted text.

## Source and versions

- https://www.seclab.cs.sunysb.edu/seclab/pubs/eaudit.pdf
