---
type: "source"
kind: "paper"
title: "Cross validation for the classical model of structured expert judgment"
author: ["Colson, Abigail R.", "Cooke, Roger M."]
issued: "2017-07"
publisher: "Reliability Engineering & System Safety"
link: "http://dx.doi.org/10.1016/j.ress.2017.02.003"
accessed: "2026-10-16"
tier: 1
areas: ["AI security and control"]
topics: ["Validation of quantitative risk assessments"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
doi: "10.1016/j.ress.2017.02.003"
license: "https://creativecommons.org/licenses/by-nc-nd/4.0/"
---

# Cross validation for the classical model of structured expert judgment

## Provenance
Read the open-access [journal PDF in Strathprints](https://strathprints.strath.ac.uk/60136/1/Colson_Cooke_RESS_2017_classical_model_of_structured_expert_judgment.pdf), especially abstract, §§2,4–9. DOI helper verified metadata; the PDF's explicit CC license supersedes the helper's generic TDM-license field for reproduction.

Cross validation for the classical model of structured expert judgment - Full text

## Who is behind it
Colson worked at the Center for Disease Dynamics, Economics & Policy/Strathclyde; Cooke at Resources for the Future, Strathclyde and Delft. Cooke developed the evaluated method. A valuable primary validation analysis with method-developer involvement, not an independent replication.

## Facts
- The study covers "33 professionally contracted Classical Model studies" (abstract), from 2006–March 2015 used panels of 4–21 experts and 7–17 calibration variables (§1, pp. 109–110). Original dataset update; heavy-overlap WHO/Montserrat panels excluded. ^f1
- The abstract says "True out-of-sample validation is rarely possible" (p. 109): the exercise withholds seed questions, rather than waiting for target risks to resolve. As of 2017; original methodological description. ^f2
- At 80% training-set size, performance weighting beats equal weighting on the "Out-of-Sample Validity Index" in 26/33 studies (abstract, §7, Table 2); the reported null tail probability is 0.001. This is a relative aggregation score, not a 26/33 rate of calibrated accident forecasts. Original analysis. ^f3
- Performance weighting incurs an "out-of-sample penalty" (abstract, §5): statistical accuracy is lower than equal weighting, about 75% of its value at the 80% split, while informativeness is roughly twice equal weighting once training sets reach half the seeds. Original analysis. ^f4

## Views
- Colson and Cooke favor performance weighting on the joint score, but recommend considering equal weighting when a particular study fails held-out validation (§9, p. 119). They identify good experts and adequate calibration questions as central. ^v1

## Summary
The paper updates the classical-model database and systematically partitions calibration variables into training and test sets. Its central favorable finding is about a combined score: performance-weighted pools generally give more informative distributions while retaining enough statistical accuracy to outperform equal weights overall. On statistical accuracy alone, equal weighting does better out of sample. Distinguishing these endpoints prevents the paper being cited as an unconditional calibration victory.

The proposed practical index uses 80% of seed questions to fit expert weights and the remainder to evaluate them. It wins in 26 of 33 studies. The study also reviews discrepant earlier findings, including Clemen's leave-one-out analysis and Eggstaff's larger cross-validation exercise; software errors, split conventions and changing test power complicate comparisons. It supports empirical checking of elicited inputs, while leaving transfer from seeds to novel target risks as a substantive assumption.

## Key numbers
- 33 studies, 2006–March 2015; 26/33 combined-score wins at 80% training, p=0.001 (abstract; Table 2).
- At that split, statistical accuracy about 75% of equal weighting; information roughly twice equal weighting for training fractions ≥50% (abstract; §5).

## Methods and limits
Cross-validation of known domain quantities, not validation of nuclear/AI catastrophic event frequencies. Table 2 extraction is flattened; headline values above also appear in prose/abstract, so no unverified cell alignment is relied upon. Optimized global weights only; item-specific weights were not tested. Authors note overlapping panels and code defects in earlier studies (§8).
