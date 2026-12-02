---
type: topic
title: "Confidential execution and data access for AI audits"
areas: ["AI infrastructure security", "AI security and control"]
updated: 2026-11-05
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Confidential execution and data access for AI audits

**Scope.** Confidential AI-audit execution, trusted attestation, continuity to serving, overhead and owner-controlled data/query access. [[Third-party evaluation and audit of frontier AI]] covers institutional independence and assurance levels; [[External access to frontier AI models and usage data]] covers broader government and academic access.

**Read this first.** This organizes existing library source notes and attributed passages from their former topic homes. Primary sources and artifacts were not reopened or reproduced in this organizer pass; retain each record's edition, sample, trust and reading limits.

## Overview

- **Remote analysis can retain substantial owner control.** The LinkedIn/Dailymotion pilot withheld raw production data and left query approval and finding validation with owners. [Recommender audit 2024 f3-f5](../sources/AI%20infrastructure%20security/2026-11-05/AI%20Transparency%20in%20Practice%20-%20Deployed%20Access%20and%20Owner%20Control.md)

- **Encrypted execution does not eliminate trust in the host.** Google's double-blind pilot retained uninspectable inference code and Google-managed attestation, without published scores or measured pilot overhead. [Double-blind pilot f1-f6](../sources/AI%20policy%20and%20governance/2026-10-12/Double%20Blind%20Evals%20-%20Resolving%20the%20Dual%20Confidentiality%20Dilemma%20in%20AI%20Safety%20Auditing.md)

- **Binding evaluation to serving needs explicit implementation checks.** The Nitro prototype has a specified model/benchmark configuration and omits replay prevention and key rotation from its presentation. [Attestable Audits f1-f3](../sources/AI%20infrastructure%20security/2026-10-14/Attestable%20Audits%20Verifiable%20AI%20Safety%20Benchmarks%20Using%20Trusted%20Execution%20Environments.md)

- **Instrumented auditing overhead can exceed stock confidential inference.** Tlaie Boria reports 33-38% versus 5-7%, with disabled CUDA Graphs implicated; the cost result does not establish security assurance. [Tlaie Boria f2](../sources/AI%20infrastructure%20security/2026-10-15/Confidential%20computing%20can%20enable%20better%20frontier%20AI%20auditing.md)

## Facts

### Enclave execution and continuity to serving

| Proposition | Evidence and status |
|---|---|
| The double-blind pilot demonstrates a workflow while retaining trust in Google. | Gemini 2.5 Flash Lite ran on a confidential H100 on Google Cloud; AVERI scored encrypted outputs and a separate Singapore prompt set was tested. No scores, sample sizes or measured overhead are published. Inference code was not fully inspectable/allowlisted, builds were not independently reproducible, and Google signs/verifies attestation. [Double-blind pilot f1/f2/f3/f4/f5](../sources/AI%20policy%20and%20governance/2026-10-12/Double%20Blind%20Evals%20-%20Resolving%20the%20Dual%20Confidentiality%20Dilemma%20in%20AI%20Safety%20Auditing.md) |
| Hardware-overhead claims do not measure legal and coordination overhead. | The double-blind report cites NVIDIA for “less than 5%”; the pilot did not measure it and identifies procedural coordination as the bottleneck. [Double-blind pilot f6](../sources/AI%20policy%20and%20governance/2026-10-12/Double%20Blind%20Evals%20-%20Resolving%20the%20Dual%20Confidentiality%20Dilemma%20in%20AI%20Safety%20Auditing.md) |
| A separate prototype binds benchmark execution and later serving, with an expensive comparator and omitted freshness mechanisms. | AWS Nitro uses a 4-bit Llama-3.1-8B-Instruct and 500 prompts per benchmark. Table 2 reports $5.80 versus $0.12 per 100,000 tokens: about 48.3× enclave/GPU, distinct from about 21.7× non-enclave CPU/GPU. Different precision, decoding-only timing and omitted setup limit procurement inference. [Attestable Audits f1/f2/f3](../sources/AI%20infrastructure%20security/2026-10-14/Attestable%20Audits%20Verifiable%20AI%20Safety%20Benchmarks%20Using%20Trusted%20Execution%20Environments.md) |

