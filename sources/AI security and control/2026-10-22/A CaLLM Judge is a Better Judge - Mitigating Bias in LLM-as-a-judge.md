---
type: source
kind: paper
title: "A CaLLM Judge is a Better Judge: Mitigating Bias in LLM-as-a-judge"
author: ["Barbera, Cesare", "Stradiotti, Luca", "Cascioli, Lorenzo", "Perini, Lorenzo", "Tax, Niek", "Haimovich, Daniel", "Davis, Jesse", "Passerini, Andrea", "Pugnana, Andrea"]
issued: 2026-10-13
publisher: "arXiv"
arxiv: "2610.18108"
link: "http://arxiv.org/abs/2610.18108"
version: "v1"
accessed: 2026-10-22
tier: 2
areas: ["AI security and control"]
topics: ["Validation and calibration of automated judges"]
found-by: "codex-1 (imported escher dot)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-origin: "dot escher 2026-10-22/A CaLLM Judge is a Better Judge - Mitigating Bias in LLM-as-a-judge.md"
---

# A CaLLM Judge is a Better Judge

## Provenance
Imported Escher draft. Reader checked original [v1 HTML](https://arxiv.org/html/2610.18108v1), theory qualifications and results; importer reviewed the original result passages. The bibliography helper verified identity and retraction status. Table 2 cells were checked against HTML row/column identities.

## Who is behind it
Pisa, Trento, KU Leuven and Meta researchers evaluate their own mitigation using a Meta judge and embeddings, with Qwen ablations. No independent replication was established.

## Facts
- As reported October 2026; original five-benchmark evaluation: relative median calibration-error reductions versus the uncalibrated judge are approximately 64% for position, 60% for verbosity and 46% for family. The source calls these a "median reduction" (§4.2), not percentage-point accuracy gains. ^f1
- As reported October 2026; original comparison: average accuracy improves approximately 4.6 percentage points; RewardBench accuracy changes .86 ± .01 to .93 ± .01, with standard errors. CaLLM achieves the "highest accuracy on four out of five datasets" (§4.2; Table 2, RWB accuracy column). Comparisons sharing a prompt remain together in fivefold cross-validation (§4.1). ^f2

## Views
- The authors argue that post-hoc multicalibration can correct multiple systematic biases together. Their guarantees require residual error structure to be recoverable from the supplied representation; improved accuracy depends on changed-decision confidence margins exceeding remaining calibration error (§3; §6). No numerical confidence in deployment assurance is supplied. ^v1

## Summary
CaLLM learns corrections to judge confidence scores using labeled comparisons and their representations. Its evaluation reports lower measured position, verbosity and family errors alongside better preference-label prediction. The figures concern calibration and agreement with benchmark preferences. They do not establish factual verification or reliable task execution. The theory explains when representation-based calibration can reach relevant groups and when correcting scores changes decisions beneficially.

## Key numbers
- Approximately 64%/60%/46% relative median error reductions and 4.6 percentage-point average accuracy gain (§4.2; f1–f2).

## Methods and limits
- Fivefold evaluation grouped by prompt; finite samples weaken rare-group guarantees. A lack of detected miscalibration is not proof that all bias is absent. Selected theory, methods and results were read; proofs, code and complete appendices were not verified.
