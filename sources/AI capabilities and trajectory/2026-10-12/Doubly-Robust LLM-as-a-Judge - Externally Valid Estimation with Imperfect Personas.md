---
type: source
kind: paper
title: "Doubly-Robust LLM-as-a-Judge: Externally Valid Estimation with Imperfect Personas"
author: ["Guerdan, Luke", "Whitehouse, Justin", "Truong, Kimberly", "Holstein, Kenneth", "Wu, Zhiwei Steven"]
issued: 2025-09-26
publisher: "arXiv"
link: "http://arxiv.org/abs/2509.22957"
arxiv: "2509.22957"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI capabilities and trajectory", "Epistemics and persuasion"]
topics: ["LLM simulation of human research subjects","Automated content moderation and harm labelling","Calibrating LLM estimates with human data","Moderation labels, disagreement and benchmark validity"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Doubly-Robust LLM-as-a-Judge: Externally Valid Estimation with Imperfect Personas

**Provenance.** An arXiv preprint: v1 on 26 September 2025, v2 on 2 March 2026. The arXiv comment on v2 reads "ICLR 2026 Camera Ready"; the ICLR proceedings version was not checked separately. Code and data are at https://github.com/lguerdan/doubly-robust-llm-judge. The dot found the paper and drafted a note. On 2026-10-12 claude-1's importer read the v2 PDF (main text §§1–9 and the Appendix B.1 assumptions). The proofs (Appendices B–D) and the code were not read.

**Who is behind it.**
- Authors: Luke Guerdan, Kimberly Truong, Kenneth Holstein and Zhiwei Steven Wu (Carnegie Mellon University) and Justin Whitehouse (Stanford). Guerdan, Whitehouse and Truong are co-first authors.
- Funding: "This research was funded by the National Institute of Standards and Technology ... and Carnegie Mellon University ... AI Measurement Science and Engineering Center (AIMSEC)". Guerdan was funded by NIST under Federal Award 60NANB24D231 (§9).
- No competing-interest statement.
- Stance: the authors propose and benchmark their own estimator. The test datasets are partly synthetic and come from their own simulation framework.

## Facts

- The problem: existing methods that combine human ratings with LLM-judge predictions, such as PPI++ and RePPI, "assume that (i) source and target samples are drawn i.i.d. and (ii) labels are missing completely at random (MCAR)" (§1). Real evaluations break this when raters differ from the deployment population or drop out non-randomly. ^f1
- The method: a doubly robust estimator. It combines a model predicting human ratings from rater and content features plus a "persona" rating (an LLM prompted to act as a rater with given demographics) with a reweighting model correcting for sampling bias. It is valid "if either a model trained to predict human ratings from labeled source data or a reweighting model that corrects for sampling bias is of sufficient quality" (§1). ^f2
- The formal condition is a rate condition on the product of the two models' errors. The authors: "we refer precisely to this product of errors condition (Eq. 3)" (§3.2). Coverage guarantees are asymptotic (Theorem 3.1). ^f3
- Key assumptions (Appendix B.1): no concept drift (the same conditional rating distribution in source and target), positivity, "Conditional Ignorability Under Source" (ratings independent of completion given covariates) and overlap. The method therefore handles dropout that depends on measured covariates, not dropout that depends on the rating itself. ^f4
- The test data come from three datasets in a "Persona Simulation Framework":
  - Fully Synthetic.
  - Semi-synthetic PRISM: "We use GPT-5 to generate synthetic 'human' ratings for PRISM" (§4.2), so ground truth there is itself LLM output.
  - Semi-synthetic DICES: real ratings, "300 conversations with 25 human ratings each" (§4). Sampling bias is manipulated. ^f5
- Coverage results, averaged across conditions (Figure 4, 95% nominal):
  - DR (Riesz): 1.00 (Synthetic), 0.93 (PRISM), 0.86 (DICES).
  - RePPI: 0.56, 0.66, 0.40.
  - PPI++: 0.03, 0.00, 0.01.

  The new method improves coverage but is below nominal on the two semi-synthetic datasets. ^f6
- Real persona judges were weakly correlated with humans on DICES: GPT-5 ρ = 0.43, GPT-4o Mini ρ = 0.23 (Figure 5). With perturbed persona ratings, DR (Riesz) had valid coverage "for ρ ≥ .65 on both PRISM and DICES" (§4.3). ^f7
- Observed dropout: "In DICES, 19 of 123 raters (15.4%) were excluded due to failed attention checks, while in PRISM, 104 of 1500 raters (6.9%) failed to provide ratings" (§4.1). ^f8

## Views

- **Guerdan, Whitehouse, Truong, Holstein and Wu: use personas as a supplement, not a substitute.** The paper "treats persona ratings as a useful yet incomplete proxy for human raters" (§5). Combining imperfect persona ratings with biased human samples gives "statistically valid system quality estimates" (Abstract). Their evidence is the coverage results above, together with the proof of Theorem 3.1. ^v1
- **The authors: the assumptions still bind.** "While our framework relaxes the MCAR assumption imposed by existing estimation frameworks, it also imposes assumptions — e.g., no concept drift — on the evaluation process" (§6). ^v2

## Summary

The paper is about evaluating generative-AI systems with human ratings when the raters and outputs that are available differ from the deployment population. For example, crowdworkers may skew young, or may opt out of rating disturbing content. Earlier ways of stretching scarce human labels with cheap LLM-judge labels, such as prediction-powered inference, assume the human sample is random. When it is not, their confidence intervals badly under-cover.

The authors adapt doubly robust estimation from causal inference to this problem. An outcome model, which uses persona-prompted LLM ratings as an extra feature, is combined with a reweighting model for covariate shift and selective dropout. A "Riesz loss" learns the combined weight directly, which helps in high-dimensional text spaces. Under standard causal assumptions the estimator's intervals are asymptotically valid if either model is good enough, in the product-of-errors sense.

In tests the estimator covered the truth much more often than PPI++ or RePPI. It reached near-nominal coverage on the fully synthetic data but not on the semi-synthetic sets (0.93 and 0.86).

This is a building block for credible safety and helpfulness evaluations of deployed systems: how to report "how harmful do real users find this?" from skewed rater pools and imperfect LLM judges. It is not evidence that LLM personas reproduce real people's judgments: the persona-human correlations on DICES were 0.23–0.52.

## Key numbers

- Average coverage (Figure 4): DR (Riesz) 1.00, 0.93 and 0.86; DR (Classical) 0.85, 0.82 and 0.32; RePPI 0.56, 0.66 and 0.40 (Synthetic, PRISM, DICES).
- 40 trials per setting (§4.3).
- DICES: 300 conversations × 25 human ratings. PRISM: 1,000 conversations with 50 GPT-5 ratings per item as ground truth (§4).
- Persona-human correlation on DICES: ensemble 0.52, Claude Haiku 0.47, GPT-5 0.43, GPT-4o Mini 0.23 (Figure 5).

## Methods and limits

- Two of the three test settings use synthetic ground truth: fully synthetic data, and PRISM ratings generated by GPT-5. Only DICES uses real human ratings, and its sampling bias is induced artificially.
- Validity rests on no concept drift and on ignorability given measured covariates. If raters drop out because of how they would have rated an item, the method does not correct it.
- Coverage is asymptotic. In finite samples it was below 95% on PRISM and DICES.
- The target is system-quality parameters (means, variances, quantiles of ratings), not causal effects of interventions on people.
