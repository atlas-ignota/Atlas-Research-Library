---
type: source
kind: paper
title: "EvalResearchBench: Can AI Agents Design Their Own Evaluations?"
author: ["Zhang, Yaolun","Xu, Tianyi","Zhao, Yujie","Zhao, Jishen","Wu, Qingyun","Wang, Huazheng"]
issued: 2026-10-03
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.04184"
arxiv: "2610.04184"
accessed: 2026-10-14
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Evaluation statistics and benchmark reviews","Validity of AI research and scientific taste evaluations"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# EvalResearchBench: Can AI Agents Design Their Own Evaluations?

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 4 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read main text and Appendix A through cost/weight analysis. Academic/AG2 benchmark-author preprint; artifacts not reproduced.

## Who is behind it

Oregon State, UC San Diego, Penn State and AG2 AI authors; benchmark-designers assess their own task.

## Facts

- Nine researcher configurations each contribute “one research episode”, designing evaluators for 13 candidates and 14 reference benchmarks. Sections 1/4.1. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Research permits three hours, $100 inference and $100 testing; assessment is separately capped. Section 4.1: “three hours”. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Best pairwise agreement is 74.87%; conflicting reference rankings impose 91.20% maximum under this fixed-panel formulation: “not a deployable score”. Appendix A.1. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- On identical candidates, seven of eight evaluators beat the human-designed sampling baseline on concordance, but “only four” on pairwise agreement. Section 1. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Authors treat evaluator construction as a distinct autonomous-research capability. Strong methodological motivation; limited evidence for reliably replacing expert evaluation design across future models and tasks. ^v1

## Summary

Researchers build and freeze executable evaluators under separate design and testing budgets. Their scores are compared with fixed public benchmark snapshots on visible and sealed candidate panels. Some agent suites outperform a human-designed sampling baseline, but gains depend on whether concordance or pairwise ordering is measured. Reference disagreements limit the maximum achievable ordering agreement. One design fails to finish assessment; others concentrate weight or truncate responses. The experiment demonstrates evaluator-construction capability and partial transfer, not reliable autonomous research across episodes. Reference choice, weight concentration and recurring execution cost remain essential parts of the measurement.

## Key numbers

- 9episodes,13candidates,14targets (§4.1).
- 3hours,$100+$100research (§4.1).
- 74.87%observedPA,91.20%oracle (AppendixA.1).

## Methods and limits

- Oneepisode/system; fixed reference snapshots; metric-scale dependence; episodic reliability not estimated.

Draft’s additional limits: One episode cannot estimate researcher reliability. Public benchmark snapshots supply the targets; matching them does not validate real-world usefulness. Raw-score concordance penalizes incompatible target scales, and changing target composition changes the winner. Nominal question count can conceal concentrated scoring weights.

## Source check — 2026-10-14

- f1: verified (§4.1 Models). 9configurations eachoneepisode;13candidates,14targets. [Primary passage](https://arxiv.org/html/2610.04184v1).
- f2: verified (§4.1 Budgets and implementation). Research$100inference+$100development; assessmentseparate$120total/$30candidate. [Primary passage](https://arxiv.org/html/2610.04184v1).
- f3: verified (AppendixA.1). 91.20%oraclemaximumdepends onfixedpanel targetlabels; bestobserved74.87%. [Primary passage](https://arxiv.org/html/2610.04184v1).
- f4: verified (§1 Introduction). Onidenticalcandidatepanel7/8 beatRandom120inScore;4/8inpairwiseagreement. [Primary passage](https://arxiv.org/html/2610.04184v1).

- Benchmark includes sealed transfer already; followupshould request stronger/replicatedtransfer, not imply no sealedmodels were assessed.

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2610.04184).
- [Source edition / access route](https://arxiv.org/html/2610.04184v1).
