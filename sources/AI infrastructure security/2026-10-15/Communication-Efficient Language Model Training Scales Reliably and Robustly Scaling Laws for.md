---
type: "source"
kind: "paper"
title: "Communication-Efficient Language Model Training Scales Reliably and Robustly: Scaling Laws for DiLoCo"
author: ["Charles, Zachary","Teston, Gabriel","Dery, Lucio","Rush, Keith","Fallen, Nova","Garrett, Zachary","Szlam, Arthur","Douillard, Arthur"]
issued: 2025
publisher: "Advances in Neural Information Processing Systems 38"
link: "http://dx.doi.org/10.52202/085713-3559"
doi: "10.52202/085713-3559"
arxiv: "2503.09799"
accessed: "2026-10-15"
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

# Communication-Efficient Language Model Training Scales Reliably and Robustly: Scaling Laws for DiLoCo

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Google Research,Google Search and Google DeepMind

## Facts

- Final Table6:10B data-parallel loss2.090;two-replica2.083/2.086;four-replica2.098/2.096. Four-replica values are worse than data-parallel. Source text: "hyperparameters predicted by individual and joint scaling laws" (Printed p.9,Table6). source edition 2025; original documented statement; checked 2026-10-15. ^c2i-20261015-179-f1
- 10/100/400Gbps network archetypes are instructive modeling assumptions,not observed system timings. Source text: "not based on any actual systems" (Printed p.17,AppendixB.3). source edition 2025; original documented statement; checked 2026-10-15. ^c2i-20261015-179-f2

## Views

Charles and colleagues favor predictable scaling; substantial weight within tested dense-model/data regimes, not evidence that arbitrary decentralization preserves quality (§7). ^c2i-20261015-179-v1

## Summary

Fitted hyperparameter/loss relationships use 35M–2.4B models; larger 4B/10B runs test extrapolation (§3/Table 3). Comparisons hold model/token budgets fixed, not identical batch sizes. Network model assumes co-located replicas and 10/100/400Gbps links; practical runtime, broader datasets and alternative architectures remain unvalidated (§7/AppendixB).

## Key numbers

- Final Table6:10B data-parallel loss2.090;two-replica2.083/2.086;four-replica2.098/2.096. Four-replica values are worse than data-parallel. (Printed p.9,Table6).
- 10/100/400Gbps network archetypes are instructive modeling assumptions,not observed system timings. (Printed p.17,AppendixB.3).

## Methods and limits

Read final proceedings byline,Table6 and timing-model appendix;no runtime or training replication.

Read final proceedings byline,Table6 and timing-model appendix;no runtime or training replication.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Final proceedings PDF byline says Keith Rush. Preserve that source byline if registry/landing page says John Rush.

## Versions and access

- https://papers.nips.cc/paper_files/paper/2025/hash/99acb4c087266e80b547aed79247266b-Abstract-Conference.html
- https://papers.nips.cc/paper_files/paper/2025/file/99acb4c087266e80b547aed79247266b-Paper-Conference.pdf

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot escher 2026-10-15/Scaling Laws for DiLoCo - Measured Loss Versus Modeled Runtime.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

### Facts checked in this import

- Original, 2025: measured 4B/10B runs use "hyperparameters predicted by individual and joint scaling laws" (Table 6, p.9). At 10B, two-replica losses are 2.083/2.086 versus data-parallel 2.090; four-replica losses 2.098/2.096 are higher. As of 2025; original source statement. ^c2imp20261015-78-f1

- Original, 2025: network archetypes are "not based on any actual systems" (Appendix B.3, p.17). Wall-clock advantages are modeled, not observed WAN elapsed times. As of 2025; original source statement. ^c2imp20261015-78-f2

### Source check

Primary passage checks completed for the two Facts below. 

### Versions and access

- https://papers.nips.cc/paper_files/paper/2025/hash/99acb4c087266e80b547aed79247266b-Abstract-Conference.html
- https://papers.nips.cc/paper_files/paper/2025/file/99acb4c087266e80b547aed79247266b-Paper-Conference.pdf
