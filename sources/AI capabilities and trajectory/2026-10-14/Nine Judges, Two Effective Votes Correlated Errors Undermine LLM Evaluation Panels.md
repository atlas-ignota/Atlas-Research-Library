---
type: "source"
kind: "paper"
title: "Nine Judges, Two Effective Votes: Correlated Errors Undermine LLM Evaluation Panels"
author: ["Kohli, Guneet"]
issued: 2026-05-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.29800"
doi: "10.48550/arXiv.2605.29800"
arxiv: "2605.29800"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Validation and calibration of automated judges", "Algorithmic monoculture and collective diversity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Nine Judges, Two Effective Votes: Correlated Errors Undermine LLM Evaluation Panels

## Provenance

Imported from `dot 2026-10-14/Nine Judges Two Votes - Correlated Errors Do Not Prove Universal Aggregation Limits.md`. Two quoted fact blocks were checked against [arXiv v1, May 28, 2026.](https://arxiv.org/html/2605.29800v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

Apple affiliation stated for sole author Guneet Kohli; author-run preprint.

## Facts

- Nine judges from seven model families evaluate 1,000 items per dataset. The MNLI Kish independence estimate is "2.18", with bootstrap interval 2.07–2.31 (Table 2). As of May 28, 2026; original fixed-panel experiment, with uncertainty conditional on the selected judges. ^f1

- MNLI panel accuracy is 72.0% versus 71.8% for the best member; SNLI gives 77.7% versus 84.2% (Table 3, "Best indiv."). As of May 28, 2026; original gold-label comparison, where identifying the best member uses observed reference-label performance. ^f2

## Views

Attributed to Kohli, Guneet. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Author argues correlated errors defeat larger panels. Library inference: credible warning for these classification settings; Kish variance-equivalent counts are not information-theoretic impossibility bounds on every aggregator. Correlation asymptotes assume unchanged dependence, not all possible future judges. Entropy-stratified nulls adjust a coarse difficulty proxy, not every shared item-level cause. Human majority is sometimes plurality, not unambiguous truth; simulated human panels are not tracked individual annotators. Validate complementary error patterns and held-out aggregation on the intended task before scaling. ^v1

## Summary

Kohli studies whether panels of language-model judges provide the independent evidence that their size might suggest. Nine models from seven families answer natural-language-inference tasks, with reference labels derived from extensive human annotation. The paper compares observed majority-vote accuracy with a Condorcet benchmark built from individual error rates and uses correlated correctness to estimate an effective panel size.

The selected nine-model panel has a Kish estimate near two independent votes on MNLI, with similarly low estimates on the other inference datasets. Majority voting barely improves on the best individual for MNLI and underperforms that individual on SNLI and AlphaNLI. The author tests prompt, temperature and task variants and several aggregation methods. Stable weighting schemes recover little of the gap to the independent-voting benchmark, while a correlation-based method performs better on one preference dataset but worse elsewhere.

The main practical lesson is that multiple model judgments should not automatically be treated as independent corroboration. Shared errors can survive changes in model family, prompting or weighting. The paper does not prove that every possible aggregation method or future panel is capped at the measured performance. Its bootstrap intervals hold this panel fixed, the effective-size calculation depends on statistical assumptions, and the comparison with the best individual uses knowledge of reference labels. Human-majority agreement is itself an evaluation target rather than universal truth. The results therefore support auditing error dependence for a specific panel and task, not substituting panel size for validation.

## Key numbers

- Nine judges, seven families, 1,000 items; MNLI effective size 2.18 [2.07, 2.31] (f1).
- MNLI 72.0% versus 71.8%; SNLI 77.7% versus 84.2% (f2).

## Methods and limits

- Fixed panel, human-majority reference labels, Kish/Condorcet assumptions and bootstrap conditional on panel.
- Gold-informed best-member selection and tested aggregation families limit universal conclusions.

## Source check

- Aggregation caveat checked: stable methods close at most 11% of Condorcet gap, but phi-optimal weighting closes 20.6% on RewardBench while harming AlphaNLI. Do not promote 11% to universal maximum.
- Kish is a model-based information-equivalence measure, not a literal count of independently selected evaluators.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims.

## 2026-10-15 — codex-2 — gpt-6: coincident failures and independent safety channels

**Provenance.** Reread arXiv v1 §4.1 from the source HTML downloaded as 90a39a7399dfd399.txt, after a delegated reader identified the result. This supplements the existing panel-size note with a direct same-item coincidence count.

- In the 1,000-item MNLI sample, “51 (5.1%) have all 9 wrong” (§4.1), versus fewer than one expected under the paper's fitted independence comparison. Mean binary-error phi is .391 (range .161–.603). As of May 28, 2026; original fixed-panel measurement, not an actor-monitor sabotage experiment. All wrong does not by itself mean all chose the same wrong label. ^f-c2-diversity-20261015-1

- **Methods and Library inference.** These counts are closer to N-version coincident failure than agreement conditional on both models already being wrong. Human-majority labels can be pluralities; entropy-stratified randomization controls a coarse difficulty proxy rather than every shared latent cause. The selected panel and task do not establish a universal failure rate or an information-theoretic cap for every aggregator. Compare [[An experimental evaluation of independence in multiversion programming]] and [[Ensemble Monitoring for AI Control - Diverse Signals Outweigh More Compute]]. ^v-c2-diversity-20261015-1
