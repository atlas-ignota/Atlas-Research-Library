---
type: "source"
kind: "paper"
title: "Explanations are a Means to an End: Decision Theoretic Explanation Evaluation"
author: ["Guo, Ziyang", "Ustun, Berk", "Hullman, Jessica"]
issued: 2025-06-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2506.22740"
arxiv: "2506.22740"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Measuring human-AI complementarity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Explanations are a Means to an End: Decision Theoretic Explanation Evaluation

## Provenance
Imported from `inbox/dot 2026-10-12/Decision-Theoretic Explanation Evaluation - Potential Versus Realized Value.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Primary arXiv v3 abstract, §§2–3, definitions/decomposition; author/date header.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read v3 main text, selected Appendix C estimation/limitations and Appendix F demonstration methods. Proofs, OSF code and all supplementary derivations not audited. CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. This note summarizes and adds interpretation to https://arxiv.org/html/2506.22740v3.

Academic decision-theory/HCI work, emphasizing task-grounded utility over generic interpretability scores. Its introduction calls Vaccaro's synthesis “370 studies”; the original has 370 effect sizes from 106 experiments in 74 papers. Do not propagate the inflated study count. This does not alter the framework's formal claims.

- Bibliographic/edition checks: Keep arxiv 2506.22740v3 and issued 2026-02-22 for version read; author header matches.

## Facts
- Three estimands distinguish idealized information value, value beyond existing human decisions, and the actual effect of giving people explanations (Abstract: three distinct estimands). An informative explanation need not be behaviorally helpful. Exact excerpt checked: "three distinct estimands" (Abstract, HTML lines 71–73). [Read source](https://arxiv.org/html/2506.22740v3). Source edition dated 2026-02-22; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- The total theoretical value is not explanation specific (§3): it measures decision-relevant information available in the task, rather than the benefit of one interface. Specific explanations can be compared by their independent and contextual components. Exact excerpt checked: "not explanation specific" (§3, Definition 3, HTML line 212; decomposition lines 224–232). [Read source](https://arxiv.org/html/2506.22740v3). Source edition dated 2026-02-22; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Guo and colleagues advocate evaluating explanations by the decisions they support. Strong conceptual framework for separating potential, complementarity, and realized treatment effects; preliminary empirical demonstrations. Estimated/coarsened information models and chosen utilities are substantive assumptions, not observed universal ceilings. Model selection uses evaluation performance, so an independently untouched validation set would strengthen claims of out-of-sample reliability.

Retrospective deception/sentiment studies and simulated audits illustrate use; they do not establish broad real-world safety gains. A deployment decision still needs actual users, representative error costs, and evidence about delayed or missing feedback. ^v1

## Summary
Explanation evaluation should distinguish potential information value from incremental value to a person and the realized effect of displaying it. These estimands require different evidence.

Three estimands distinguish idealized information value, value beyond existing human decisions, and the actual effect of giving people explanations (Abstract: three distinct estimands). An informative explanation need not be behaviorally helpful. The total theoretical value is not explanation specific (§3): it measures decision-relevant information available in the task, rather than the benefit of one interface. Specific explanations can be compared by their independent and contextual components.

Guo and colleagues advocate evaluating explanations by the decisions they support. Strong conceptual framework for separating potential, complementarity, and realized treatment effects; preliminary empirical demonstrations. Estimated/coarsened information models and chosen utilities are substantive assumptions, not observed universal ceilings. Model selection uses evaluation performance, so an independently untouched validation set would strengthen claims of out-of-sample reliability.

Retrospective deception/sentiment studies and simulated audits illustrate use; they do not establish broad real-world safety gains. A deployment decision still needs actual users, representative error costs, and evidence about delayed or missing feedback.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records.

## Key numbers
- The total theoretical value is not explanation specific (§3): it measures decision-relevant information available in the task, rather than the benefit of one interface. Specific explanations can be compared by their independent and contextual components. (Checked fact f2.)

## Methods and limits
- Importer reading: Primary arXiv v3 abstract, §§2–3, definitions/decomposition; author/date header.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** The redundancy proposition assumes the explanation is generated from already available features/prediction (§3: generated by a function). It concerns an ideal information-processing agent; it does not prove explanations cannot help bounded humans. ^f3
- **Dot draft; not sampled in this import.** The practical bound depends on representations. Appendix C explicitly warns that with coarsened benchmark inputs but original human-facing signals, the benchmark is no longer necessarily an upper bound. Unknown private human information is another qualification (§3.1). ^f4
- **Dot draft; not sampled in this import.** The audit demonstration uses Qwen3-14B to simulate human decisions (§5.2), including generating feature descriptions and judging training bias (Appendix F.4). These are not measured human audit improvements. ^f5
- **Dot draft; not sampled in this import.** The deception reanalysis regenerates explanations because the original dataset lacks those displayed to participants (F.2: does not provide the specific explanations). Its correspondence to actual treatment inputs is approximate. ^f6

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2506.22740) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

