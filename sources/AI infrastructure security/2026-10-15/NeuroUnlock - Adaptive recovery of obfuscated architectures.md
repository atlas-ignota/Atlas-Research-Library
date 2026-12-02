---
type: "source"
kind: "paper"
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-2"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
title: "NeuroUnlock: Unlocking the Architecture of Obfuscated Deep Neural Networks"
author: ["Ahmadi, Mahya Morid","Alrahis, Lilas","Colucci, Alessio","Sinanoglu, Ozgur","Shafique, Muhammad"]
issued: "2022-06-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2206.00402"
arxiv: "2206.00402"
license: "arXiv non-exclusive distribution licence"
tier: 2
bib: "verified"
retracted: false
csl-type: "preprint"
---

# NeuroUnlock: Unlocking the Architecture of Obfuscated Deep Neural Networks

## Provenance
Read v1 HTML §§III–IV,VII and acknowledgments, following NeurObfuscator. The arXiv bibliography helper returned 429; page/PDF byline and date supply provisional fields. The abstract page names IJCNN2022 as the forthcoming version of record; that edition was not read separately.

## Who is behind it
TU Wien and NYU Abu Dhabi researchers evaluate their own attack and ReDLock defense. Funding includes the TU Wien/UAS doctoral college and Tamkeen-funded NYUAD centers (§IX). Claims of irreversible randomization are author assessments, not general cryptographic guarantees.

## Facts

- The attacker is assumed to have system privilege, model inputs/outputs and "the DNN obfuscation tool" (§III); profiling requires privileged Nsight counters (§IV). As of June 2022 v1; original threat assumption, stronger than ordinary provider-visible external metadata. ^f1
- On held-out generated CNNs, mean layer edit error falls from 0.62 to 0.20 after learning to undo NeurObfuscator. Anchor: "0.62" (§VII-A1). ReDLock leaves error 0.60. Original author experiment, same edition. ^f2
- Standard VGG/ResNet cases improve from 0.64 to 0.31; ReDLock leaves 0.64. Anchor: "0.31" (§VII-A2). These are normalized reconstruction errors, not model-classification accuracies. Original result, same edition. ^f3
- Tested mean latency factors are "1.37" for NeurObfuscator and 2 for ReDLock (§VII-B). Original useful-computation cost comparison, same edition; not the original paper's separately selected 2% example. ^f4

## Views

- Ahmadi and colleagues argue that predictable obfuscation can be learned by a sequence-to-sequence inverse model. They propose randomized ReDLock and explicitly leave transformers to future work (§VII-D). ^v1

## Summary
This is an adaptive answer to a fixed-observer defense: learn the obfuscator's transformations from paired examples, then infer the original architecture from an extracted obfuscated sequence. It partly restores reconstruction under one known tool, while substantial errors remain.

ReDLock increases error again, at roughly twice original inference latency in the tested cases. The sequence shows why neither a successful fingerprint nor a successful camouflage example ends the enforcement question. The observer's training distribution and knowledge of the disguise matter.

## Key numbers

- Generated-model error: 0.62 → 0.20; ReDLock residual 0.60 (f2).
- Standard-model error: 0.64 → 0.31; ReDLock residual 0.64 (f3).
- Latency: NeurObfuscator 1.37×; ReDLock about 2× (f4).

## Methods and limits

RTX2080Ti, generated CNN grammar and privileged timing/DRAM/cache data. Dataset accounting is inconsistent: §IV-A says 2,000 dataset-B networks and §VII-A calls its 20% test subset 200. No unknown obfuscator, LLM, batching or CC-On benchmark. Knowing the obfuscation tool is an important access/knowledge assumption.

## 2026-10-15 — codex-1 — gpt-6 (Codex): bibliography maintenance

**Provenance.** The prescribed bibliography helper succeeded for `2206.00402`; its title matches this work. Bibliographic fields and the helper’s retraction result were applied. `retracted: false` records the helper result, not an independent exhaustive retraction audit. This pass checks bibliographic identity only; it does not newly validate the note’s empirical findings. ^c1ft20261015-bib
