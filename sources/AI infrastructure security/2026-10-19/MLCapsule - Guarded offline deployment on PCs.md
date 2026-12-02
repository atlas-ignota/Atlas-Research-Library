---
type: "source"
kind: "paper"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["On-device model recovery, reuse and protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "MLCapsule: Guarded Offline Deployment of Machine Learning as a Service"
author: ["Hanzlik, Lucjan", "Zhang, Yang", "Grosse, Kathrin", "Salem, Ahmed", "Augustin, Maximilian", "Backes, Michael", "Fritz, Mario"]
issued: "2018-08-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/1808.00590"
arxiv: "1808.00590"
---

# MLCapsule: Guarded Offline Deployment of Machine Learning as a Service

**Provenance.** CVPR 2021 workshop edition read from CVF; helper metadata describes the original 2018 arXiv preprint. Helper's Max Augustin expanded to Maximilian following the document byline. Found through offline client model-protection citations.

**Who is behind it.** CISPA, University of Cagliari and University of Tübingen researchers, acknowledging Helmholtz/BMBF support. Academic prototype and authors' own benchmarks. They explicitly warn that known attacks made the then-current SGX generation unsuitable (§1.1).

## Facts

- Attestation precedes provisioning; model layers unseal/decrypt weights and compute inside SGX (§§3–5). Test machine is "i7-6700 CPU @ 3.40GHz and Ubuntu 18.04" (§6). This is a PC enclave design, not an Android TrustZone or Apple implementation. As of read edition; original setup. ^f1
- Convolution-layer overhead "averages around 1.2", with a "peak to 2.3" (§6); Tables 1–2 average 100 executions. The scope is per-layer execution including lifecycle/copy/unsealing work, not a whole-network slowdown. Original measurement. ^f2
- Dense-layer overhead is "not larger than 25 times" under -O3; the authors report roughly 3× without -O3 and attribute the contrast to differing compiler optimization (§6). These are baseline-sensitive layer costs. Original measurement. ^f3
- The evaluated network components include MobileNet and VGG-16 (§6). Complete model-file sizes are not established in this note; capabilities are image recognition. Weights larger than 48MB use encrypted 2MB chunks to manage enclave memory (§6). Original implementation disclosure. ^f4

## Views

- Hanzlik and colleagues propose retaining provider access/query control while moving inference to the client's device. Direct weight protection and black-box extraction are separate: they integrate query-defence logic, with its own cost (§7.2). ^v1

## Summary

MLCapsule uses a trusted execution boundary to preserve the model provider's control while keeping user input local. Following attestation, sealed weight material can be provisioned to a client and executed layer by layer inside an enclave. This is an architectural counterexample to treating every offline service as unrestricted cleartext weight access, conditional on a trustworthy enclave.

The reported costs are heterogeneous. Convolution layers are comparatively close to ordinary execution, while dense layers can be much slower. Compiler choices change relative overheads substantially. Chunked decryption bounds extra enclave memory for large weights. The per-layer numbers should not be promoted into a general whole-model overhead estimate.

The paper explicitly recognizes weaknesses of the SGX generation it uses. It also needs additional mechanisms for issues such as rollback and repeated queries. Thus its prototype demonstrates a design and cost components rather than production-grade resistance to arbitrary hostile PC owners. It provides no evidence about present Apple/Google deployment choices.

## Methods and limits

Read design, SGX implementation and evaluation. No benchmark or attack rerun. Full network size and reliable whole-network time are not retained as verified figures in this note; the numbers above are explicitly per-layer.

## Versions and access

Read edition: https://openaccess.thecvf.com/content/CVPR2021W/TCV/papers/Hanzlik_MLCapsule_Guarded_Offline_Deployment_of_Machine_Learning_as_a_Service_CVPRW_2021_paper.pdf
