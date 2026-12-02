---
type: source
kind: paper
title: "Black-Box Tuning for Language-Model-as-a-Service"
author: ["Sun, Tianxiang", "Shao, Yunfan", "Qian, Hong", "Huang, Xuanjing", "Qiu, Xipeng"]
issued: 2022-01-10
publisher: "arXiv"
link: "https://proceedings.mlr.press/v162/sun22e.html"
arxiv: "2201.03514"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Black-Box Tuning for Language-Model-as-a-Service

**Provenance.** Read the ICML 2022/PMLR paper, especially §§3–4 and Tables 2–4, following frozen-model learning citations. Helper verifies the arXiv deposit; frontmatter date/publisher are that deposit's metadata. Read edition: PMLR 162:20841–20855. Other version: https://arxiv.org/abs/2201.03514.

**Who is behind it.** Fudan, East China Normal University and Peng Cheng Laboratory researchers; primary algorithm experiments, not a hardware tamper test.

## Facts

- The assumed API "takes a continuous prompt" and "outputs the logits on the masked positions" (§3.1). As of the 2022 experiments; original interface definition, stronger than token input/output. ^f1
- Default optimization uses a 500-dimensional subspace, 50 prompt tokens and population 20; the call budget is "8000" (Table 2). Original experimental configuration; calls evaluate training batches. ^f2

## Views

- Sun and colleagues argue derivative-free prompt optimization permits task adaptation without model-weight access or server-side gradients, given their specified API (§3). They rely on low-dimensional search; no quantified general confidence. ^v1

## Summary

BBT trains continuous prompt embeddings on the client using CMA-ES while the server's RoBERTa-large stays frozen. It is a genuine case of useful optimization around fixed weights. It is not an attack on a complete-model token-only chip: the client must inject continuous embeddings and receive numerical logits.

## Key numbers

- Table 2: 50 prompt tokens, subspace 500, population 20, 8,000 calls (^f2).
- Table 3 SST-2: 89.56±0.25% BBT versus 79.82% manual prompt; 16 examples per class, three splits.

## Methods and limits

Few-shot classification benchmarks and a deliberately provisioned API. Host computation and server inference both contribute. No immutable-weight hardware, discrete-token-only experiment, frontier pretraining or comprehensive residual-capacity bound.

**Library inference.** Certification must specify the numerical input/output interface. Frozen weights leave different learning possibilities when continuous inputs, logits or intermediate features are exposed. Evidence from this stronger interface cannot be transferred directly to APPEND/STEP/CLEAR.
