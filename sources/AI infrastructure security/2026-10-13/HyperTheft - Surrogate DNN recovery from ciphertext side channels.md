---
type: source
kind: paper
title: "HyperTheft: Thieving Model Weights from TEE-Shielded Neural Networks via Ciphertext Side Channels"
author: ["Yuan, Yuanyuan", "Liu, Zhibo", "Deng, Sen", "Chen, Yanzuo", "Wang, Shuai", "Zhang, Yinqian", "Su, Zhendong"]
issued: 2024-12-02
publisher: "Proceedings of the 2024 on ACM SIGSAC Conference on Computer and Communications Security"
link: "http://dx.doi.org/10.1145/3658644.3690317"
doi: "10.1145/3658644.3690317"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights","Hardware attacks on model custody and confidential computing"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
csl-type: proceedings-article
oa-url: "https://dl.acm.org/doi/pdf/10.1145/3658644.3690317"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# HyperTheft: Thieving Model Weights from TEE-Shielded Neural Networks via Ciphertext Side Channels

**Provenance.** Delegated reader examined author-hosted extended paper, including §7 simulation caveat; writer opened original PDF. [Read edition](https://yuanyuan-yuan.github.io/files/ccs24-HyperTheft-full.pdf); bib unavailable.

**Who is behind it.** HKUST, SUSTech and ETH Zurich academics; controlled research, not a victim account.

## Facts

- Generated weights are "functionality-equivalent to the victim DNN" (Abstract, PDF p.1). As of 2024 publication; original surrogate-generation result, not bit-identical originals. ^f1
- Full moderate-model tests use "using Intel Pin" (§7, PDF p.10) to simulate SEV-Step: kernel 5.14 was incompatible with required SEV-SNP firmware 1.55. Actual CipherLeak covers protected transformer slices. Original 2024 methods. ^f2

## Views

- Authors argue ciphertext traces can support useful weight reconstruction without victim queries or architecture knowledge; hardware/trace assumptions constrain deployment. ^v1

## Summary

HyperTheft trains a surrogate-generation approach using ciphertext-collision traces. It seeks useful functional reconstruction rather than exact recovery of a stored checkpoint.

**Library inference.** A paper's title should not decide its place in an attack ledger. Record whether the recovered artifact is an exact parameter tensor, a symmetry-equivalent component, a generated surrogate or a behavioral imitation. Then ask whether that artifact crosses the relevant capability or confidentiality boundary. Partial reconstruction may be valuable to an attacker without being enough to deploy the original model.

The trace-collection limitation is equally important. A simulated observer can validate later reconstruction logic while leaving the physical or firmware-dependent acquisition problem partly unresolved. Demonstrating a slice on real hardware is useful corroboration, but it does not make every larger simulated experiment an end-to-end hardware result. The conditional update here is that observable encrypted execution can reveal useful model information. A full frontier-model feasibility claim would require a viable observer on the protected deployment, complete trace acquisition, scaling and an independently evaluated reconstructed-model endpoint. None should be inferred merely from a benchmark accuracy or from the presence of a TEE.

## Key numbers

- Kernel 5.14 versus SEV-SNP firmware 1.55 prevented full-model hardware tracing (§7; ^f2); no aggregate accuracy statistic retained.

## Methods and limits

Controlled models; simulated full traces and actual protected slices differ (^f2). No complete frontier LLM or developer/cloud incident.
