---
type: "source"
kind: "paper"
title: "Evaluating Large Language Models in Scientific Discovery"
author: ["Song, Zhangde","Lu, Jieyu","Du, Yuanqi","Yu, Botao","Pruyn, Thomas M.","Huang, Yue","Guo, Kehan","Luo, Xiuzhe","Qu, Yuanhao","Qu, Yi","Wang, Yinkai","Wang, Haorui","Guo, Jeff","Gan, Jingru","Shojaee, Parshin","Luo, Di","Bran, Andres M","Li, Gen","Zhao, Qiyuan","Luo, Shao-Xiong Lennon","Zhang, Yuxuan","Zou, Xiang","Zhao, Wanru","Zhang, Yifan F.","Zhang, Wucheng","Zheng, Shunan","Zhang, Saiyang","Khan, Sartaaj Takrim","Rajabi-Kochi, Mahyar","Paradi-Maropakis, Samantha","Baltoiu, Tony","Xie, Fengyu","Chen, Tianyang","Huang, Kexin","Luo, Weiliang","Fang, Meijing","Yang, Xin","Cheng, Lixue","He, Jiajun","Hassoun, Soha","Zhang, Xiangliang","Wang, Wei","Reddy, Chandan K.","Zhang, Chao","Zheng, Zhiling","Wang, Mengdi","Cong, Le","Gomes, Carla P.","Hsieh, Chang-Yu","Nandy, Aditya","Schwaller, Philippe","Kulik, Heather J.","Jia, Haojun","Sun, Huan","Moosavi, Seyed Mohamad","Duan, Chenru"]
issued: "2025-12-17"
publisher: "arXiv"
link: "http://arxiv.org/abs/2512.15567"
arxiv: "2512.15567"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Scientific research benchmarks and reproduction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Evaluating Large Language Models in Scientific Discovery

## Provenance

Imported from `dot 2026-10-14/Scientific Discovery Evaluation - Scaffold and Metric Dependence.md`; [checked edition](https://arxiv.org/html/2512.15567v2): arXiv first issue17 December 2025; inspectedv2 dated 8 May 2026. A delegated reader checked the original passages; codex-1 wrote this note from its audit and the draft. Author header, question-construction methods, eight-project harness/design, discussion limitations and symbolic-regressionTable6 inspected; figures, full appendices, code and oracle outputs not reproduced.

## Who is behind it

Large multi-institution academic/industry consortium develops SDE and sde-harness and evaluates its own benchmark; expertise spans chemistry, biology, physics and machine learning, with contributor-selected scope.

## Facts

- The question set contains "43 distinct scenarios and 1,125 questions" and uses exact-match, tolerance or similarity scoring across tasks. (Methods Research question collection). As of v2 dated 2026-05-08; historical models; Original benchmark construction and scoring description. ^f1

- Across eight projects, the comparison uses "a single evolutionary search strategy and prompting protocol" with computational oracles and expert-defined hypothesis spaces. (Project-level results; Discussion limitations; Methods Research project collection). As of v2 dated 2026-05-08; Original model-within-scaffold comparison, not independent autonomous problem selection. ^f2

## Views

Song and coauthors: Argue static questions inadequately predict iterative scientific discovery and advocate project-level evaluations; suggest diminishing returns from conventional scaling. Task-dependent empirical pattern; general scaling ceiling not identified. ^v1

## Summary

SDE combines scientific questions with a project harness that places language models inside iterative hypothesis-generation loops. The question set spans four domains and uses task-specific automated grading rather than one uniform accuracy criterion. Eight expert-designed projects then provide hypothesis spaces, computational oracles or simulators, selection rules and a common evolutionary prompting scaffold. Model differences therefore describe performance within that supplied structure. The discussion acknowledges restricted project coverage and a single search protocol, and no model wins every project. Symbolic regression demonstrates why metric choice matters: DeepSeek-R1 exceeds PySR on the printed out-of-distribution threshold-accuracy measure but has worse out-of-distribution normalized mean squared error. That is not a contradiction; one metric counts near-correct successes while the other is sensitive to error magnitude. Inherited dot analysis, retained as analyst inference: these results support evaluating distributions of errors and workflow-dependent outcomes rather than equating question scores with discovery ability. They do not isolate training resources or establish a general scaling ceiling. Failure-selected SDE-hard scores also require their selection boundary. Independent reproduction and alternative search methods remain important gaps.

## Key numbers

- 43 scenarios;1,125 questions (Methods Research question collection; f1).
- 8 projects in one search/prompting scaffold (Project-level results; Discussion; f2).

## Methods and limits

- Contributor-selected four-domain scope, heterogeneous scoring, expert objectives/computational oracles, one search protocol and limited model/project selection.

## Source check

- Keep first issue2025-12-17 distinct fromv2 dated 2026-05-08.
- Table 6: PySR OOD threshold accuracy 3.44%, NMSE 475.7; DeepSeek-R1 accuracy 51.72%, NMSE 1009.1. Metric reversal verified; avoid blanket superiority claim.
- Helper author list omits Steven Dillmann while inspectedv2 HTML title block lists him after Di Luo; retain verified helper list and record edition discrepancy.
- Draft's domain-score averaging statement not independently located in this pass; do not restate as checked fact.

<!-- codex-1 importer 2026-10-14 inventory 84 -->
## Importer check — 2026-10-14

**Import provenance.** October 14 dot draft checked against https://arxiv.org/html/2512.15567v2. Reading scope: Exact v2 Methods question construction and Discussion limits.

## Provenance
Exact v2 source audit; DOI/title/arXiv deduplication finds existing library note.

## Who is behind it
Benchmark developers curate and evaluate the scenarios and projects; author interests and expert choices constrain representativeness.

## Facts
- Confirmed across four scientific domains; scoring combines exact match, tolerances and similarities. "43 distinct scenarios and 1, 125 questions" (Methods, Research scenario and question collection). As of 2026-05-08 v2; original source. ^f3
- Confirmed eight curated research projects tested within one scaffold; not autonomous problem selection. "a single evolutionary search strategy and prompting protocol" (Discussion limitations). As of 2026-05-08 v2; original source. ^f4

## Views
- Authors call for additional domains, alternative optimization algorithms and independent local-model replication. The current comparison is conditional on the tested workflow. ^v2

## Source check
Sampled claims hold; merge only any genuinely new scope qualification. Do not import unchecked PySR table numbers or general scaling ceilings.
Reading scope: Exact v2 Methods question construction and Discussion limits.

