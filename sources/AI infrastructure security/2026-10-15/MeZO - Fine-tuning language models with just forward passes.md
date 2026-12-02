---
type: source
kind: paper
title: "Fine-Tuning Language Models with Just Forward Passes"
author: ["Malladi, Sadhika", "Gao, Tianyu", "Nichani, Eshaan", "Damian, Alex", "Lee, Jason D.", "Chen, Danqi", "Arora, Sanjeev"]
issued: 2023-05-27
publisher: "arXiv"
link: "https://arxiv.org/abs/2305.17333"
arxiv: "2305.17333"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Fine-Tuning Language Models with Just Forward Passes

**Provenance.** Read arXiv v3, especially §2/Algorithm 1 and §3, following forward-only training searches. Helper matches the work. Also published at NeurIPS 2023; this note retains the verified arXiv metadata and identifies the read revision.

**Who is behind it.** Princeton machine-learning researchers; algorithm authors evaluating their own implementation on GPUs. Not an accelerator-security evaluation.

## Facts

- SPSA estimates an update using "only two forward passes" (§2, p.3). As of v3; original method, not backpropagation. ^f1
- Algorithm 1 explicitly says "Modify parameters in place" (p.3): evaluations perturb weights, and the optimizer subsequently changes them. Original algorithm; frozen weights are not its assumption. ^f2
- The authors report that MeZO "requires significantly more training steps" than Adam fine-tuning (§3, p.5). Original experimental comparison; memory savings do not imply fewer evaluations. ^f3

## Views

- Malladi and colleagues argue forward-only optimization makes large-model fine-tuning possible at inference-like memory costs; their reasoning combines in-place perturbation with experimental task performance (§§2–3). Confidence is not quantified. ^v1

## Summary

MeZO uses loss differences between perturbed forward evaluations to estimate an update. Seeded reconstruction avoids storing a full random perturbation. It is useful evidence against treating the absence of a backward engine as a prohibition on learning.

## Key numbers

- OPT experiments include models up to 66B parameters (§3).
- One 80GB A100 accommodates 30B with MeZO versus 2.7B for Adam fine-tuning (Figure 1).
- The reported OPT protocol uses 20,000 MeZO steps versus five Adam epochs, 625 steps (§3.2); those are different optimizer schedules.

## Methods and limits

Prompted task fine-tuning; not training a frontier model from scratch. The method requires mutable full parameters or mutable parameter-efficient components. Experiments use general GPUs and task-specific tuning; no physical or authentication bypass is tested.

**Library inference.** Defeating a weight-authentication gate could make an inference datapath useful for learning even without backpropagation. MeZO alone gives no attack on hardwired weights. Supporting LoRA similarly requires a mutable adapter path; freezing the base is not equivalent to eliminating every trainable component.
