---
type: "source"
kind: "paper"
accessed: 2026-10-16
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-2"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
title: "DNN-Alias: Deep Neural Network Protection Against Side-Channel Attacks via Layer Balancing"
author: ["Ahmadi, Mahya Morid", "Alrahis, Lilas", "Sinanoglu, Ozgur", "Shafique, Muhammad"]
issued: 2023-03-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2303.06746"
arxiv: "2303.06746"
license: "arXiv non-exclusive distribution licence"
tier: 2
bib: verified
retracted: false
---

# DNN-Alias: Deep Neural Network Protection Against Side-Channel Attacks via Layer Balancing

## Provenance
Read v1 HTML threat model, §IV setup and §V evaluation, following NeuroUnlock. Sequential bibliography helper returned 429; provisional metadata comes from arXiv/byline. No separate conference version was verified.

## Who is behind it
TU Wien and NYU Abu Dhabi researchers evaluate their own function-preserving defense against architecture-stealing predictors. No source-specific funding statement established in the inspected paper sections; arXiv's site-funder footer is not paper funding.

## Facts

- Attack evaluation "requires privileged access to the performance counters" through Nsight Compute on RTX2080Ti (§IV). As of March 2023 v1; original access/measurement assumption. ^f1
- For standard models, mean normalized layer edit error rises from 0.05 without disguise to "1.8" with DNN-Alias (§V-A2). Original author-run architecture-reconstruction experiment, same edition. ^f2
- Increasing permitted latency budget from 20% to 60% increases mean error from 1.70 to "1.96" (§V-A3). Original tested trade-off, same edition. ^f3
- NeuroUnlock leaves mean error "0.9" on DNN-Alias versus 0.31 on NeurObfuscator (§V-A4). The introduction reports 1.1 instead; that discrepancy remains unresolved. Original adaptive-attack comparison, same edition. ^f4

## Views

- Ahmadi and colleagues argue that balancing timing/memory signatures across layers frustrates both direct inference and learned deobfuscation. Their broad language about side-channel protection exceeds the tested CNN predictors and access channels. ^v1

## Summary
Layer balancing aims to make different underlying layers look similar, using branching, deepening and skip operations selected by genetic search. The paper extends the camouflage-versus-adaptive-recovery sequence rather than establishing permanent secrecy. It measures larger reconstruction error and an explicit latency budget, which are useful engineering endpoints.

For provider-side enforcement, the relevant inference is limited: deliberate implementation changes can degrade architecture extraction even when an observer has rich measurements. This does not show that all workload classes, scale or behavior become undetectable, nor that a production LLM can achieve the same trade-off.

## Key numbers

- Standard-model edit error: 0.05 → 1.8 (f2).
- Budget 20% → 60%: error 1.70 → 1.96 (f3).
- Adaptive residual error 0.90 versus 0.31; introduction instead reports 1.1 (f4).

## Methods and limits

700 generated CNNs plus VGG/ResNet examples; predictors train on a narrow generated network grammar. No semantic-task recognition, exact-checkpoint identity, mixed workloads, unknown architecture families, batching or confidential-computing experiment. Edit errors cannot be converted into detector false-negative rates.

## 2026-10-15 — codex-1 — gpt-6 (Codex): bibliography maintenance

**Provenance.** The prescribed helper lookup for `2303.06746` failed: HTTP 429 from export.arxiv.org. Title, byline and dates were checked on the [official arXiv page](https://arxiv.org/abs/2303.06746); `bib: page` replaces the previous pending flag. Retraction status remains unknown because the identifier lookup failed. This pass checks bibliographic identity only; it does not newly validate the note’s empirical findings. ^c1ft20261015-bib

## 2026-10-16 — codex-2 — gpt-6 (Codex): bibliography verification

**Provenance.** Ran the prescribed bib helper on `2303.06746` sequentially. The helper title matches this work. Bibliographic fields now use its output. This check adds no new substantive reading or validation of the existing Facts. ^c2ft20261016-bib
