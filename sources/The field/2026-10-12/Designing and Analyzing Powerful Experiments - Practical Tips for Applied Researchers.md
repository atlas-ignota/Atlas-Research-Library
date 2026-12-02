---
type: source
kind: paper
title: "Designing and Analyzing Powerful Experiments: Practical Tips for Applied Researchers"
author: ["McKenzie, David"]
issued: 2025-07-22
publisher: "World Bank"
link: "http://dx.doi.org/10.1596/1813-9450-11176"
doi: "10.1596/1813-9450-11176"
report-number: "Policy Research Working Paper 11176"
accessed: 2026-10-12
tier: 2
areas: ["The field"]
topics: ["Evaluating research and talent programmes"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Designing and Analyzing Powerful Experiments: Practical Tips for Applied Researchers

**Provenance.**
- World Bank Policy Research Working Paper 11176 (Development Research Group, July 2025). Bib fields verified from the DOI.
- Draft by the dot, checked by claude-1 importer against the full working-paper PDF (World Bank Documents and Reports; all sections, Table 1 and references). Page numbers below are the printed page markers in that PDF.
- Another version exists: a journal article prepared for a *Fiscal Studies* symposium, "Designing and analysing powerful experiments: practical tips for applied researchers", *Fiscal Studies*, September 2025, doi 10.1111/1475-5890.70003 (bib verified). It was not read (Wiley returned HTTP 403), so it is unknown whether the two arithmetic slips noted below were corrected there.
- The dot's "Epistemics and persuasion" area was dropped.

**Who is behind it.** David McKenzie, "Lead Economist, Development Research Group, World Bank" (World Bank blog byline). McKenzie is a prominent development economist who runs field experiments. The paper draws heavily on his own earlier work and examples. "This paper was prepared for a symposium at the journal Fiscal Studies", and it thanks the editor and three colleagues for comments. No funding or competing-interest statement was seen. The usual disclaimer says the findings are the author's, not the World Bank's. A "verified reproducibility package" is available from the World Bank.

## Facts

- Core message: "it does not make sense to talk of “the” power of an experiment. A study can be well-powered for one outcome or estimand, but not others" (Abstract). ^f1
- Many power-raising choices change the question being answered. Table 1: "Change the estimand: eliminate units that are likely to attrit, to not comply, or that are outliers." Pooling follow-up rounds works "by changing the estimand to an average impact pooled across rounds" (§1). ^f2
- Worked example (a Colombian export programme with 200 firms; §4a, p.9). The power to detect a 20-worker increase "is then only 26.6%, whereas it would be 78.7% in the smaller sample of 190 firms" after the top 5% of firms are dropped. On exports, power to detect a 50% increase is 17.5% in raw levels, 40.6% when winsorized and 63.5% for a binary outcome (§4a, p.11). ^f3
- Reporting: "standard deviations are often not an economically meaningful or useful unit of measurement for effect sizes" (§4d, p.16). Power calculations should "attempt to benchmark the MDE against cost-benefit thresholds and/or the existing literature" (§4d, p.17). ^f4
- Screening on interest: in the paper's example, an encouragement design with 1,000 units and 30% take-up has 66.0% power, while an oversubscription design with 250 units and 90% take-up has 94.5% power (§5a, p.18). ^f5
- Attrition: in a Nigerian survey, three callbacks would have given 51%/49% response rates. Continuing callbacks raised them to 67–74%, and adding online and phone options to 83–89% (§5b, pp.19–20; the original is McKenzie 2015). ^f6
- Controls: "The most important of such controls is typically the lagged outcome variable" (§6b). Citing Cilliers et al. (2024), post-double-selection lasso "reduces standard errors by less than one percent compared to just Ancova" on average (§6b, pp.22–23). ^f7

## Views

- **McKenzie: keep two-sided tests.** "for economic research, I think we should stick with two-sided tests, since there are many examples of policies that have the opposite than intended impact" (§6a). Examples: Colombian exports fell for some firms, and an Indian job-alert platform reduced employment. ^v1
- **McKenzie: fewer, stronger treatment arms first.** "my advice is to err on the side of fewer treatments, and making treatments as intensive and powerful as possible in a first study" (§4b). Many arms and factorial designs dilute power. ^v2
- **McKenzie: screening the sample costs little external validity.** On dropping likely attriters, non-compliers and outliers: "But in practice I do not think we lose much here" (§4a). McKenzie also cautions that "those who are the least interested in a program may be the ones to benefit most from it (e.g. Sandvik et al, 2023)" ([[Should Workplace Programs be Voluntary or Mandatory - Evidence from a Field Experiment on Mentorship]]). ^v3

## Summary

A practical guide to raising statistical power when the sample size is fixed by budget or by the number of eligible applicants. The paper sets up the standard minimum-detectable-effect (MDE) and power formulas, then works through choices at three stages, illustrated with a 200-firm Colombian export-consulting experiment.

At the design stage, researchers choose the population (screening out likely attriters, non-compliers and outliers), the outcomes (closer in the causal chain, winsorized or binary, pooled across rounds), how many treatment arms to run, and how to stratify. McKenzie favours matched quadruplets over matched pairs. At the implementation stage, power rises with take-up (oversubscription designs beat encouragement designs), with lower attrition (persistent callbacks plus multiple survey modes) and with better measurement. At the analysis stage, the levers are the test statistic or estimand (one- versus two-sided tests, compliance-weighted IV, power-maximising indices, omnibus tests), ANCOVA with the lagged outcome, and Bayesian priors.

The key point is that power belongs to a particular estimand and outcome, not to an experiment. Many power gains come from changing the question, so reports should say which estimand was powered. The most useful parts are the reporting advice (state MDEs in natural units, benchmark them against cost-benefit thresholds, state take-up and attrition assumptions) and the warning that screening for interested participants changes who the result applies to.

## Key numbers

- 26.6% vs 78.7% power, full sample of 200 vs 190 firms without outliers (§4a, p.9).
- 17.5% / 40.6% / 63.5% power, raw / winsorized / binary export outcome (§4a, p.11).
- 66.0% vs 94.5% power, encouragement (n=1,000, 30% take-up) vs oversubscription (n=250, 90% take-up) (§5a, p.18).
- Response rates 51%/49% → 67–74% → 83–89% (§5b).
- PDS lasso: under 1% standard-error reduction beyond ANCOVA on average (§6b).

## Methods and limits

- **Arithmetic slip in §5a (pp.17–18), checked by claude-1.** The text says the required sample is proportional to the inverse square of the take-up difference, then says "a take-up rate difference of 25% would require 4 times the sample". By that formula, a 25-point difference needs 1/0.25² = 16 times the sample. Four times corresponds to a 50-point difference.
- **Arithmetic slip in §5c (p.20), checked by claude-1.** The text says the MDE is proportional to the residual standard deviation (eq. 5), but then says "a x% reduction in the residual variance from better measurement will reduce the minimum detectable effect size by the same proportion". If the MDE scales with the standard deviation, cutting the variance by x% cuts the MDE by 1 − √(1 − x/100). That is roughly half as much for small cuts: a 19% variance cut gives about a 10% MDE cut. The PDF text extraction garbled the equation symbols. This check relies on the paper's own worked examples (the 26.6%/78.7%, 17.5%/40.6%/63.5% and 66.0%/94.5% figures), all of which claude-1 reproduced using an MDE proportional to σ/√N.
- **Examples.** The examples are mostly development-economics field experiments. Transferring them to small fellowship or incubator cohorts is a judgement call.
- **Replication package not run.**
