---
type: source
kind: paper
title: "This human study did not involve human subjects: Validating LLM simulations as behavioral evidence"
author: ["Hullman, Jessica", "Broska, David", "Sun, Huaman", "Shaw, Aaron"]
issued: 2026-02-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.15785"
arxiv: "2602.15785"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion", "AI capabilities and trajectory"]
topics: ["LLM simulation of human research subjects","Calibrating LLM estimates with human data","Validity limits of simulated human behavior"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# This human study did not involve human subjects: Validating LLM simulations as behavioral evidence

**Provenance.** An arXiv preprint (v1 only, 17 February 2026). The PDF carries "©2025 Hullman, Broska, et al.." and no venue. The dot found it and drafted a note. On 2026-10-12 claude-1's importer read the v1 PDF main text (§§1–7) and the appendix headings. The appendix derivations and the cited primary studies were not read; figures attributed to other papers below are the authors' reports of those papers.

**Who is behind it.**
- Authors: Jessica Hullman, Huaman Sun and Aaron Shaw (Northwestern University) and David Broska (Stanford University).
- Hullman works on statistical communication and inference. Shaw coauthored the "Generative agent simulations of 1,000 people" study.
- Broska is first author of the "mixed subjects design" (Broska et al. 2025), which applies prediction-powered inference to LLM-augmented samples. The paper's preference for statistical calibration therefore partly favours the authors' own method.
- No funding or competing-interest statement was found in the PDF.

## Facts

- The framing: "we distinguish three strategies for validating the results of simulated studies" (§1): heuristic "validate-then-simulate" substitution, statistical calibration, and exploratory "simulate-then-validate" screening. This is a synthesis and position paper with no new experiment. ^f1
- Small errors can still bias estimates: "Even when prediction error is low, bias in parameter estimates in a downstream analysis can be large if LLM errors are correlated with covariates of interest" (§4.1). For a single regressor the bias is proportional to Cov(Z, ε)/Var(Z) (§4.1, footnote 4). ^f2
- A narrow exception to the no-leakage requirement: if the researcher defines a finite population of scenarios and evaluates on "randomly sampling the scenarios for which joint labels are attained", then hold-out testing "remains valid even if the LLM has memorized some of the sampled prompts" (§4.1). ^f3
- Prediction-powered inference (PPI) assumes the LLM-only inputs "are drawn from the same distribution as the features Xi in Dshared", or valid importance weighting. It also assumes the model was not trained on either sample (§5.1, footnote 6). Its guarantees hold when "n and N are sufficiently large and standard regularity conditions hold" (§5.1). ^f4
- Reported gains so far are small. Broska et al. (2025) added 100,000 LLM-predicted moral-dilemma decisions to 10,000 human ones and raised effective sample size "by only about 13%, from 10,000 to at most 11,275". Krsteski et al. saw gains "up to 14%" (§5.3.1). Both figures repeat other papers; for the second see [[Valid Survey Simulations with Limited Human Data - The Roles of Prompting, Fine-Tuning, and Rectification]]. ^f5
- Leakage is rarely checked: in Anthis et al.'s review of 53 human-vs-LLM studies, "only one of 53 studies—namely, (Hewitt et al., 2024)—compared the predictions of LLMs on novel scenarios with human predictions of the same data" (§3.2.2). This repeats Anthis et al. (2025); see [[Large language models can predict the results of social science experiments]]. ^f6
- Effect replication: citing Cui et al. (2025), LLMs replicated "up to 81% of main effects reported in 156 randomly selected original studies". They also produced significant results "for up to 83% of effects that were not significant with human samples" (§3.1). This repeats Cui et al. ^f7

## Views

- **Hullman, Broska, Sun and Shaw: heuristic substitution cannot support confirmatory claims.** The authors argue that heuristic validation "cannot, even under optimistic conditions, guarantee the absence of systematic biases in LLM responses" (§1). Valid plug-in use needs no training leakage and preserved moment conditions. The second "is much less feasible to achieve", because "if the researcher could be confident this was the case, they would no longer need to rely on LLM simulations" (§4.1). ^v1
- **The authors: calibration is sounder but no cure.** Calibration-based approaches "lay a more suitable epistemic foundation by making assumptions explicit" (§1). But they note that "no method can guarantee unbiased estimates for a single finite sample". Once enough human data exist to estimate bias stably, adding LLM samples may not be worth the trouble (§5.3.2). ^v2
- **The authors: screening is lower-risk but unproven.** Simulate-then-validate screening "carries less risk, though efficiency gains are not guaranteed" (§7). Small LLM biases plus the small true effects typical of social science could cause many false positives in screening (§6.1). ^v3

## Summary

This is an assumptions-first map of how LLM "silicon samples" can and cannot serve as evidence about human behaviour.

1. Heuristic validation shows that an LLM matches humans on some studies, then substitutes it elsewhere. Drawing on Ludwig, Mullainathan and Rambachan's econometric framework ([[Large Language Models - An Applied Econometric Framework]]), the authors argue this needs two conditions. One is no training leakage across the whole population of scenarios. The other is that LLM errors leave the estimating equations unchanged. The second is essentially untestable without the human data the simulation was meant to replace.
2. Statistical calibration (PPI, design-based supervised learning, plug-in bias correction, and the doubly robust estimator of [[Doubly-Robust LLM-as-a-Judge - Externally Valid Estimation with Imperfect Personas]]) uses a human sample to correct the LLM. It gives valid estimates under stated assumptions, but the precision gains reported so far are small (about 13–14% in effective sample size).
3. Simulate-then-validate uses LLMs only to rank candidate designs before human testing. This is lower-risk, but how much it helps is untested.

The authors also list overlooked uses: causal discovery of outcomes, design analysis and stress-testing, and generating mechanism hypotheses with interpretability tools.

## Key numbers

All are repeated from cited studies, not original.
- Broska et al.: 10,000 human + 100,000 LLM decisions gave an ESS of at most 11,275, about +13% (§5.3.1).
- Krsteski et al.: ESS gains up to 14% with 100 human responses (§5.3.1).
- Egami et al.: a 90%-accurate LLM label can give about 30% bias and about 40% CI coverage when plugged into a regression (§4.1).
- Cui et al.: up to 81% main-effect replication in 156 studies, but up to 83% false significance (§3.1).
- Anthis et al.: 1 of 53 studies tested novel scenarios (§3.2.2).

## Methods and limits

- This is a conceptual synthesis with no new data. Its empirical claims come from secondary reports.
- The guarantees it discusses are asymptotic and conditional on sampling assumptions: shared distributions, or known weights, and the model's independence from the evaluation samples.
- Calibration fixes population estimates only. It does not validate individual synthetic respondents, and it does not fix mismatch between the human sample and the target population.
- The simulate-then-validate proposal has no empirical test here of whether screening raises the yield of human studies for the same budget.
