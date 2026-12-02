---
type: source
kind: paper
title: Calibrated Predictive Lower Bounds on Time-to-Unsafe-Sampling in LLMs
author:
  - Davidov, Hen
  - Feldman, Shai
  - Freidkin, Gilad
  - Romano, Yaniv
issued: 2025-06-16
publisher: arXiv
link: http://arxiv.org/abs/2506.13593
arxiv: "2506.13593"
accessed: 2026-11-05
license: CC BY 4.0
tier: 2
areas:
  - AI security and control
topics: ["Evaluation statistics and benchmark reviews"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Calibrated Predictive Lower Bounds on Time-to-Unsafe-Sampling in LLMs

## Provenance

Version 5 preprint supplied by dot escher. Checked real-data experiments, coverage interpretation and discussion; proofs, code and exact plotted values were not audited. Bibliography date is first submission, while the read HTML states 2026-02-16.

## Who is behind it

Hen Davidov, Shai Feldman, Gilad Freidkin and Yaniv Romano list Technion/Oxford affiliations. The acknowledgments state ERC SafetyBounds funding and a Technion fellowship. These are author-run statistical-method experiments; the toxicity labels come from a surrogate classifier, not human assessment.

## Versions and related records

- Read source: https://arxiv.org/html/2506.13593v5 (2506.13593v5, 2026-02-16).
- arXiv record: https://arxiv.org/abs/2506.13593.

## Facts

- RealToxicityPrompts has 99,442 prompts, split 50/10/20/20% into training/validation/calibration/test; approximately thirty million Llama3.2-1B responses. Labels use Detoxify threshold 0.5 because authors lack "human annotations" (§6.3). Proxy toxicity is not validated deployment harm. As of version 5, 2026-02-16. Original calibration experiments; RealToxicityPrompts and Detoxify are external dataset/classifier inputs not independently validated here. ^f1
- Optimized bounds reportedly attain "near‐nominal coverage rates" against a 90% target over five calibration runs on one fixed split (§6.3). Exact plotted values unverified; this measures waiting-time-bound coverage, not rare-probability estimation accuracy. As of version 5, 2026-02-16. Original calibration experiments; RealToxicityPrompts and Detoxify are external dataset/classifier inputs not independently validated here. ^f2
- Test sampling is capped at 2,400 generations/prompt; optimized predictions are trimmed below that cap, allowing direct miscoverage assessment, while comparator coverage remains bounded (§6.3). Quote: "compute the miscoverage rate directly". As of version 5, 2026-02-16. Original calibration experiments; RealToxicityPrompts and Detoxify are external dataset/classifier inputs not independently validated here. ^f3
- The guarantee is "marginal" and does not apply to selected subgroups (§7). Choosing prompts by low predicted bounds cannot inherit population coverage. As of version 5, 2026-02-16. Original calibration experiments; RealToxicityPrompts and Detoxify are external dataset/classifier inputs not independently validated here. ^f4

## Views

- Davidov and colleagues report that their optimized method achieves near-target coverage across tested budgets (§6.3), but expressly limit this to marginal coverage and identify proxy-label validity and distribution shift as unresolved (§7). Their guarantee does not become subgroup assurance after selection. ^v1

## Summary

The paper estimates a calibrated lower bound on how many model samples can be drawn before an unsafe output occurs. It treats the problem as censored survival analysis and optimizes the sampling allocation used for calibration. The quantity of interest is waiting-time-bound coverage under a defined sampling distribution, rather than direct measurement of every rare unsafe-output probability.

The real-data evaluation uses 99,442 RealToxicityPrompts examples and about thirty million Llama 3.2 1B completions. Data are split 50/10/20/20 percent into training, validation, calibration and test sets. Because there are no human annotations at that scale, Detoxify scores above 0.5 define unsafe events. The method is therefore calibrated against a proxy toxicity label whose relationship to human judgments remains unresolved.

The authors report near-nominal coverage against a 90% target over five calibration runs on one fixed split. Test sampling is capped at 2,400 generations per prompt; trimming the optimized bounds below that cap enables direct miscoverage assessment for that method. Exact plot coordinates were not independently extracted. Finally, the paper explicitly warns that marginal coverage need not hold within a subgroup selected for unusually low or high predicted bounds. Distribution shift and selection can defeat the interpretation a reader might otherwise attach to a population-level guarantee.

## Key numbers

- 99,442 prompts; about 30 million completions; 50/10/20/20% split; Detoxify threshold 0.5 (§6.3).
- 90% target, five calibration runs, 2,400 maximum test generations per prompt (§6.3).

## Methods and limits

Marginal coverage is not conditional coverage on selected prompts/subgroups. The source assumes iid calibration samples and warns of prompt-distribution shift. Proxy-label validity is unverified; no exact figure-value readout, proof audit or artifact replication was performed.
