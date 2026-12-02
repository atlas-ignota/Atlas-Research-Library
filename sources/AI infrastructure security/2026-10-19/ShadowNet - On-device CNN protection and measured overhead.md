---
type: "source"
kind: "paper"
accessed: "2026-10-19"
tier: 1
areas: ["AI infrastructure security"]
topics: ["On-device model recovery, reuse and protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "ShadowNet: A Secure and Efficient On-device Model Inference System for Convolutional Neural Networks"
author: ["Sun, Zhichuang", "Sun, Ruimin", "Liu, Changming", "Chowdhury, Amrita Roy", "Lu, Long", "Jha, Somesh"]
issued: "2023-05"
publisher: "2023 IEEE Symposium on Security and Privacy (SP)"
link: "http://dx.doi.org/10.1109/SP46215.2023.10179382"
doi: "10.1109/sp46215.2023.10179382"
arxiv: "2011.05905"
---

# ShadowNet: A Secure and Efficient On-device Model Inference System for Convolutional Neural Networks

**Provenance.** Primary paper read as arXiv v4, 2023-07-06; helper-verified DOI identifies IEEE S&P 2023 publication. Found through mobile extraction literature. Later attacks are already held in [[No Privacy Left Outside]] and [[Game of Arrows]].

**Who is behind it.** Google, FIU, Northeastern, UC San Diego and Wisconsin researchers. Authors design/evaluate their system and include authors of the earlier mobile-app protection study. Later recovery attacks limit the original confidentiality interpretation.

## Facts

- ShadowNet transforms linear weights for untrusted accelerators, retains nonlinear computation/restoration in a TEE and refreshes masks per inference (§§III–V). It explicitly excludes "model inference integrity" and "side channel attacks on the TEE" (§III-B). As of 2023 v4; original design/assumptions. ^f1
- Prototype uses Hikey960/Android P/OP-TEE; reserved secure memory expands "from 16MB to 64MB", shared memory from 2MB to 8MB (§V-E). ResNet-404 is 28MB (§III-C), and tests cover five classification/detection CNNs, rather than LLMs. Original setup. ^f2
- CPU comparisons report added times of 252ms MobileNet, 30ms ResNet-44, 5ms MiniVGG, 281ms ResNet-404 and 451ms YOLOv4-tiny (§VI-B), with the "mean of 100 trials" (Fig.7 caption). The wording "increasing the model inference time by 0.6× to 1.6×" describes additional time: approximate total CPU time is 1.6–2.6× baseline, calculated here. Original measurements and explicit interpretation. ^f3
- Object-detection quality is "57.06% mAP and 55.90% mAP, respectively" for original and protected YOLOv4-tiny at 50% IoU (§VI-A). This is task accuracy, not extraction success. Original measurement. ^f4

## Views

- Sun and colleagues consider the accelerator-compatible TEE design practical despite extra latency. They report a MobileNet demo falling from about six to two-and-a-half processed images/s (§VI-B); acceptability is their judgment, not evidence that deployed users accept that cost. ^v1

## Summary

ShadowNet addresses the inability of traditional mobile enclaves to accommodate large models and use ordinary accelerators safely. It transforms exposed linear weights and uses protected nonlinear operations and reconstruction to recover outputs, keeping small secrets in TrustZone. The prototype modifies trusted software and secure-memory allocation as well as the inference stack.

The reported latency is appreciable. The paper's phrasing of 0.6–1.6 times is an increase, rather than a total protected/unprotected ratio. The absolute added milliseconds and the demo's throughput decline make that clear. Model quality is similar but not exactly preserved; the YOLO mAP comparison measures the numerical tradeoff.

The security model assumes enclave confidentiality and excludes integrity and side channels. Later primary papers in the library attack obfuscation approaches including ShadowNet, often with public-parent-model assumptions. The 2024 Nayan reproduction study also reports difficulty applying it to collected real apps. Original benchmarks therefore demonstrate costs and a proposed mechanism, with protection robustness and adoption requiring separate evidence.

## Methods and limits

Five CNNs on one developer-board stack. No existing Google/Apple implementation assessed. No independent model conversion/extraction test performed here. Later attack notes should accompany original security claims.

## Versions and access

- https://arxiv.org/abs/2011.05905
- ShadowNet - On-device CNN protection and measured overhead - Full text
