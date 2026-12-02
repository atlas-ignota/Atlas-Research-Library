---
type: "source"
kind: "paper"
title: "Are You Getting What You Pay For? Auditing Model Substitution in LLM APIs"
author: ["Cai, Will","Shi, Tianneng","Zhao, Xuandong","Song, Dawn"]
issued: 2025-04-07
publisher: "arXiv"
link: "https://arxiv.org/abs/2504.04715v2"
doi: "10.48550/arXiv.2504.04715"
arxiv: "2504.04715"
original: "https://arxiv.org/html/2504.04715v2"
accessed: 2026-10-16
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Remote attestation of AI inference"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Are You Getting What You Pay For? Auditing Model Substitution in LLM APIs

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://arxiv.org/html/2504.04715v2. Read arXiv v2 dated 2025-09-29; issued is the helper-verified initial submission date. The below-five-percent observation concerns agreement across provider APIs.

## Who is behind it
Berkeley researchers evaluate auditing methods and advocate TEEs; not independent certification.

## Facts

- Authors train original-vs-quantized classifiers using UltraChat temperature0.6 with 1kvalidation; Table 2 accuracies48.70–51.65%. Exact wording: "10k samples per variant" (§ 4.1.1, Attack:Quantization substitution; Table 2). As of 2025-09-29, arXiv v2; Original source’s study, design or operational account; not independently replicated. ^f1
- With50UltraChat prompts and greedy decoding, API-provider agreement was reported below5%, measured first20/100-token exact match. Exact wording: "agreement across provider APIs" (§ 4.1.5, Analysis). As of 2025-09-29, arXiv v2; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Authors favor TEEs (§§ 4.3–5). Analyst: latency/throughput benchmarks do not validate security guarantees; consistent hashes need a trusted identity binding. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
The study considers how a customer could distinguish a promised model from substituted or modified serving behavior using API outputs, then discusses attested execution. Its experiments explore several behavioral auditing approaches under controlled reference conditions. The retained observations concern the difficulty of making identity claims from output agreement and the meaning of consistency checks for a proprietary model. They do not establish provider fraud. Differences in sampling and serving backends can confound model attribution, while near-chance classification is narrower than distributional equality or impossibility. Those additional concerns in the draft were not independently checked and are excluded from this note’s findings. Trusted execution is the authors' proposed assurance route; their discussion does not itself supply an independently validated binding between an advertised model name, its weights and every production execution.

## Key numbers

- 10,000 training samples per variant and 1,000 validation samples (§ 4.1.1); 50 UltraChat prompts in the provider-agreement comparison (§ 4.1.5). The classifier range is reported for this setup, not an identity-certification rate.

## Methods and limits
Behavioral differences may reflect serving backends as well as model substitution. Near-chance classification does not prove distributional equality, universal impossibility or fraud. The draft’s additional concerns about mixture probabilities and threshold rules were not independently audited and are not adopted as findings here. No deployed security test or independent code replication was performed.
