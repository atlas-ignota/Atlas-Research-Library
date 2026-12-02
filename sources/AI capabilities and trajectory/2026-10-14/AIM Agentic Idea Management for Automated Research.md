---
type: source
kind: paper
title: "AIM: Agentic Idea Management for Automated Research"
author: ["Choi, Hyeong Kyu","Mishra, Bhavana Dalvi","Chen, Jiefeng","Parmar, Mihir","Meng, Rui","Li, Chun-Liang","Tang, Xiangru","Li, Sharon","Yoon, Jinsung","Pfister, Tomas"]
issued: 2026-09-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.38445"
arxiv: "2609.38445"
accessed: 2026-10-14
license: "CC BY 4.0"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research", "AI and R&D productivity"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AIM: Agentic Idea Management for Automated Research

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 4 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read main text and experimental appendices C–E; inspected stated theoretical assumptions. Google/UW method-author preprint, not independent replication; no deployment study.

## Who is behind it

Google Cloud AI Research and University of Wisconsin–Madison authors evaluate their own framework.

## Facts

- Ten AutoLab tasks use the same backbone and “three independent runs”; AIM averages 67.0 versus ScientistOne's 65.4 on systems tasks, 55.8 versus 50.9 on model/CUDA tasks. Section 5/Tables 1–2. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Scores are normalized verifier rewards, not task-completion percentages: matching the runtime “reference solution” earns 0.5. Appendix C.1. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- AIM “generally requires a larger token budget” at final performance, although it reaches ScientistOne's score with fewer tokens on nine tasks. Appendix D.4. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- The auditor repairs “idea–solution mismatches”; its Flash Attention ablation reduces score from 90.5 to 87.6. Sections 4.3/5.2. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Authors favor explicit idea organization, adaptive selection and implementation auditing. Moderate evidence for these benchmark configurations; breadth theory assumes faithful implementation and exchangeable competitive directions. ^v1

## Summary

AIM organizes research ideas into clusters, selects directions using evidence, audits whether implementations match them and reallocates branch budgets. On executable AutoLab tasks it improves average normalized rewards and can reach a strong baseline’s score faster. Runtime scores are calibrated against reference code; they are not completed-task percentages. Larger final token use complicates efficiency claims, even when reaching baseline performance uses fewer tokens. Removing the auditor worsens one ablation, but declining audit flags do not independently validate detection. The results concern bounded implementation search, not general discovery or research-labor replacement.

## Key numbers

- 10tasks/3runs;67.0vs65.4 and55.8vs50.9 (Tables1–2).
- Reference runtime score.5 (AppendixC.1).
- Auditorablation90.5→87.6 (§5.2).

## Methods and limits

- Method-author comparison; task-specific budgets; theory assumes faithful implementation; no deployment study.

Draft’s additional limits: AdaEvolve substantially wins data selection. Audit-flag reduction is not independent error detection validation. Wall-clock, token and experiment budgets are different efficiency measures.

## Source check — 2026-10-14

- f1: verified (§5 Tables1–2;AppendixC). TenAutoLabtasks, samebackbone; means67.0vs65.4 and55.8vs50.9. [Primary passage](https://arxiv.org/html/2609.38445v1).
- f2: verified (AppendixC.1 Evaluation and scoring). Runtime reference earns.5; all scores are normalized verifierrewards, not completionfractions. [Primary passage](https://arxiv.org/html/2609.38445v1).
- f3: verified (AppendixD.4). Finaltokenbudgetlarger but reaches ScientistOnebest with fewertokens in9/10tasks. [Primary passage](https://arxiv.org/html/2609.38445v1).
- f4: verified (AppendixA;§4.3 and§5.2). Auditor reconcilesideas with implementation; removal reducesFlashAttention90.5to87.6. [Primary passage](https://arxiv.org/html/2609.38445v1).

- AppendixA wordingmatchesdraftf4 but main§4.3 describes audit-and-align. Preserve correct figure/tablepointcomparison.

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2609.38445).
- [Source edition / access route](https://arxiv.org/html/2609.38445v1).
