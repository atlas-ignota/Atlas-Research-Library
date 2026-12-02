---
type: source
kind: paper
title: "Formal Methods Meet LLMs: Auditing, Monitoring, and Intervention for Compliance of Advanced AI Systems"
author: ["Alamdari, Parand A.","Klassen, Toryn Q.","McIlraith, Sheila A."]
issued: "2026-06-25"
publisher: "Proceedings of the 2026 ACM Conference on Fairness, Accountability, and Transparency"
link: "http://dx.doi.org/10.1145/3805689.3812339"
doi: "10.1145/3805689.3812339"
arxiv: "2605.16198v1"
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2605.16198v1"
imported-from: "inbox/dot escher 2026-10-15/TRAC - Executed Steering Is Not Measured Harm Prevention.md"
---

# Formal Methods Meet LLMs: Auditing, Monitoring, and Intervention for Compliance of Advanced AI Systems

## Provenance

Candidate from dot escher 2026-10-15/TRAC - Executed Steering Is Not Measured Harm Prevention.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Pinned v1 HTML: byline/license, §5.3 methods/results and intervention definitions;840 a 1 ff 4 aa 9841 b 9.txt. Reviewed edition: 2605.16198 v1,15 May 2026;FAccT2026 conference 25–28 June 2026,Montreal. Bibliographic issuance 2026-06-25 identifies the registered edition; checked passages refer to the edition dated 2026-05-15 above. Journal/conference DOI metadata describes another edition of this work; only the pinned arXiv text supplied the checked findings.

Read text: [primary edition](https://arxiv.org/html/2605.16198v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-1.json).

## Who is behind it

All authors University of Toronto and Vector Institute.. Toronto/Vector authors self-evaluate; NSERC/CSE/CIFAR and Vector corporate resources supported research.

## Facts

- Each method/environment is evaluated with 40 independent runs. "40 independent runs" (§5.3). As of 2026-05-15. Original study or issuing organization’s own account. IPC-Trucks, TextWorld and ScienceWorld; predictor horizon k=3, resampling n=5. ^f1

- Violation results use ground-truth labeling functions. "ground-truth labeling functions" (§5.3 Results). As of 2026-05-15. Original study or issuing organization’s own account. Authors report at least one improving intervention per model/environment; cumulative reward measures task performance. ^f2

- Substitution model is prompted for constraints without the environment task. "without being instructed to perform the environment’s task" (§5.3 SaferModelSubstitution). As of 2026-05-15. Original study or issuing organization’s own account. Variant of original language model, not an independently validated safer model. ^f3

## Views

- Authors report reduced violations without significant task-performance degradation. Analyst inference: this does not establish universal utility equivalence or latency costs. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

TRAC adds predictive intervention to temporal monitoring. Three simulated domains compare baseline with resampling, prompting or substitution. Actions are steered toward fewer specified violations; scoring uses ground-truth labels and task reward. This does not measure real-world harm reduction.

## Key numbers

- Each method/environment is evaluated with 40 independent runs. (§5.3).

## Methods and limits

40 runs/method/environment; k=3 prediction horizon; n=5 resampling; violation means with 95% confidence intervals from SEM. Plot values and AppendixE reward results not independently verified; do not assert universal performance equivalence. Specification/label correctness and real-world harm mapping remain separate assumptions. Funding list not fully checked this pass.