- Tlaie Boria reports 33–38% instrumented confidential-auditing overhead versus 5–7% for stock inference, attributing most additional cost to disabled CUDA Graphs; access cost does not establish security assurance. [Tlaie Boria 2026 f2](../sources/AI%20infrastructure%20security/2026-10-15/Confidential%20computing%20can%20enable%20better%20frontier%20AI%20auditing.md)

### Owner-controlled data access

- Chen, Bandy, Buckley and Bhatia describe a recommender-audit pilot using approximately 70 million LinkedIn feed-session rows and ten million Dailymotion video records. Owners approved queries and validated findings; auditors never saw raw production data. Differential privacy was not required by every owner. This participating-auditor account establishes a constrained access workflow, without hostile-host testing or a demonstrated enclave hiding regulator code. The authors recommend realistic mock data and contextual interaction with owners. [Recommender audit 2024 f1-f5, v1](../sources/AI%20infrastructure%20security/2026-11-05/AI%20Transparency%20in%20Practice%20-%20Deployed%20Access%20and%20Owner%20Control.md)

## Views

- Chen, Bandy, Buckley and Bhatia recommend contextual interaction and realistic mock data for interpretable audits. Hiding regulator code in an enclave is proposed future work in that pilot, rather than a completed demonstration. [Recommender audit 2024 v1](../sources/AI%20infrastructure%20security/2026-11-05/AI%20Transparency%20in%20Practice%20-%20Deployed%20Access%20and%20Owner%20Control.md)

## Contradictions

- Google's blog describes mutual secrecy more categorically than the technical report's trust qualifications; the report also uses AIRR 1.0 and AIRR 1.4 in different places. These are edition/claim discrepancies retained from the existing source record. [Double-blind pilot v4/f3/f4/f7](../sources/AI%20policy%20and%20governance/2026-10-12/Double%20Blind%20Evals%20-%20Resolving%20the%20Dual%20Confidentiality%20Dilemma%20in%20AI%20Safety%20Auditing.md)

## Key numbers

Dataset records, benchmark sample sizes and configuration-specific overhead remain beside their findings in Facts; they are not audit-success denominators.

## Open questions

## Gaps

- No reviewed pilot jointly establishes hostile-host resistance, complete data capture, independent reproducibility and unrestricted release of findings. Matched-precision throughput, replay/key rotation and evidence continuity across model updates remain open.

## Sources
- [Double Blind Evals: Resolving the Dual Confidentiality Dilemma in AI Safety Auditing](../sources/AI%20policy%20and%20governance/2026-10-12/Double%20Blind%20Evals%20-%20Resolving%20the%20Dual%20Confidentiality%20Dilemma%20in%20AI%20Safety%20Auditing.md) · tier 1 · report

- [AI Transparency in practice: What was learnt from third-party audit of recommender systems at LinkedIn and Dailymotion.](../sources/AI%20infrastructure%20security/2026-11-05/AI%20Transparency%20in%20Practice%20-%20Deployed%20Access%20and%20Owner%20Control.md) · tier 2 · report · 2024
- [Attestable Audits: Verifiable AI Safety Benchmarks Using Trusted Execution Environments](../sources/AI%20infrastructure%20security/2026-10-14/Attestable%20Audits%20Verifiable%20AI%20Safety%20Benchmarks%20Using%20Trusted%20Execution%20Environments.md) · tier 2 · paper · 2025
- [Confidential computing can enable better frontier AI auditing](../sources/AI%20infrastructure%20security/2026-10-15/Confidential%20computing%20can%20enable%20better%20frontier%20AI%20auditing.md) · tier 3 · article · 2026