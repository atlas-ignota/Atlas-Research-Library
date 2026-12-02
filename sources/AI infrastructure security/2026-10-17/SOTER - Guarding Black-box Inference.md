---
type: source
kind: paper
title: "SOTER: Guarding Black-box Inference for General Neural Networks at the Edge"
author: ["Shen, Tianxiang","Qi, Ji","Jiang, Jianyu","Wang, Xian","Wen, Siyuan","Chen, Xusheng","Zhao, Shixiong","Wang, Sen","Chen, Li","Luo, Xiapu","Zhang, Fengwei","Cui, Heming"]
issued: "2022-07"
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/atc22/presentation/shen"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SOTER: Guarding Black-box Inference for General Neural Networks at the Edge

**Provenance.** Original USENIX ATC2022 paper, pp.723–738, traced backward from partial-TEE attacks. Read design, adversary and substitution/integrity experiments. Bibliography taken from the original venue page.

**Who is behind it.** HKU, Huawei, Hong Kong Polytechnic University and SUSTech researchers. Huawei Flagship Research Grant and public funders acknowledged. Authors develop/evaluate their own serving system.

## Facts

- SGX hardware/firmware is trusted; "any components outside the enclave are untrusted" (§3.2, p.726). Secret scalar parameter morphing allows selected linear operators on the GPU, with restoration inside the TEE (§4.1). This assumes ongoing authorized enclave access, not an exposed plaintext model. As of 2022; original design. ^f1
- Default offloading probability is 80% for associative operators, with the top2 always retained inside the enclave (§§4.1/6). Integrity fingerprints combine a static basis with fresh coefficients, "default K=10" (§4.2, pp.729–730). Confidentiality and integrity rely on different mechanisms. As of 2022-07; original source. ^f2
- Evaluated models are MLP, AlexNet, DenseNet121, VGG19, ResNet152 and a "Transformer" (§6, p.731). Parameter counts and Transformer scale are not supplied in the passages read; this is not a billion-parameter LLM test. As of 2022-07; original source. ^f3
- The substitute attacker obtains synthetic query-label examples equal10% of the training-set size and trains on "one Nvidia 2080TI GPU" (§6.3, p.733). VGG substitution converges in150 epochs and Transformer in13. The authors compare attack accuracy with whole-model-enclave and partition baselines; exact graph values were not transcribed here. These are limited attack attempts, not a successful complete recovery budget. As of 2022-07; original source. ^f4

## Views

- Shen and colleagues claim near black-box protection while accelerating inference, reasoning that secret scalar morphing and hidden operators deny useful exposed parameters. Later public-parent structural attacks challenge this reasoning; see [[No Privacy Left Outside]] and [[Game of Arrows]]. ^v1

## Summary

SOTER automatically divides inference between a trusted CPU enclave and an untrusted GPU. Multiplicative weight morphing protects offloaded operators, while separate fingerprints check their computation. Its original security evidence uses substitute-model attacks with 10% synthetic query-labeled examples and random integrity perturbations.

Those tests do not cover the later public-backbone or noise-subspace attacks. In particular, defeating the static-basis integrity check enables tampering but does not itself recover hidden model weights. Keep the original13/150-epoch surrogate training and the later recovery results attached to their respective access assumptions.

## Key numbers

-80% offloading probability; top2 operators retained.
-10% query-labeled attack data;150 VGG /13 Transformer attack epochs on 2080Ti.

## Methods and limits

No independent reproduction or graph-value digitization. Public ancestor assumptions differ from later attacks; original random-perturbation integrity testing is not an adaptive attack.
