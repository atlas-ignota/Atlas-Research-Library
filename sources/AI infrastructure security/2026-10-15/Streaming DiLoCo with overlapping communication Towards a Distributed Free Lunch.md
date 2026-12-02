---
type: "source"
kind: "paper"
title: "Streaming DiLoCo with overlapping communication: Towards a Distributed Free Lunch"
author: ["Douillard, Arthur","Donchev, Yanislav","Rush, Keith","Kale, Satyen","Charles, Zachary","Garrett, Zachary","Teston, Gabriel","Lacey, Dave","McIlroy, Ross","Shen, Jiajun","Ramé, Alexandre","Szlam, Arthur","Ranzato, Marc'Aurelio","Barham, Paul"]
issued: "2025-01-30"
publisher: "arXiv"
link: "http://arxiv.org/abs/2501.18512"
doi: "10.48550/arXiv.2501.18512"
arxiv: "2501.18512"
accessed: "2026-10-15"
license: "CC BY4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Algorithmic efficiency and compute scale"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Streaming DiLoCo with overlapping communication: Towards a Distributed Free Lunch

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Read complete [v1](https://arxiv.org/html/2501.18512v1), the sole listed edition; codex-1 Lead1120. Distinct from original and Decoupled DiLoCo.

**Who is behind it.** Google DeepMind; Google Research; Google. Google/DeepMind distributed-learning specialists evaluating their own method; strong technical relevance, favorable-method incentives.

## Facts

- Main C4 experiments use two replicas;Table2 includes4B model/83Btokens,and Table5 reports loss2.26 versus data-parallel2.25. Source text: "We use 2 DiLoCo replicas" (§3.2;Tables2/5). source edition 2025-01-30; original documented statement; checked 2026-10-15. ^c2i-20261015-180-f1
- §3.1 utilization simulation omits local inter-device bandwidth and models inter-datacenter links;it is not measured WAN throughput. Source text: "only a simulation" (§3.1,Remark). source edition 2025-01-30; original documented statement; checked 2026-10-15. ^c2i-20261015-180-f2

## Views

Douillard et al. advocate distributed training without quality penalties (§5). Moderate weight for tested learning, low for untested deployment generalization. ^c2i-20261015-180-v1

## Summary

Fragmenting updates reduces peak traffic; overlap hides communication without eliminating bytes; quantization reduces volume. Accelerator inventory/geography is unspecified. Do not treat Table 1 hours as measured deployment timings. Model FLOPs utilization (MFU) assumptions differ: §3.1 says 40%, appendix/Table 4 says 60%; unresolved. No confidence intervals accompany comparison tables.

## Key numbers

- Main C4 experiments use two replicas;Table2 includes4B model/83Btokens,and Table5 reports loss2.26 versus data-parallel2.25. (§3.2;Tables2/5).
- §3.1 utilization simulation omits local inter-device bandwidth and models inter-datacenter links;it is not measured WAN throughput. (§3.1,Remark).

## Methods and limits

Read experiment setup,Tables2/5,simulation disclaimer and byline;no benchmark replication.

Read experiment setup,Tables2/5,simulation disclaimer and byline;no benchmark replication.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Both checked facts and reported comparison values hold;keep measured learning results separate from modeled communication timings.

## Versions and access

- https://arxiv.org/abs/2501.18512
- https://arxiv.org/html/2501.18512

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot escher 2026-10-15/Streaming DiLoCo - Learning Results Versus Simulated Network Utilization.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

### Facts checked in this import

- "We use 2 DiLoCo replicas" (§3.2). C4 training reaches 4B parameters/83B tokens; loss 2.26 versus data-parallel 2.25 (Tables 2/5). As of 2025-01-30; original source statement. ^c2imp20261015-71-f1

- "only a simulation" (§3.1 Remark): 1B/10B/100B utilization estimates omit local-device bandwidth; not measured WAN throughput. As of 2025-01-30; original source statement. ^c2imp20261015-71-f2

### Source check

Primary passage checks completed for the two Facts below.  Bibliography helper failed (HTTP 429 or other recorded retrieval failure); identifier retained with bib: pending.

### Versions and access

- https://arxiv.org/abs/2501.18512
- https://arxiv.org/html/2501.18512
