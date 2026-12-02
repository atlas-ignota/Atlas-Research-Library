---
type: source
kind: paper
title: "DiFR: Inference Verification Despite Nondeterminism"
author: ["Karvonen, Adam", "Reuter, Daniel", "Rinberg, Roy", "Marks, Luke", "Garriga-Alonso, Adrià", "Warr, Keri"]
issued: 2025-11-25
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.20621"
arxiv: "2511.20621"
license: "CC BY 4.0"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# DiFR: Inference Verification Despite Nondeterminism

**Provenance.** Original v1 preprint followed from Amodo's recomputation prototypes. Read abstract/introduction, related-work boundary, §§5–7 and selected appendices, especially heterogeneous-hardware results. Bibliography verified by supplied helper. Code linked at https://github.com/adamkarvonen/difr; not executed. DiFR - Inference Verification Despite Nondeterminism - Full text.

**Who is behind it.** Karvonen, Reuter, Rinberg and Marks worked through MATS; Rinberg also Harvard, Garriga-Alonso FAR AI, Warr Anthropic. MATS support acknowledged. Authors evaluate their own inference-integrity detector, not a treaty or cluster-completeness monitor.

## Facts

- Experiments use three 8B/30B dense/MoE models, nine configurations each, 2,000 prompts and up to 512 generated tokens (§5). The paper reports "approximately 1 million output tokens per configuration". November 25, 2025; original experiment. ^f1
- Token-DiFR reports detecting 4-bit quantization with "AUC > 0.999 within 300 output tokens" (abstract). Same date; controlled misconfiguration result, not an adaptive evasion guarantee. ^f2
- Methods "require access to model weights" (§7.2). Same date; original deployment requirement, excluding arbitrary closed-model APIs without trusted access. ^f3
- Greedy-only probes are "vulnerable to selective cheating" (§7.2). Same date; original limitation: a provider can treat audit-style queries differently from production requests. ^f4

## Views

- Authors recommend seed-synchronized token replay; activation projections provide a more sample-efficient check of the forward pass. Activation consistency alone cannot establish authentic sampling (§2.2). ^v1
- Calibrating acceptable numerical noise is a deployment choice. Broadening the honest baseline can hide small misconfigurations, especially with Qwen3-30B-A3B (§6.1, Appendix K). ^v2

## Summary

DiFR is working open-weight inference verification software. A trusted verifier recomputes teacher-forced outputs and scores deviations while accommodating legitimate floating-point differences. Shared random seeds constrain sampling; activation projections detect smaller forward-pass changes with fewer tokens.

The study varies GPU type, tensor parallelism and inference engine, then introduces quantization, temperature and seed changes and simulated sampling faults. It includes a simple adversarial temperature adjustment that defeats a cross-entropy baseline but not Token-DiFR in the tested case.

This supplies a usable component for checking reported inference, including Amodo's prototype. It does not establish that a cluster performs no concurrent training, identify AI-R&D intent or meter cumulative training FLOPs. The word trustless in the paper still presupposes a trusted model/reference and calibrated implementation tolerances.

## Key numbers

- Three models; nine configurations; 2,000 prompts; ≤512 output tokens (§5; f1).
- >0.999 AUC within 300 tokens for 4-bit quantization (abstract; f2).
- Activation communication reduction reported as 25–75% versus prior methods (abstract); does not include the verifier's recomputation cost.

## Methods and limits

Token-level 50/50 train/test partition; batches aggregated for detection (§5.2). Read AUC as a discrimination measure, not 99.9% recall at a chosen production threshold. Broad honest-environment pooling can defeat the smallest-change tests; no speculative-decoding experiment (§7.4). No comprehensive adaptive attacker or complete compute-accounting evaluation.
