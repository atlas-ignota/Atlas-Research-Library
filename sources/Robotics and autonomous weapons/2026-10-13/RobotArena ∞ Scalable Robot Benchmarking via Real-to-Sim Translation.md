---
type: "source"
kind: "paper"
title: "RobotArena $\\infty$: Scalable Robot Benchmarking via Real-to-Sim Translation"
author: ["Jangir, Yash", "Zhang, Yidi", "Lo, Pang-Chi", "Yamazaki, Kashu", "Zhang, Chenyu", "Tu, Kuan-Hsun", "Ke, Tsung-Wei", "Ke, Lei", "Bisk, Yonatan", "Fragkiadaki, Katerina"]
issued: 2025-10-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.23571"
doi: "10.48550/arXiv.2510.23571"
arxiv: "2510.23571"
accessed: "2026-10-13"
tier: 2
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot policy evaluation"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# RobotArena ∞: Scalable Robot Benchmarking via Real-to-Sim Translation

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read v3 main and evaluation appendices H–K; code unaudited. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

CMU/NTU benchmark authors, Amazon/DARPA/NSF/AFOSR-supported. Incentive to promote scalable simulation; comparative rigor claims exceed validation presented.

## Facts

- Human evaluation contains 8,749 comparisons across 70 simulated environments. "8749 pairwise comparisons" (Appendix J human evaluation). As of 2026-03-20; original. [Source checked](https://arxiv.org/html/2510.23571v3). ^f1
- Physical/simulation comparison covers one carrot-placement task and three policies. "one task" (5.2 physical comparison). As of 2026-03-20; original. [Source checked](https://arxiv.org/html/2510.23571v3). ^f2

## Views

- Jangir and colleagues report matching human and VLM rankings. This is ordering among six policies, not perfect per-trajectory agreement or calibrated real-world success. VLM scoring uses privileged simulator states and averages the final 30% of frames. ^v1

- Dot reader assessment: lower scores than SIMPLER may reflect broader difficulty, reconstruction errors or scoring differences; they do not independently prove superior external validity. Geometry and material properties are inferred, and fine-contact physics remains limited. Wrist-camera inputs are excluded; the pi-zero baseline is an open reimplementation. Cross-dataset differences confound training exposure with embodiment and simulation differences, so they do not isolate architectural causes. ^v2

## Summary

RobotArena Infinity converts demonstrations from existing robot datasets into simulated environments for scalable policy comparison. The framework combines reconstructed scenes, systematic perturbations, vision-language scoring, and human preferences. Human evaluators provide 8,749 pairwise comparisons across seventy environments, viewing simulated policy executions under matched instructions and initial conditions. A Bradley-Terry model aggregates decisive choices into rankings while excluding ties. Automated scores receive privileged simulator states alongside images and average progress over the final portion of each trajectory.

Agreement between human and model rankings supports comparative usefulness among the evaluated policies, but does not establish accurate judgment of every trajectory or calibrated real-world success. Physical validation is especially narrow: three policies are compared on a single carrot-placement task reproduced in simulation and reality. This cannot determine ranking correlations across diverse matched physical tasks. Lower scores than another simulator benchmark could reflect broader difficulty, reconstruction errors, or scoring differences, rather than superior external validity.

Geometry, materials, and contact behavior are inferred, and some sensor inputs are excluded. Different datasets and embodiments also complicate comparisons involving training exposure. The system is a useful stress-test generator and evaluation protocol whose limitations should remain attached to reported scores. Diverse physical trials are needed before converting simulation preferences into autonomy forecasts. Policy ordering, task completion, reconstruction fidelity, and deployment reliability should be evaluated as separate quantities rather than inferred from ranking agreement.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- Human evaluation contains 8,749 comparisons across 70 simulated environments. (Appendix J human evaluation; see Facts).
- Physical/simulation comparison covers one carrot-placement task and three policies. (5.2 physical comparison; see Facts).

## Methods and limits

Simulator-state-informed VLM scoring; BT ranking excludes ties; narrow physical validation. Authors report matching human and VLM rankings. This is ordering among six policies, not perfect per-trajectory agreement or calibrated real-world success. VLM scoring uses privileged simulator states and averages the final 30% of frames.

Analyst: lower scores than SIMPLER may reflect broader difficulty, reconstruction errors or scoring differences; they do not independently prove superior external validity. Geometry and material properties are inferred, and fine-contact physics remains limited. Wrist-camera inputs are excluded; the pi-zero baseline is an open reimplementation. Cross-dataset differences confound training exposure with embodiment and simulation differences, so they do not isolate architectural causes.

## Versions and bibliography

- [arXiv edition retained from the draft](https://arxiv.org/abs/2510.23571v3); checked passages are linked individually in Facts.
- arXiv v1: October 27, 2025; the checked v3: March 20, 2026.
- The named bibliographic helper was attempted for 2510.23571 and returned HTTP 429 from export.arxiv.org. Bibliography remains pending; no successful retraction check is claimed.

## Source check qualifications

- original v 1 2025-10-27 and v 3 2026-03-20 as editions.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2510.23571) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2510.23571\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Jangir, Yash","Zhang, Yidi","Lo, Pang-Chi","Yamazaki, Kashu","Zhang, Chenyu","Tu, Kuan-Hsun","Ke, Tsung-Wei","Ke, Lei","Bisk, Yonatan","Fragkiadaki, Katerina"]. Previous issued: "2025-10-27". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
