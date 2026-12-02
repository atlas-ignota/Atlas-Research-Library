---
type: topic
title: "Query-based model integrity and tamper detection"
areas: ["AI infrastructure security", "AI security and control"]
updated: 2026-11-06
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Query-based model integrity and tamper detection

**Scope.** Query-based checks for changed model behavior: classifier, graph-model and VLM fingerprints, trusted enrollment, query budgets and adaptive exposure. [[LLM fingerprinting, watermarking and lineage attribution]] covers LLM identity and ancestry; [[Remote attestation of AI inference]] covers execution binding.

**Read this first.** This organizes existing library source notes and attributed passages from their former topic homes. Primary sources and artifacts were not reopened or reproduced in this organizer pass; retain each record's edition, sample, trust and reading limits.

## Overview

- **A black-box verifier can depend on trusted white-box preparation.** RESF assumes reference generation and trusted storage/distribution; its API check does not remove these dependencies. [RESF f1](../sources/AI%20infrastructure%20security/2026-10-16/RESF%20-%20Regularized-Entropy-Sensitive%20Fingerprinting%20for%20Black-Box%20Tamper%20Detection.md) PublicCheck similarly retains a trusted server with the licensed model and sampled training data. [Wang et al. 2022 f1](../sources/AI%20infrastructure%20security/2026-11-06/PublicCheck%20-%20Trusted%20Enrollment%20and%20Bounded%20Query%20Recognition.md)

- **Exposure and held-out performance are separate endpoints.** IBSF detection falls to zero on exposed fingerprints, with a smaller stated decline on held-out samples. [IBSF 2024 f2-f3](../sources/AI%20infrastructure%20security/2026-11-05/IBSF%20-%20Adaptive%20Tamper%20Detection%20and%20Fingerprint%20Exposure%20Limits.md)

- **Selected attacks and verification queries determine reported detection.** Wu and colleagues filter attacks by accuracy damage and explicitly allow identified verification queries to be answered honestly. [Securing GNNs 2023 f1-f4](../sources/AI%20infrastructure%20security/2026-11-05/Securing%20GNNs%20in%20MLaaS%20-%20Adaptive%20Query%20Integrity%20Limits.md)

- **Query budget and calibration constrain intact-versus-tampered screening.** LVSF uses 100 API queries per decision and reports compression detection of 81-100%, with no adaptive-serving guarantee. [LVSF f1-f2](../sources/AI%20infrastructure%20security/2026-11-05/LVSF%20-%20Tamper%20Detection%20Costs%20and%20Enrollment%20Trust.md)

## Facts

### Trusted enrollment, modification sensitivity and finite coverage

- Wang and colleagues' PublicCheck retains a trusted server holding the licensed model and encrypted sampled training data. Its 1,000 repetitions concern augmentation/selection, rather than independent compromised models; restricted one-class enrollment gives 99.2% ± 0.3% detection with five queries and first reaches 100% at seven. Selected query-recognition tests, including bounded adaptive exposure, support sampled image-classifier checks rather than universal indistinguishability or every-response weight identity. [Wang et al. 2022 f1-f4](../sources/AI%20infrastructure%20security/2026-11-06/PublicCheck%20-%20Trusted%20Enrollment%20and%20Bounded%20Query%20Recognition.md)

- Hu and colleagues generate RESF fingerprints with weight/gradient access and assume a trusted third party stores and distributes fingerprints for API verification. A black-box verification interface therefore leaves substantial trusted preparation and reference-custody obligations. [Hu 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/RESF%20-%20Regularized-Entropy-Sensitive%20Fingerprinting%20for%20Black-Box%20Tamper%20Detection.md)

- LVSF's October 2026 four-VLM evaluation uses one fingerprint and 100 suspect-API queries per decision, with 100 decisions per table cell. Compression detection ranges 81-100%; zero intact rejections among 100 decisions has a one-sided 95% false-positive upper bound of about 2.95%. Trusted white-box enrollment, fingerprint secrecy and stable input/templates limit this response-based screen; adaptive serving and every-request binding remain unestablished. [LVSF 2026 f1-f2; v1](../sources/AI%20infrastructure%20security/2026-11-05/LVSF%20-%20Tamper%20Detection%20Costs%20and%20Enrollment%20Trust.md)

- Yin and colleagues’ classifier-integrity comparator rejects when any fragile trigger changes label. TinyImageNet parameter noise at standard deviation 0.0001 changes 22% of proposed-sample labels versus 5% for ICIP-2022. These changed-label fractions measure sensitivity to ordinary modification; adaptive backdoor evasion and attack-level detection rates were not tested. [Fragile watermarking 2023 f2-f3; Summary](../sources/AI%20infrastructure%20security/2026-11-05/Decision-based%20Fragile%20Watermarking%20-%20Sensitivity%20and%20Access%20Limits.md)

- As a derivative-model attribution comparator, Guan and colleagues' SAC queries a preidentified suspect and compares output correlations against reference/independent models. Label-only full-layer transfer has AUC 0.0 versus 1.0 with probabilities; this ranking result is not a measured 100% false-negative rate. The reported 4.45 seconds forms the fingerprint, rather than measuring complete detection latency. Behavioral similarity does not authenticate weights or discover hidden deployments. [SAC 2022 f1-f4](../sources/AI%20infrastructure%20security/2026-11-05/Sample%20Correlation%20Fingerprinting%20-%20Label-Only%20Transfer%20Failure%20and%20Detection%20Limits.md)

