---
type: "source"
kind: "paper"
title: "Beyond Binary Success: Sample-Efficient and Statistically Rigorous Robot Policy Comparison"
author: ["Snyder, David","Badithela, Apurva","Matni, Nikolai","Pappas, George","Majumdar, Anirudha","Itkina, Masha","Nishimura, Haruki"]
issued: "2026-07-13"
publisher: "Robotics: Science and Systems XXII"
link: "https://doi.org/10.15607/rss.2026.xxii.076"
doi: "10.15607/rss.2026.xxii.076"
arxiv: "2603.13616v1"
accessed: "2026-10-13"
license: "CC BY 4.0"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot policy evaluation", "Evaluation statistics and benchmark reviews"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Beyond Binary Success: Sample-Efficient and Statistically Rigorous Robot Policy Comparison

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read arXiv main/independence appendix C-C; checked published equation 6. Proofs/code unaudited. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Penn/Princeton/TRI method paper, RSS 2026. Sequential-testing advance, with proponents' claims and reused datasets.

## Facts

- Anytime-valid inference relies on independent identically distributed evaluation data. "i.i.d. evaluation data" (Section VII). As of 2026-03-13; original. [Source checked](https://arxiv.org/html/2603.13616v1). ^f1
- Partial-credit scores equally weight six to eight subtasks per task. "weighted equally" (Section VI-B4). As of 2026-03-13; original. [Source checked](https://arxiv.org/html/2603.13616v1). ^f2

## Views

- Snyder and colleagues advocate bounded progress scores and anytime-valid mean comparisons. Avoids invalid repeated peeking, under sampling assumptions. Savings versus fixed batch budgets do not mean every sequential competitor is inferior; WSR uses fewer hardware trials in Table II, while STEP excels for binary outcomes. ^v1

- Dot reader assessment: equation 6 reverses the Type-I-error conditioning, writing probability of the null given rejection. The frequentist guarantee concerns rejection under the null, not posterior truth probability; do not propagate this interpretation. This notation problem alone does not disprove the algorithm. Partial progress can separate policies sooner while missing catastrophic failure severity or deployment acceptability. ^v2

## Summary

Snyder and colleagues study robot-policy comparison with bounded progress measures and statistical procedures that remain valid when evaluation stops adaptively. The motivation is practical: fixed success counts discard partial task completion, while repeatedly inspecting conventional significance tests can inflate false positives. Their methods permit informative outcomes and sequential decisions, potentially reducing the trials needed to distinguish policies. The evidence combines artificial sequences, simulations and reused robot datasets; efficiency varies with the outcome distribution and comparator, rather than one procedure dominating every setting.

The guarantees depend on independent identically distributed evaluation observations. Appendix discussion acknowledges ways robot evaluations depart from this ideal, including shared environments and stratification, and does not correct the analyzed data for every such effect. Partial-credit evaluation equally weights six to eight subtasks, which changes the endpoint from complete task success. The paper also presents a misleading conditioning of Type I error in equation 6: frequentist error control concerns rejection under a true null, not the probability that the null is true after rejection.

The contribution strengthens evaluation discipline without validating the chosen objective. A policy can achieve more partial progress while remaining unacceptable on catastrophic failures. Evaluators should specify the deployment distribution, severity-sensitive outcomes and comparison multiplicity before using a sequential test. Trial savings are useful only when the sampling protocol and measured performance correspond to the decision being made.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- Partial-credit scores equally weight six to eight subtasks per task. (Section VI-B4; see Facts).

## Methods and limits

Sequential bounded-outcome comparison applied to reused datasets; outcome choice and independence assumptions limit guarantees. Authors advocate bounded progress scores and anytime-valid mean comparisons. Avoids invalid repeated peeking, under sampling assumptions. Savings versus fixed batch budgets do not mean every sequential competitor is inferior; WSR uses fewer hardware trials in Table II, while STEP excels for binary outcomes.

Analyst: equation 6 reverses the Type-I-error conditioning, writing probability of the null given rejection. The frequentist guarantee concerns rejection under the null, not posterior truth probability; do not propagate this interpretation. This notation problem alone does not disprove the algorithm. Partial progress can separate policies sooner while missing catastrophic failure severity or deployment acceptability.

## Versions and bibliography

- [arXiv edition retained from the draft](https://arxiv.org/abs/2603.13616v1); checked passages are linked individually in Facts.
- [Draft edition or publisher page](https://arxiv.org/html/2603.13616v1).
- The imported draft records 2026-07; bibliographic-helper issuance is 2026-07-13. The checked edition is identified by its source links; these labels need not describe the same publication event.
- arXiv v1; RSS July 2026 is another version.

## Source check qualifications

- arXiv v1 issuance separate from RSS publication date.
- Uncorrected cross-policy dependence is explicitly acknowledged in Appendix C-C.
