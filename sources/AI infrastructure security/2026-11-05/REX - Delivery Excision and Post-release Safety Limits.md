---
type: "source"
kind: "paper"
title: "Towards Architectural-Level Safety Control: Relocating Hazardous Knowledge into Removable Experts in Mixture-of-Experts Models"
author:
  - "Jin, Cheng"
  - "Ma, Zhongtian"
  - "Wang, Xiao"
  - "Qi, Han"
  - "Wen, Xiaoyu"
  - "Wang, Xiang"
  - "Sun, Youbang"
  - "Hu, Xia"
  - "Zhou, Bowen"
  - "Lu, Chaochao"
  - "Zhang, Qiaosheng"
issued: "2026-10-19"
publisher: "arXiv"
arxiv: "2610.25791"
link: "http://arxiv.org/abs/2610.25791"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Unlearning robustness and capability recovery"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2610.25791v1"
written-by: "gpt-6"
---

# Towards Architectural-Level Safety Control: Relocating Hazardous Knowledge into Removable Experts in Mixture-of-Experts Models

## Provenance
A dot draft imported after checking two factual blocks against the original source in this session. Read edition: arXiv:2610.25791v1 [cs.CR]19Oct2026. Source artifacts and independent replication were not audited.

## Who is behind it
The authors evaluate their own architectural-safety method and controlled release pipeline; WMDP multiple-choice knowledge scores are used as the hazardous-capability proxy.

## Facts
- Three MoE backbones and two domains are compared under one fixed standard full-parameter fine-tuning procedure using the same nominal 250M-token trajectory, data order and seed. Exact excerpt: "one fixed standard fine-tuning procedure" (§4.1 Setup). As of 2026-11-05. Original source findings/account. ^f1
- The main post-training route trains the recombined full model and excises the target experts at delivery, distinct from directly fine-tuning the already-excised model. Exact excerpt: "the target experts are excised at delivery" (Figure1caption;§3.6;Table5caption). As of 2026-11-05. Original source findings/account. ^f2

## Views
- Cheng Jin; Zhongtian Ma; Xiao Wang; Han Qi; Xiaoyu Wen; Xiang Wang; Youbang Sun; Xia Hu; Bowen Zhou; Chaochao Lu; Qiaosheng Zhang: Jin and colleagues argue that the target knowledge remains concentrated in the removable experts rather than being irrecoverably erased, because adding those experts back restores benchmark performance. (§4.2). ^v1

## Summary
REX aims to place hazardous knowledge into removable experts in mixture-of-experts models, preserving an authorized full model while producing a reduced public model by excision. The experiments cover three backbones and two domains. After relocation and residual cleanup, the main post-training route trains the recombined full model and removes target experts at delivery. Every route receives the same nominal 250 M-token standard fine-tuning trajectory, so the result concerns a controlled pipeline rather than adaptive attacker retraining of released weights. Table 5 separately studies direct fine-tuning of the excised model, which restores substantially more benchmark accuracy. WMDP is a four-choice knowledge measure, not demonstrated harmful operational capability; comparisons also depend on the utility checkpoint. The distinction between delivery-time separation and post-release robustness is central.

## Key numbers
- Three MoE backbones and two domains are compared under one fixed standard full-parameter fine-tuning procedure using the same nominal 250M-token trajectory, data order and seed.

## Methods and limits
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Reproduction status
No document-specific redistribution prohibition established in the inspected edition. ArXiv non-exclusive licensing alone is not a prohibition under the user instructions; wanted is appropriate for deferred fulltext.
