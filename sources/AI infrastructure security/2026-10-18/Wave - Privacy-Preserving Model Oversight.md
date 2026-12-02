---
type: "source"
kind: "paper"
title: "Wave: Leveraging Architecture Observation for Privacy-Preserving Model Oversight"
author: ["Xu, Haoxuan","Gong, Chen","Liu, Beijie","Zheng, Haizhong","Chen, Beidi","Li, Mengyuan"]
issued: 2026-03-22
publisher: "Proceedings of the 31st ACM International Conference on Architectural Support for Programming Languages and Operating Systems, Volume 2"
link: "https://doi.org/10.1145/3779212.3790247"
doi: "10.1145/3779212.3790247"
accessed: 2026-10-18
license: "CC BY-NC-ND 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Wave: Leveraging Architecture Observation for Privacy-Preserving Model Oversight

**Provenance.** Read the author-hosted published PDF's introduction, threat model, evaluation and limits (§§1, 3, 6–7), and checked the artifact README. Publisher download returned 403; author copy succeeded. DOI metadata verified with bib; stripped Crossref's presentational scp/XML tags and newline from the title. The PDF citation calls it 30 th whereas bib says 31 st; publisher field follows bib. Wave - Privacy-Preserving Model Oversight - Full text.

**Who is behind it.** USC and Carnegie Mellon systems/security researchers, testing their own prototype. Their assertion that counters reveal no query content is a design claim, not a formal differential-privacy guarantee or an independent privacy audit.

## Facts

- The model is restricted to one GPU: "Distributed inference is not considered" (§3). vLLM/SGLang optimizations, dense-model quantization/fusion variants and advanced multi-tenancy are outside the evaluated scope (§§3, 7.2). March 2026; original explicit assumptions. ^f1
- The verifier assumes "Trusted Hardware Counters" tied authentically to a run (§3). It may run in a TEE so only the decision leaves, but the required attested channel is a system extension, not demonstrated deployment (§7.2). Same date; original prototype boundary. ^f2
- Lower-bound tests report "No false positives" observed, with false-negative-test success of 72.7% on 4090 and 93.2% on 5080/H 100 across 44 test cases (§6.2.1, prose following Table 7). These are controlled ±25% model-size-promise tests using customized architecture templates, not real rogue deployment labels. Same date; original experiment. ^f3
- The authors report that even the best H 100 PMC collection incurs overhead that "exceeds 1196%" (§7.1, printed p 2222). The text expressly calls it a prototype rather than an end-to-end deployable system (§7.2). Same date; original measurement and readiness limit. ^f4

## Views

- Xu and colleagues propose content-agnostic GPU observations plus SMT consistency checks as a way to reveal model-size substitution without reading prompts, weights or code (§§1, 4–5). Low-overhead authenticated collection needs hardware/firmware support; this is a direction rather than an achieved production property. ^v1

## Summary

Wave infers model architecture from GPU arithmetic and memory events, then checks consistency with a claimed configuration. Its experiments use GPT-2, LLaMA and Qwen templates with customized parameters rather than trained weights, over 25M–10 B parameters on 4090, 5080 andH 100 (§6). It tests model-size promises and limited kernel-splitting attacks. It does not infer malicious intent, discover unknown off-system deployments or coordinate across clouds.

The important privacy boundary is local hardware-derived evidence: prompts and weights need not be exposed, and a trusted verifier could release only a result. The present prototype lacks both trustworthy tenant-accessible telemetry and tolerable collection cost. Performance counters can themselves reveal structure; absence of direct content inspection is narrower than proof of no information leakage.

## Key numbers

- Lower-bound success 72.7%/93.2%/93.2%, 44 cases (§6.2.1; f3); no observed false positives in that experiment.
- Best reported full-metric collection overhead exceeds 1196% (§7.1; f4), not low-overhead production monitoring.

## Methods and limits

Builder-run proof of concept, authenticated counters assumed; single-GPU dense decoding and restricted attacks. No field detection, cross-institution pilot, confirmed-case rate or general false-match estimate. Narrative figures were read directly; flattened appendix tables were not used as independent numerical evidence.
