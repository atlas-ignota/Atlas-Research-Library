---
type: "source"
kind: "paper"
title: "BiShield-TEE: On the (In-)Security of Unilateral Weight Obfuscation in On-Device TEE-Shielded LLM Partition"
author: ["Wang, Zhiyuan","Zhou, Yuezhi","Zhang, Ziqi","Zhang, Zhu","Tan, Zhixing","Deng, Yongheng"]
issued: "2026-10-15"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.21565"
arxiv: "2610.21565"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by-nc-sa/4.0/"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# BiShield-TEE: On the (In-)Security of Unilateral Weight Obfuscation in On-Device TEE-Shielded LLM Partition

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/BiShield-TEE - Measured Protection and Confidentiality Limits.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: 2610.21565v2 [cs.CR], displayed October 16, 2026.

**Who is behind it.** Tsinghua University, Zhongguancun Laboratory and University of Illinois Urbana-Champaign researchers assess their own defense. Byline affiliations/emails in HTML have odd alignment; do not infer author identity from email positioning.

## Facts

- Mean speedups are 1.70 times GroupCover and 1.46 times ArrowCloak, rather than unprotected inference. Exact excerpt: "speedups over GroupCover and ArrowCloak" (§6.4 Real-Device Performance, prose immediately preceding Table6). As of 2026-10-16. Original source's own reported result or documented design; not independently replicated here. Alignment check: Values 1.70 and1.46 explicitly repeated in prose; not reconstructed from flattened table. ^f1
- Latency experiment averages 10 complete forward passes after warmup, rather than autoregressive generation timing. Exact excerpt: "10 complete forward passes after warm-up" (Appendix E.3 Real-Device Latency Benchmark). As of 2026-10-16. Original source's own reported result or documented design; not independently replicated here. ^f2
- Real-device validation is limited to Intel SGX; no quantized inference or TEE side-channel evaluation. Exact excerpt: "Our real-device evaluation is limited to Intel SGX." (§7 Discussion / Limitations). As of 2026-10-16. Original source's own reported result or documented design; not independently replicated here. ^f3

## Views

- The BiShield-TEE authors claim protection and efficiency within their stated partitioning threat model. They explicitly limit real-device validation to Intel SGX and leave other platforms and side channels outside the demonstrated scope. ^v1

## Summary

The paper evaluates a proposed defense for partitioned LLM execution involving a trusted environment and externally processed components. Its performance comparisons use other protection systems as baselines, not unrestricted inference. The latency methodology averages complete forward passes rather than token-generation latency. Those distinctions constrain the meaning of reported speedups. The authors also describe explicit platform and threat-model limits; preserved utility on selected tasks does not establish universal weight confidentiality. This import checked the real-device performance prose, measurement description and limitations, while leaving some task-result table details unverified. No recovery procedure, attack implementation or artifact was reproduced. The source provides bounded evidence about the authors’ own protection approach and illustrates why experimental baseline, timing unit and trusted-boundary assumptions must travel with the result.

## Key numbers

- Mean speedups are 1.70 times GroupCover and 1.46 times ArrowCloak, rather than unprotected inference. (see [[#^f1]]).
- Latency experiment averages 10 complete forward passes after warmup, rather than autoregressive generation timing. (see [[#^f2]]).

## Methods and limits

Read byline, abstract, §6.4, §7 limitations, Appendix E.3 and relevant extracted table fragments. No attack/recovery procedures copied, artifact review or replication.

## Source and versions

- https://arxiv.org/html/2610.21565v2
