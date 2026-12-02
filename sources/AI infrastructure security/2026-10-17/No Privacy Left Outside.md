---
type: source
kind: paper
title: "No Privacy Left Outside: On the (In-)Security of TEE-Shielded DNN Partition for On-Device ML"
author: ["Zhang, Ziqi","Gong, Chen","Cai, Yifeng","Yuan, Yuanyuan","Liu, Bingyan","Li, Ding","Guo, Yao","Chen, Xiangqun"]
issued: "2023-10-11"
publisher: "arXiv"
link: "https://arxiv.org/abs/2310.07152"
arxiv: "2310.07152"
license: "CC BY 4.0"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# No Privacy Left Outside: On the (In-)Security of TEE-Shielded DNN Partition for On-Device ML

**Provenance.** Primary IEEE S&P2024 work, read as arXiv v1 via original HTML and PDF. Found while tracing ShadowNet/SOTER attacks; bib verified the matching arXiv record. Read threat model, model-recovery sections and AppendicesD/F. TableII checked against original HTML headers/cells.

**Who is behind it.** Peking University, HKUST and BUPT researchers evaluate several defenses and introduce their own partition approach. Later [[Game of Arrows]] shares some authors, so the two results are not wholly independent evidence.

## Facts

- The attacker obtains a public pretrained backbone ("pre-trained models", §II-B), architecture, exposed GPU weights and query labels for less than1% of training data (§II-B). It has no TEE secrets. The public ancestor is essential additional access beyond generic architecture knowledge. As of inspected v1,2023-10-11; original threat model. ^f1
- Models are "AlexNet", ResNet18/34 and VGG16_BN/19_BN; datasets CIFAR10/100, STL10 and UTKFace (§III). No LLM recovery experiment is presented. As of 2023-10-11; original source. ^f2
- The ShadowNet attack uses pairwise filter differences to cancel additive masks, matches filter positions to a public model, then fine-tunes with queried labels. It can "recover more than 95% of the filter positions" (Appendix F-B). This is filter-position recovery, not necessarily exact recovery of all private fine-tuned coefficients. As of 2023-10-11; original source. ^f3
- AlexNet/CIFAR10 model-stealing accuracy is 83.72% unshielded,"83.57%" ShadowNet,76.90% SOTER and 24.38% black-box (TableII, original HTML alignment checked). This supplies a near-complete functional recovery example under the paper's public-model/query assumptions. As of 2023-10-11; original source. ^f4
- Appendix D's100 epochs (the source says "train the victim models for 100 epochs") concern victim-model preparation. No exact attack wall-clock/GPU-hours or clearly identified recovery epoch total was established in this reading. The victim-training budget must not be reported as attack cost. Original scope. As of 2023-10-11; original source. ^f5

## Views

- Zhang and colleagues argue that partial shielding must account for public pretrained parameters: unshielded weights and public hidden components can be recombined into a useful surrogate. This attacks a weaker assumption in older confidentiality evaluations rather than requiring hardware compromise. ^v1

## Summary

This early direct evaluation of partial-TEE shielding makes the public-checkpoint adversary explicit. The model recipient can combine offloaded private weights with a public backbone and a small query-labeled dataset. For ShadowNet, algebraic mask cancellation and matching recover most filter positions; a CIFAR10 example reaches nearly the unshielded attack baseline.

The relevance is usable model reconstruction, not only inference privacy or random tampering. Yet the experiments remain small vision models, and the recovery computation is incompletely disclosed. The query fraction and public-parent requirement are firmer than an unsupported claim that it costs100 epochs or a fixed number of GPU-hours.

## Key numbers

- Under 1% task-data query budget.
- Above 95% filter-position recovery; ShadowNet AlexNet/CIFAR10 surrogate83.57% vs83.72% unshielded (Appendix F/TableII).

## Methods and limits

Authors' controlled attacks; table structure verified, no independent execution. Reading was scoped to model recovery rather than all membership-inference/privacy results.

## Versions and access

ArXiv2310.07152v1 / IEEE S&P2024 are versions of this work. No Privacy Left Outside - Full text reproduces the inspected CC BY 4.0 preprint.
