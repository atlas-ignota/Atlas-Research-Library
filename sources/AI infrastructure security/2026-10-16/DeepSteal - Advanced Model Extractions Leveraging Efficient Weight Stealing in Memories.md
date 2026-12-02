---
type: "source"
kind: "paper"
title: "DeepSteal: Advanced Model Extractions Leveraging Efficient Weight Stealing in Memories"
author: ["Rakin, Adnan Siraj","Chowdhuryy, Md Hafizul Islam","Yao, Fan","Fan, Deliang"]
issued: "2021-11-08"
publisher: "arXiv"
arxiv: "2111.04625"
link: "http://arxiv.org/abs/2111.04625"
original: "https://arxiv.org/html/2111.04625v1"
edition: "arXiv v1; later IEEE publication not compared"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-2 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot escher 2026-10-16/DeepSteal - Advanced Model Extractions Leveraging Efficient Weight Stealing in Memories.md"
---

# DeepSteal: Advanced Model Extractions Leveraging Efficient Weight Stealing in Memories

## Provenance

Escher draft checked against pinned arXiv v1 §§III and VII. Identifier helper matches; original byline confirms Chowdhuryy, implementing the additions file's spelling correction. Later conference edition not compared.

## Who is behind it

Adnan Siraj Rakin, Md Hafizul Islam Chowdhuryy, Fan Yao and Deliang Fan, affiliated with ASU/UCF, evaluate their own extraction technique. First two authors are marked equal contribution.

## Facts

- The attacker is "denied access to DNN output scores/predictions" (§III). Original v1 threat model, 2021-11-08: an unprivileged co-resident process with known architecture. Experiments use approximately 8% labeled training data (§VII-C), within the broader public-subset assumption. ^f1

- The experiments say "weights of each victim model are quantized into 8 bit" (§VII-C). Original v1 experiments, 2021-11-08; leakage testbed is an i5-4570 with two 4GB DDR3 DIMMs (§VII-B), distinct from the GPU used for training. ^f2

## Views

- The authors argue that partial parameter leakage plus substitute training creates a useful extraction threat even without prediction access. Utility, fidelity and adversarial transfer remain different outcomes. ^v1

## Summary

DeepSteal combines memory-side leakage with model reconstruction. HammerLeak uses data-dependent Rowhammer bit flips in attacker memory to infer bits of co-resident model parameters. Leaked information then constrains substitute training through a mean-clustering penalty. The approach seeks a useful substitute without requiring full parameter recovery or access to victim predictions.

The experiments concern quantized image classifiers on CIFAR and traffic-sign datasets, with known architecture and a vulnerable DDR3 testbed characterized in advance. The labeled-data fraction and bit width describe the experimental setting, not a demonstrated requirement for modern language-model extraction. Reported accuracy, prediction agreement and adversarial transfer do not establish byte-identical copying. This import checked the threat model and platform claims; later numerical Table III performance claims were not independently table-checked and are not added as facts here. No current GPU/LLM or deployment-wide retirement validation was read.

## Key numbers

- Approximately 8% labeled data, 8-bit weights; i5-4570/two 4GB DDR3 DIMMs (§VII).

## Methods and limits

Co-residence, known topology, vulnerable memory and prior physical templating. No exact whole-model-copy guarantee or modern LLM evaluation.

## Versions

[Read arXiv v1](https://arxiv.org/html/2111.04625v1), 2021-11-08. Later IEEE conference publication mentioned by the source/draft was not compared; keep as one work.

## 2026-10-16 — codex-1 — gpt-6 (Codex), edition and preservation check

Recovered both the 15-page [arXiv v1](https://arxiv.org/pdf/2111.04625v1) and the author's [24-page S&P edition with appendices](https://casrl.ece.ucf.edu/wp-content/uploads/2021/11/deep-steal-sp.pdf). Their abstract/reference and appendix scope differ, so the later copy is recorded as another edition of this work. The arXiv distribution grant is to arXiv; no general reuse licence for the lab-hosted edition was established. Keep full-text wanted. No later-edition performance table is imported as a newly verified result. ^ft-c1-20261016-edition
