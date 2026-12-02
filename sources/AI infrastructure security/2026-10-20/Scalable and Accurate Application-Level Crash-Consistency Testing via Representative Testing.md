---
type: "source"
kind: "paper"
title: "Scalable and Accurate Application-Level Crash-Consistency Testing via Representative Testing"
author: ["Gu, Yile","Neal, Ian","Xu, Jiexiao","Lee, Shaun Christopher","Said, Ayman","Haydar, Musa","Van Geffen, Jacob","Kadekodi, Rohan","Quinn, Andrew","Kasikci, Baris"]
issued: "2025-03-03"
publisher: "arXiv"
link: "https://arxiv.org/abs/2503.01390"
doi: "10.1145/3720431"
arxiv: "2503.01390"
original: "https://arxiv.org/html/2503.01390v1"
version: "Read v1 dated 2025-03-03; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Scalable and Accurate Application-Level Crash-Consistency Testing via Representative Testing

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Scalable and Accurate Application-Level Crash-Consistency Testing via Representative Testing.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://arxiv.org/html/2503.01390v1); this is a source reading, without experimental replication.

## Who is behind it

Pinned arXiv v1. University/Veridise authors self-evaluate Pathfinder; support includes NSF, Intel and SRC/DARPA (front matter; Acknowledgments). Independent application testing is not independent tool replication.

## Facts

- Pathfinder finds eighteen bugs across eight production systems, of which seven are new. Exact excerpt: "18 bugs across the 8 production-ready systems" (section 6.1, prose after Table 1). As of 2025-03-03. Original tool evaluation. ^f1
- Only two of the seven newly reported production-system bugs were maintainer-confirmed at v1 publication. Exact excerpt: "2 have been confirmed at the time of this writing" (section 6.1). As of 2025-03-03. Original authors' report of maintainer responses. ^f2

## Views

- The authors argue representative crash-state heuristics can improve testing scalability while retaining useful bug-finding accuracy. ^v1

## Summary

Pathfinder reduces the crash-state search space using representative update behaviors and tests application recovery with application-defined oracles. The authors report eighteen bugs in eight production-ready systems, seven new. At the pinned first version, two of those seven new bugs had maintainer confirmation. This denominator differs from a separate set of research-prototype bugs discussed elsewhere. Examples show that detecting corruption is insufficient if recovery itself mishandles state. Coverage depends on heuristic pruning and oracle quality. Concurrency support is limited: reorderings effectively assume a mutex at context switches, excluding some possible concurrent crash states. These are findings from author-run tests, not an exhaustive guarantee of application recovery correctness.

## Methods and limits

arXiv licence/front matter, section 6.1 result prose, HSE example and section 7 concurrency limitations.

Pinned arXiv v1; selected results/oracle/concurrency sections checked. No artifact execution, release-pin audit or independent replication.

## Import checks and corrections

- Keep production-system and research-prototype bug denominators separate.
- Journal DOI and arXiv are editions of one work.

**Full-text handling.** Tier 2. arXiv HTML explicitly states CC BY 4.0.

## Source and versions

- Published journal edition (same work), bibliography verified with bib: https://doi.org/10.1145/3720431

- https://arxiv.org/html/2503.01390v1
