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
title: "NeurObfuscator: A Full-stack Obfuscation Tool to Mitigate Neural Architecture Stealing"
author: ["Li, Jingtao","He, Zhezhi","Rakin, Adnan Siraj","Fan, Deliang","Chakrabarti, Chaitali"]
issued: "2021-12-12"
publisher: "2021 IEEE International Symposium on Hardware Oriented Security and Trust (HOST)"
link: "https://doi.org/10.1109/HOST49136.2021.9702279"
doi: "10.1109/host49136.2021.9702279"
arxiv: "2107.09789"
tier: 2
bib: "verified"
retracted: false
---

# NeurObfuscator: A Full-stack Obfuscation Tool to Mitigate Neural Architecture Stealing

## Provenance
Read [arXiv v1](https://arxiv.org/html/2107.09789), especially threat model, evaluation and §§VI-A–B, plus the [authors' correction](https://github.com/zlijingtao/Neurobfuscator). DOI helper verified the same work's HOST edition; arXiv helper failed with 429. Metadata describes HOST; the inspected preprint is July 20, 2021. Despite the HTML's CC BY label, the PDF carries an IEEE notice requiring permission for "redistribution to servers or lists" (PDF p.1); no full text reproduced.

## Who is behind it
Arizona State and Shanghai Jiao Tong researchers create and evaluate the defense. The goal is model-IP protection, which gives them an incentive to show architectural extraction failure. Their public correction makes one functionality comparison explicitly unreliable.

## Facts

- Sequence obfuscation on a ResNet18/ImageNet implementation produces normalized layer edit error 2.44, described as 44 layers' difference, with "2% inference latency overhead" (§VI-A). As of inspected 2021 preprint; original author-run evaluation. Edit error is not a percentage of undetected deployments. ^f1
- At a 2% latency budget, an example convolution's true 64/128 input/output channels is estimated as 207/93, dimension error 2.51. Anchor: "207 input and 93 output channels" (§VI-B/Table VII). Original dimension-predictor result, same edition. ^f2
- The authors state that the published §VI-C experiment trained obfuscated scripts rather than the attacker's extracted models, and call it "not rigorous" (repository README correction, accessed October 15, 2026). Original author correction; it qualifies that functionality experiment, not a retraction of every timing result. ^f3

## Views

- Li and colleagues argue that function-preserving branching, widening, dummy operations, fusion and schedule changes can hide architecture at a chosen latency budget. The reported low-cost examples do not establish protection against an adaptive attack trained on the obfuscator. ^v1

## Summary
The central mechanism is deliberate alteration of the execution signature while preserving the intended network computation. Both layer-sequence and dimension predictors can be pushed far from the original architecture. This supplies a concrete challenge to claims that architecture extraction automatically identifies a noncooperating workload.

The correct endpoint is reconstruction error against particular predictors on vision models. It is not general semantic invisibility, and the authors' correction prevents using the original functionality comparison as proof about what an extracted model could learn. NeuroUnlock is the relevant adaptive successor.

## Key numbers

- ResNet18: 2.44 layer edit error at 2% latency overhead (f1).
- Example convolution: 64/128 channels → estimated 207/93; dimension error 2.51 at 2% budget (f2).

## Methods and limits

Nsight-based timing, DRAM/cache measurements on consumer GPUs; generated CNN architectures train the predictors. No production confidential GPU, variable batching, multi-GPU deployment or unknown-obfuscator validation. The IEEE notice and author correction were read separately from the arXiv HTML metadata.
