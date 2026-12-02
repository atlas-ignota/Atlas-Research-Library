---
type: source
kind: paper
title: "IMMACULATE: A Practical LLM Auditing Framework via Verifiable Computation"
author: ["Guo, Yanpei", "Qu, Wenjie", "Wu, Linyu", "Zhai, Shengfang", "Wang, Lionel Z.", "Xu, Ming", "Liu, Yue", "Yuan, Binhang", "Song, Dawn", "Zhang, Jiaheng"]
issued: 2026-02-26
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.22700"
original: https://arxiv.org/html/2602.22700v1
doi: 10.48550/arXiv.2602.22700
arxiv: "2602.22700"
version: v1
accessed: 2026-10-16
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas:
  - AI infrastructure security
topics: ["Remote attestation of AI inference"]
found-by: dot escher; codex-1
written-by: gpt-6 (Codex)
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# IMMACULATE: A Practical LLM Auditing Framework via Verifiable Computation

## Provenance

Imported from Escher’s 2026-10-16 draft. Selected primary passages checked by a delegated reader and reviewed by the parent; source interpretation is adapted from the draft within the reading limits below. Read v1 byline/license, protocol, evaluation setup and native HTML Tables 3/5; figure payloads and artifacts untested. Bibliographic helper failed (HTTP 503 from export.arxiv.org); identifier retained for a later metadata/retraction check.

Read source: [original](https://arxiv.org/html/2602.22700v1).

## Who is behind it

NUS-led researchers evaluate their framework, not independent deployment auditors.

## Facts

- The server "returns a commitment" to runtime logits with its response; afterward the auditor reveals its identity and asks for an audit proof (§5.4). Original proposed protocol as of 2026-02-26; checked prose supports logits commitment, not a separate assertion that the seed is committed. ^f1
- The evaluation subsamples "500 prompts per dataset" across GSM8K, TriviaQA and WebQuestions, totaling 1,500 queries; threshold setup uses 200 per dataset, or 600 total. Adjacent sentences describe calibration examples as both first and randomly sampled (§6.1). Original February 2026 experiment description; selection is internally inconsistent. ^f2
- Table 3 reports per-request detection of 1.3–10.3% for FP8 quantization across four models/three datasets and 42–99% for two dense-model substitutions. The false-positive claim below 10^-5 uses "extreme value theory" extrapolation (§6.3). Original February 2026 experiment and fitted tail model, not direct observation of that rare rate; native HTML cells checked. ^f3
- CPU-TEE audits are "hundreds of times slower" than GPU inference: Table 5 gives 400× for LLaMA3-70B/Qwen3-32B, 900× for Qwen3-30B-A3B and 800× for DeepSeek-V2-Lite. Throughput losses are 0.3%, 0.3%, 0.9% and 1.0%, respectively, assuming an audited fraction below 10^-5 (§6.5). Original February 2026 benchmark; native HTML cells checked. ^f4

## Views

- Guo and colleagues favor selective, economical inference auditing, reasoning from committed logits and rare verification; the scheme seeks approximate execution fidelity rather than unrestricted bitwise identity. ^v1

## Summary

IMMACULATE combines a response-time commitment with later challenge-based verification. It aligns discrete inference choices so an auditor can compare approximate full-precision execution despite numerical differences. The checked evaluation distinguishes subtle quantization from larger dense-model substitutions and fits an extreme-value tail to estimate rare false positives. Its prototype uses a CPU TEE, and individual audits are much more expensive than GPU inference. Low amortized overhead therefore relies on a very small audited fraction. The benchmark is useful evidence about this tradeoff, but it does not demonstrate production deployment, arbitrary adversary detection or directly observed one-in-one-hundred-thousand false-positive performance.

## Key numbers

The checked quantities, denominators and locations are given in Facts; they are source reports, not independent replications.

## Methods and limits

Own prototype, not independent deployed auditing. Honest auditor, indistinguishable audit requests and an economically bounded adversary are assumptions. Calibration selection is described inconsistently. CPU-TEE implementation matters despite modular support for alternative verifiable computation; no arbitrary audit-rate cost claim.
