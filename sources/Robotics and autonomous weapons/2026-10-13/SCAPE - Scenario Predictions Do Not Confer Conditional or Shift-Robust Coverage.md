---
type: "source"
kind: "paper"
title: "SCAPE: Scenario-Conditioned Simulation-Augmented Policy Evaluation"
author: ["Zhu, Dijie","Oh, Seunghun","Huang, Ruopeng","Huang, Zhiyu","Ma, Jiaqi","Tang, Chen"]
issued: "2026-08-19"
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.19425"
arxiv: "2608.19425"
accessed: "2026-10-13"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot policy evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Scape: Scenario-Conditioned Simulation-Augmented Policy Evaluation

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. The importer checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read primary metadata and selected methods, quoted passages and surrounding qualification; no replication, code audit or complete reference check. Editions/copies: [arXiv edition](https://arxiv.org/html/2608.19425v1).

**Who is behind it.** UCLA-led robotics researchers with Seoul National, USC and NC State affiliations evaluate their own scenario-prediction method. The readable v1 is a preprint; independent replication and code were not inspected.

## Facts

- The split-conformal interval has fixed width and marginal exchangeable coverage, not scenario-conditional coverage. Exact excerpt: "scenario-invariant half-width" ([§3.2](https://arxiv.org/html/2608.19425v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- The city-holdout experiment tests point prediction and expressly disclaims coverage under shift. Exact excerpt: "not claim conformal coverage under this distribution shift" ([§4.3](https://arxiv.org/html/2608.19425v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- The authors propose correcting simulator bias to improve scenario-level performance prediction; their evidence is task-specific developer evaluation, not independently replicated safety assurance. No quantitative confidence level was stated in the passages examined. ^v1
- Importer assessment: conditional centers and marginal intervals should be reported separately before using them to admit particular robot deployments. This is an importer inference. ^v2

## Summary

Scape addresses a useful distinction in robot validation: estimating average policy performance does not reveal which individual deployment settings are troublesome. It learns a scenario-conditioned predictor from scarce paired target/simulator observations and larger simulation-only data. A correction model first adjusts the biased simulation labels, after which the combined labels train the predictor. The paper studies driving and quadruped tracking, including a small physical Go2 dataset. Its central methodological qualification is explicit: the conformal procedure gives marginal coverage under exchangeability, with a constant interval half-width. A different center for each scenario does not turn that guarantee into coverage conditional on each scene. The held-out-city exercise evaluates prediction under distribution shift and expressly does not claim conformal coverage there. Thus the result can support choosing promising settings for further testing, but it does not establish that every accepted setting meets a safety requirement. The dot draft additionally raises a possible model-selection/calibration overlap in the quadruped appendix; this import checked the two coverage qualifications rather than resolving that design issue. The strongest contribution is a concrete way to expose variation hidden by aggregate scores, coupled with a clear boundary on what the intervals warrant. Physical rare failures, sustained autonomy and prospective shifted-distribution coverage remain separate questions.

## Key numbers

- No quantitative outcome estimate is established by the two checked fact passages.

## Methods and limits

Developer comparisons across driving and quadruped domains; physical tracking is a short-horizon endpoint. Checked marginal versus conditional coverage and the OOD disclaimer; did not reproduce calibration or audit code.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read primary metadata and selected methods, quoted passages and surrounding qualification; no replication, code audit or complete reference check. A subsequent helper retry verified the bibliography and retraction status. Its first-publication date is kept separate from the edition read in the cited passages.
