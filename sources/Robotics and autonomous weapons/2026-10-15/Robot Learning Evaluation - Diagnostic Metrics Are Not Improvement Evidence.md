---
type: source
kind: paper
title: "Robot Learning as an Empirical Science: Best Practices for Policy Evaluation"
author: ["Kress-Gazit, Hadas","Hashimoto, Kunimatsu","Kuppuswamy, Naveen","Shah, Paarth","Horgan, Phoebe","Richardson, Gordon","Feng, Siyuan","Burchfiel, Benjamin"]
issued: "2024-09-14"
publisher: "arXiv"
link: "http://arxiv.org/abs/2409.09491"
doi: "10.48550/arXiv.2409.09491"
arxiv: "2409.09491"
license: "CC BY 4.0"
accessed: 2026-10-15
tier: 2
areas: ["Robotics and autonomous weapons","AI security and control"]
topics: ["Robot policy evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2409.09491v2"
imported-from: "inbox/dot escher 2026-10-15/Robot Learning Evaluation - Diagnostic Metrics Are Not Improvement Evidence.md"
---

# Robot Learning as an Empirical Science: Best Practices for Policy Evaluation

## Provenance

Candidate from dot escher 2026-10-15/Robot Learning Evaluation - Diagnostic Metrics Are Not Improvement Evidence.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 2 quoted factual claims checked in primary text. Reading scope: Primary v2 byline, §2.2 Example 2, experimental-process advice, §§6.4.1–6.4.2 and registry history. Reviewed edition: 2409.09491 v2 (2024-09-20).

Read text: [primary edition](https://arxiv.org/html/2409.09491v2). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-3.json).

## Who is behind it

Cornell and Toyota Research Institute robot-learning researchers evaluating their policies and practices.

## Facts

- After lab reorganization, policy A scores 0/8 on matched initial-condition categories versus 13/20 previously; the authors call this suspected distribution shift. "suspected distribution shift" (§2.2, Example 2; text line 205). As of 2024-09-20. Original study or issuing organization’s own account. An illustrative before/after result, not causal isolation of the reorganization effect. ^f1

- Energy-bar task success is 13/20 for A and 14/20 for B, while performance comparisons include successful runs only. "contains only the successful runs" (§6.4.2; text lines 488–492). As of 2024-09-20. Original study or issuing organization’s own account. Conditional trajectory metrics must not be interpreted as unconditional policy quality. The authors say these success counts do not establish one policy’s superiority. ^f2

## Views

- Kress-Gazit and colleagues recommend blinded interleaving, explicit initial conditions and success criteria, complementary metrics, statistical analysis and failure narratives. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

The paper argues that robot evaluation should explain conditions, criteria, uncertainty and failure modes alongside success rates. Its case studies show how shifts in conditions and conditioning on success can obscure behavior. These are diagnostic examples rather than an experiment proving that adopting the recommendations improves learning or deployment safety.

## Key numbers

- After lab reorganization, policy A scores 0/8 on matched initial-condition categories versus 13/20 previously; the authors call this suspected distribution shift. (§2.2, Example 2; text line 205).
- Energy-bar task success is 13/20 for A and 14/20 for B, while performance comparisons include successful runs only. (§6.4.2; text lines 488–492).

## Methods and limits

Physical manipulation policy comparisons; energy-bar task uses blinded interleaving and an evaluator uninvolved in training, with ten initial conditions repeated twice per policy (§6.4.1). Energy-bar success explicitly does not count collisions as failures. Black-box case studies and successful-run-only trajectory summaries limit safety conclusions.
