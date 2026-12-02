---
type: "source"
kind: "paper"
title: "GPUHammer: Rowhammer Attacks on GPU Memories are Practical"
author: ["Lin, Chris S.","Qu, Joyce","Saileshwar, Gururaj"]
issued: "2025-07-10"
publisher: "arXiv"
link: "http://arxiv.org/abs/2507.08166"
doi: "10.48550/arXiv.2507.08166"
arxiv: "2507.08166"
accessed: "2026-10-15"
license: "CC BY4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# GPUHammer: Rowhammer Attacks on GPU Memories are Practical

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: GPUThor/GPUBreach backward reference; v2 HTML assumptions, evaluation, discussion and mitigations read. Original 2025 conference work; metadata describes revised preprint.

**Who is behind it.** University of Toronto. Toronto hardware-security researchers; NSERC/NSERC-CSE funding (§13). Firsthand experiments; novelty incentives, not independent replication.

## Facts

- Threat/evaluation assumptions include disabled ECC,same-GPU co-location and RAPIDS Memory Manager allocation. Source text: "ECC is disabled" (§2.5;§8.2). source edition 2025-07-10; original documented statement; checked 2026-10-15. ^c2i-20261015-174-f1
- Five FP16 ImageNet models;authors report highest degradation across50attempts for each of four flips. Table4 includes ResNet50 top1 falling80.26% to0.08%,an80.18percentage-point change. Source text: "highest RAD" (§8.3;Table4). source edition 2025-07-10; original documented statement; checked 2026-10-15. ^c2i-20261015-174-f2

## Views

Lin and colleagues recommend ECC (§10). Credible for their single-bit threat; not general immunity, especially alongside later GPUThor. ^c2i-20261015-174-v1

## Summary

Physical memory corruption damages inference integrity, distinct from later host-escalation experiments.

## Key numbers

- Five FP16 ImageNet models;authors report highest degradation across50attempts for each of four flips. Table4 includes ResNet50 top1 falling80.26% to0.08%,an80.18percentage-point change. (§8.3;Table4).

## Methods and limits

Selected maxima, not one-shot success probabilities. No demonstrated frontier-model compromise or fleet distribution; MIG/confidential-computing co-location assumptions differ (§9).

Read access assumptions,evaluation selection procedure,Table4 and version/byline header;no exploit code reproduced or executed.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. September16,2026 is the v2 revision date;the paper header identifies original2025 conference work. Root should use successful bib issued field and preserve revision separately. Checked results are selected maxima,not one-shot probabilities.

## Versions and access

- https://arxiv.org/abs/2507.08166v2
- https://arxiv.org/html/2507.08166v2

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot escher 2026-10-15/GPUHammer - Image-Model Integrity Loss and ECC Cost Boundaries.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

### Facts checked in this import

- Setup assumes "ECC is disabled" (§8.2), same-GPU co-location and RAPIDS Memory Manager. As of 2025-07-10; original source statement. ^c2imp20261015-29-f1

- Five FP16 ImageNet models; "highest RAD" across "50 attempts", repeated for four flips (§8.3). ResNet50 top-1 falls 80.26%→0.08% in one selected result (Table 4), an 80.18-percentage-point loss, not an 80% relative loss. As of 2025-07-10; original source statement. ^c2imp20261015-29-f2

### Source check

Primary passage checks completed for the two Facts below. 

### Versions and access

- https://arxiv.org/abs/2507.08166v2
- https://arxiv.org/html/2507.08166v2
