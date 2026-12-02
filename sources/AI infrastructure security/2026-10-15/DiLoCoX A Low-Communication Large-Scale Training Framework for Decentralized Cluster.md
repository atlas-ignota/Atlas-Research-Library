---
type: "source"
kind: "paper"
title: "DiLoCoX: A Low-Communication Large-Scale Training Framework for Decentralized Cluster"
author: ["Qi, Ji","Zhu, WenPeng","Li, Li","Wu, Ming","Wu, YingJun","He, Wu","Gao, Xun","Zeng, Jason","Heinrich, Michael"]
issued: "2025-06-26"
publisher: "arXiv"
link: "http://arxiv.org/abs/2506.21263"
doi: "10.48550/arXiv.2506.21263"
arxiv: "2506.21263"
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

# DiLoCoX: A Low-Communication Large-Scale Training Framework for Decentralized Cluster

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** China Mobile(Suzhou) Software Technology; Zero Gravity Labs

## Facts

- Inter-worker bandwidth is capped at1Gbps; modified78-layer Qwen1.5-107B uses160 A800-40G GPUs and WikiText-103. Source text: "To emulate decentralized slow-network environments" (§§4.1.1–4.1.2). source edition 2025-06-26; original documented statement; checked 2026-10-15. ^c2i-20261015-172-f1
- Experiments train4000steps; Qwen AllReduce/DiLoCoX losses3.90/4.20 and throughputs10.4/3728tokens/s are reported. Source text: "a fixed 4,000 steps" (§4.1.3;§§4.2.1–4.2.2). source edition 2025-06-26; original documented statement; checked 2026-10-15. ^c2i-20261015-172-f2

## Views

Qi and colleagues call convergence degradation "negligible" (§5). Treat cautiously: measured training loss worsens; no downstream-quality equivalence established. ^c2i-20261015-172-v1

## Summary

Pipeline parallelism, delayed synchronization and adaptive compression trade loss for throughput. Headline 357× compares bandwidth-constrained AllReduce, not a fast centralized cluster. Token budget and elapsed completion duration are unspecified. OpenDiLoCo runs out of memory at the larger scale. Reported 1.35× over CocktailSGD conflicts with 3,728/2,427≈1.54 (§4.2.2; reviewer calculation).

## Key numbers

- Inter-worker bandwidth is capped at1Gbps; modified78-layer Qwen1.5-107B uses160 A800-40G GPUs and WikiText-103. (§§4.1.1–4.1.2).
- Experiments train4000steps; Qwen AllReduce/DiLoCoX losses3.90/4.20 and throughputs10.4/3728tokens/s are reported. (§4.1.3;§§4.2.1–4.2.2).

## Methods and limits

Read primary experimental setup,convergence/throughput passages and byline. Emulated network results do not establish real-WAN training outcomes.

Read primary experimental setup,convergence/throughput passages and byline. Emulated network results do not establish real-WAN training outcomes.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Checked numerical values hold. Source itself reports1.35× over CocktailSGD, although3728/2427 is about1.54; retain this as a source inconsistency,not corrected experimental data.

## Versions and access

- https://arxiv.org/html/2506.21263v1

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot escher 2026-10-15/DiLoCoX - Emulated Network Throughput and Training Scope.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

### Facts checked in this import

- Original, June 2025: "To emulate decentralized slow-network environments" (§4.1.2), authors traffic-limit links to 1Gbps using 160 A800-40G GPUs. Modified Qwen1.5-107B has 78 layers and uses WikiText-103 (§4.1.1). As of 2025-06-26; original source statement. ^c2imp20261015-41-f1

- Original: "a fixed 4,000 steps" (§4.1.3); Qwen losses 3.90/4.20 for AllReduce/DiLoCoX (§4.2.1), throughput 10.4/3,728 tokens/s (§4.2.2). As of 2025-06-26; original source statement. ^c2imp20261015-41-f2

### Source check

Primary passage checks completed for the two Facts below. 

### Versions and access

- https://arxiv.org/html/2506.21263v1
