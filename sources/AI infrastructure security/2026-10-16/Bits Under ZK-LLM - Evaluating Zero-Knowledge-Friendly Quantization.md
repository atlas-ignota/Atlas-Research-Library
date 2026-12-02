---
type: "source"
kind: "paper"
title: "Bits Under ZK-LLM: Evaluating Zero-Knowledge-Friendly Quantization for Verifiable Private LLM Inference"
author: ["Yoon, Taeung","Zhang, Yupeng","Liao, Xiaojing"]
issued: "2026-09-29"
publisher: "arXiv"
link: "https://arxiv.org/abs/2609.36437"
arxiv: "2609.36437"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Remote attestation of AI inference"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2609.36437v1"
---

# Bits Under ZK-LLM: Evaluating Zero-Knowledge-Friendly Quantization for Verifiable Private LLM Inference

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://arxiv.org/html/2609.36437v1). Scope: v1 title/byline/license, §4 operation coverage, Appendix A numerical validation, acknowledgments. Also read conclusion/interpretation passages cited in Views. Also checked Appendix H protocol scope.

## Who is behind it

UIUC authors evaluate their own framework; acknowledgments name NSF and an Amazon research award.

## Facts

- In the utility evaluator, uncovered operations "remain in floating-point arithmetic"; quantized operations are simulated through quantize-dequantize modules (§4; original v1 methods, 2026-09-29). ^f1
- The Min-K% use case focuses on the probability "score part", taking model-output probabilities as input rather than implementing full LLM inference in that component (Appendix H; original v1 method, 2026-09-29). ^f2

## Views

- Yoon et al. recommend operator-specific precision rather than uniformly lowering it (§6); no calibrated confidence stated. ^v1

## Reading limits

Table 1 ratios and cost extrapolation were not checked. The membership statistic is probabilistic evidence, distinct from verified training history.
