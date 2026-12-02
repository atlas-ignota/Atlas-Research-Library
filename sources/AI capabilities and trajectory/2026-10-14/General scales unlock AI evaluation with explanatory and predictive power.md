---
type: "source"
kind: "paper"
title: "General scales unlock AI evaluation with explanatory and predictive power"
author: ["Zhou, Lexin","Pacchiardi, Lorenzo","Martínez-Plumed, Fernando","Collins, Katherine M.","Moros-Daval, Yael","Zhang, Seraphina","Zhao, Qinlin","Huang, Yitian","Sun, Luning","Prunty, Jonathan E.","Li, Zongqian","Sánchez-García, Pablo","Jiang-Chen, Kexin","Casares, Pablo A. M.","Zu, Jiyun","Burden, John","Mehrbakhsh, Behzad","Stillwell, David","Cebrian, Manuel","Wang, Jindong","Henderson, Peter","Wu, Sherry Tongshuang","Kyllonen, Patrick C.","Cheke, Lucy","Xie, Xing","Hernández-Orallo, José"]
issued: "2026-04-01"
publisher: "Nature"
link: "http://dx.doi.org/10.1038/s41586-026-10303-2"
doi: "10.1038/s41586-026-10303-2"
arxiv: "2503.06378"
license: "https://creativecommons.org/licenses/by/4.0"
accessed: "2026-10-14"
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["Benchmark validity and construct quality"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# General scales unlock AI evaluation with explanatory and predictive power

## Provenance

Imported from `dot 2026-10-14/ADeLe General Scales - Predictive Profiles and Measurement Assumptions.md`. Two quoted fact blocks were checked against [Final Nature article, April 1, 2026, recovered through Europe PMC JATS; earlier arXiv version is a related version.](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13043289/fullTextXML). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

Provider and institutional support includes OpenAI and Google-related funding disclosed in the article; method developers evaluate their own framework.

## Facts

- ADeLe evaluates 16,108 items, 63 tasks and 20 benchmarks with fifteen LLMs; its demand annotation covers "19 dimensions in total", comprising eighteen demand rubrics plus unguessability (Main; Methods/General scales and subject-model sections). As of April 1, 2026; original framework evaluation. ^f1

- Demand-based prediction gives accuracy-weighted AUROC approximately .84 in distribution, .81 when "withholding entire tasks", and .75 on held-out benchmarks; corresponding ECE is .01, .02 and .04 (Predictive power through assessors anticipating performance). As of April 1, 2026; original split-based discrimination/calibration estimates. ^f2

## Views

Attributed to Zhou, Lexin; Pacchiardi, Lorenzo; Martínez-Plumed, Fernando; Collins, Katherine M.; Moros-Daval, Yael; Zhang, Seraphina; Zhao, Qinlin; Huang, Yitian; Sun, Luning; Prunty, Jonathan E.; Li, Zongqian; Sánchez-García, Pablo; Jiang-Chen, Kexin; Casares, Pablo A. M.; Zu, Jiyun; Burden, John; Mehrbakhsh, Behzad; Stillwell, David; Cebrian, Manuel; Wang, Jindong; Henderson, Peter; Wu, Sherry Tongshuang; Kyllonen, Patrick C.; Cheke, Lucy; Xie, Xing; Hernández-Orallo, José. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors advocate construct-based standards over aggregate scores. Library inference: prediction evidence, not causal decomposition, calibrated ratios, or agent-safety guarantees. New-task prediction is tested; multimodal, long-horizon and frontier-research transfer remain open. ^v1

## Summary

Zhou and colleagues build general demand scales intended to explain what AI benchmarks measure and predict performance on new items. Eighteen rubrics describe cognitive, knowledge, and extraneous demands, with an additional unguessability dimension. Automated annotation places16,108 items from 63 tasks and 20 benchmarks on common profiles. Fifteen language models are then evaluated, and their performance is related to the demands imposed by each item rather than summarized only as an aggregate benchmark score.

A random-forest assessor using the demand profiles achieves an accuracy-weighted average AUROC of approximately 0.84 in distribution,0.81 when entire tasks are held out, and 0.75 when entire benchmarks are held out. Corresponding expected calibration errors are0.01,0.02, and 0.04. These results support instance-level prediction in the tested text-task landscape and outperform the comparison assessors under some distribution shifts. The profiles also reveal that benchmark difficulty can reflect atypicality, volume, or restricted answer choices rather than the intended construct alone.

The authors acknowledge missing modalities, sparse very-high-demand items, and challenges grading more open-ended tasks. Their ratio-scale interpretation relies partly on a heuristic calibration rule, so predictive discrimination should not be equated with demonstrated cardinal measurement. Method-developer evaluation, automated judges, and provider support warrant scrutiny.

## Key numbers

- 16,108 items;63 tasks;20 benchmarks;15 LLMs;19 dimensions including 18 rubrics (Main/Methods).
- AUROC .84/.81/.75; ECE .01/.02/.04 for in-distribution/task-held-out/benchmark-held-out prediction (Predictive power).

## Methods and limits

- Automated demand annotation and judging; inspected text-task landscape only.
- Held-out task/benchmark prediction is narrower than deployment transport.
- Ratio-scale assumptions and sparse upper levels limit stronger construct interpretations.

## Source check

- Two sampled fact blocks hold in final published edition.
- Ratio-scale calibration is described as a rule of thumb; keep separate from predictive success.