### Adaptive fingerprint exposure and query selection

- Bai and colleagues' IBSF repeats random-subset label checks 100 times for each of ten tampered classifiers per attack type: 1,000 tests rather than 1,000 models. Under adaptation, detection on 1,000 exposed tamper fingerprints declines to zero while held-out detection is described as declining approximately 10%, without specifying relative versus percentage-point meaning. Trusted enrollment/distribution, secrecy and the limited adaptive test remain part of this classifier result; no inspected false-positive estimate or frontier-LLM deployment is established. [IBSF 2024 f1-f3, v1](../sources/AI%20infrastructure%20security/2026-11-05/IBSF%20-%20Adaptive%20Tamper%20Detection%20and%20Fingerprint%20Exposure%20Limits.md)

- Wu and colleagues' GNN integrity evaluation filters 400 bit-flip attempts to attacks that reduce accuracy by more than 5%; detection rates use this valid-attack denominator. One-query Polblog/Mettack detection is 0.176. The authors explicitly allow an attacker identifying verification queries to answer those honestly and bypass verification; their Cora analysis reports about 20% of verification queries bypassed after honest responses on more than 2,500 nodes. Randomized candidate sampling is their mitigation, not an authentication guarantee. [Securing GNNs 2023 v1 f1-f4, v1](../sources/AI%20infrastructure%20security/2026-11-05/Securing%20GNNs%20in%20MLaaS%20-%20Adaptive%20Query%20Integrity%20Limits.md)

## Views

- Bai and colleagues argue diverse fingerprint sources preserve held-out detection under their tested adaptation, even when exposed fingerprints become bypassable. Wu and colleagues propose randomized candidate sampling to increase an identifying attacker's required honest responses. These are the methods' authors' finite-test interpretations. [IBSF v1](../sources/AI%20infrastructure%20security/2026-11-05/IBSF%20-%20Adaptive%20Tamper%20Detection%20and%20Fingerprint%20Exposure%20Limits.md); [Securing GNNs v1](../sources/AI%20infrastructure%20security/2026-11-05/Securing%20GNNs%20in%20MLaaS%20-%20Adaptive%20Query%20Integrity%20Limits.md)

## Contradictions

Exposed-fingerprint evasion and held-out detection concern different query populations; one does not erase the other. [IBSF f2](../sources/AI%20infrastructure%20security/2026-11-05/IBSF%20-%20Adaptive%20Tamper%20Detection%20and%20Fingerprint%20Exposure%20Limits.md)

## Key numbers

Query counts, test-versus-model denominators and selected-attack conditions remain beside their results in Facts.

## Open questions

## Gaps

- These source records do not establish complete adaptive-host coverage, every-request execution binding or a production false-positive distribution.

## Sources
- [Latent Visual Sensitive Fingerprinting for Black-Box Vision–Language Model Tamper Detection](../sources/AI%20infrastructure%20security/2026-11-05/LVSF%20-%20Tamper%20Detection%20Costs%20and%20Enrollment%20Trust.md) · tier 1 · paper · 2026
- [Decision-based iterative fragile watermarking for model integrity verification](../sources/AI%20infrastructure%20security/2026-11-05/Decision-based%20Fragile%20Watermarking%20-%20Sensitivity%20and%20Access%20Limits.md) · tier 1 · paper · 2023
- [Are You Stealing My Model? Sample Correlation for Fingerprinting Deep Neural Networks](../sources/AI%20infrastructure%20security/2026-11-05/Sample%20Correlation%20Fingerprinting%20-%20Label-Only%20Transfer%20Failure%20and%20Detection%20Limits.md) · tier 1 · paper · 2022

- [Intersecting-Boundary-Sensitive Fingerprinting for Tampering Detection of DNN Models](../sources/AI%20infrastructure%20security/2026-11-05/IBSF%20-%20Adaptive%20Tamper%20Detection%20and%20Fingerprint%20Exposure%20Limits.md) · tier 2 · paper · 2024
- [Securing Graph Neural Networks in MLaaS: A Comprehensive Realization of Query-based Integrity Verification](../sources/AI%20infrastructure%20security/2026-11-05/Securing%20GNNs%20in%20MLaaS%20-%20Adaptive%20Query%20Integrity%20Limits.md) · tier 2 · paper · 2023
- [RESF: Regularized-Entropy-Sensitive Fingerprinting for Black-Box Tamper Detection of Large Language Models](../sources/AI%20infrastructure%20security/2026-10-16/RESF%20-%20Regularized-Entropy-Sensitive%20Fingerprinting%20for%20Black-Box%20Tamper%20Detection.md) · tier 3 · paper · 2025
- [PublicCheck: Public Integrity Verification for Services of Run-time Deep Models](../sources/AI%20infrastructure%20security/2026-11-06/PublicCheck%20-%20Trusted%20Enrollment%20and%20Bounded%20Query%20Recognition.md) · tier 2 · paper · 2022
