---
type: source
kind: paper
title: "VeriLoRA: Fine-Tuning Large Language Models with Verifiable Security via Zero-Knowledge Proofs"
author: ["Liao, Guofu", "Wang, Taotao", "Zhang, Shengli", "Zhang, Jiqun", "Shi, Long", "Tao, Dacheng"]
issued: 2026
publisher: "Proceedings 2026 Network and Distributed System Security Symposium"
link: "http://dx.doi.org/10.14722/ndss.2026.242361"
doi: "10.14722/ndss.2026.242361"
arxiv: "2508.21393"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model training provenance and hidden-behavior assurance"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# VeriLoRA: Verifiable LoRA Fine-Tuning

**Provenance.** Followed verifiable-training leads to arXiv v3, December 2, 2025. Read abstract, protocol/security overview and experimental §§VI-A–D. NDSS 2026 DOI bibliography matches the preprint title/authors; note uses the proceedings metadata. Both versions belong to this work. Code: https://github.com/liaoguofu/VeriLoRA; not run.

**Who is behind it.** Liao, Wang and both Zhangs at Shenzhen University; Shi at Nanjing University of Science and Technology; Tao at Nanyang Technological University. Academic cryptographic systems research; authors benchmark their own GPU implementation. Funding not established in sections read.

## Facts

- Six 3B–13B models are tested on one A100 80GB (§§VI-A–B). Evaluation is a "mini-batch" with "a single data sample" (§VI-D1). December 2, 2025 v3; original measurements, not full-run timing. ^f1
- Proving takes "121.93 seconds" to "249.38 seconds" (§VI-D1); checking takes 1.87–3.73 seconds (§VI-D2). Same edition/date; original reported ranges. ^f2
- Separate commitment generation is 156–554 seconds and "dominates the wall-clock latency" (§VI-D3). Same edition/date; original measurement, excluded from treating proving alone as complete cost. ^f3

## Views

- Authors propose verifying forward/backward computation and adapter updates while hiding weights/data. The primitive establishes correctness of the declared LoRA computation, not absence of other work. The latter distinction is Library inference from its proved statement and evaluation. ^v1

## Summary

VeriLoRA extends transformer proofs into declared parameter-efficient fine-tuning. Its GPU implementation combines lookup arguments, sumcheck and polynomial commitments.

The measurements cover one sample rather than completed frontier training. Commitment generation is substantial, and the paper's cumulative memory sum is not peak memory: computations run sequentially within the 80GB device. This is useful evidence that fine-tuning steps can be proved. A training-under-threshold regime additionally needs complete attribution and accumulation of all relevant steps, including undeclared parallel work and multiple providers; none is demonstrated here.

## Key numbers

- Six models, up to 13B; one A100 80GB (§§VI-A–B; f1).
- 121.93–249.38 s proving; 1.87–3.73 s checking; separate 156–554 s commitments (§VI-D; f2–f3).

## Methods and limits

Developer-run single-sample experiments; no integrated FLOP ledger, aggregate cap, malicious-operator trial or independent reproduction. Read v3 rather than assuming an older abstract's practical-scale claim means whole-run verification.
