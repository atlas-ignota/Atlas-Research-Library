---
type: "source"
kind: "paper"
title: "Global Health Security Index and COVID-19 pandemic mortality 2020–2021: a comparative study of islands and non-islands across 194 jurisdictions"
author: ["Boyd, Matt","Baker, Michael George","Wilson, Nick"]
issued: "2025-12"
publisher: "BMJ Open"
link: "http://dx.doi.org/10.1136/bmjopen-2025-107918"
doi: "10.1136/bmjopen-2025-107918"
accessed: "2026-10-17"
license: "CC BY-NC 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["National preparedness reviews and safety-outcome validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Global Health Security Index and COVID-19 pandemic mortality 2020–2021: a comparative study of islands and non-islands across 194 jurisdictions

**Provenance.** Original cross-sectional study, found through later citations of the GHS validation dispute. Read methods, results, discussion and limitations in Europe PMC XML. Bib gives December 2025 issue date; the publisher/PMC copy is the work read.

**Who is behind it.** Matt Boyd at Adapt Research and Michael Baker/Nick Wilson at the University of Otago study pandemic prevention and health policy. No specific grant or competing interests declared. The authors favor strengthened preparedness and border biosecurity, a policy stance separate from the empirical results.

## Facts

- **Predictor timing and scope:** “194 jurisdictions with 2019 GHS Index scores” (Abstract, Setting). Outcomes are age-standardized cumulative excess mortality in 2020–2021; original 2019 scores are used in the main models, unlike studies primarily using 2021 scores. ^f1
- **Non-island association:** “β=−0.046, (SE=0.013, 95% CI: −0.071 to −0.020)” with p=0.000683 and n=128 (Results, Multivariable analyses, model 3). Original regression result after controlling for GDP PPP and corruption; the outcome is cube-root transformed mortality, so β is not raw deaths per capita. ^f2
- **Island comparison:** “but not in island jurisdictions (β=0.012, p=0.734)” (Abstract, Results). As of the 2020–2021 outcome comparison; original null estimate. The total 194 is dataset coverage, not the complete-case sample of every regression. ^f3
- **Nonlinearity:** “from a starting excess mortality of 100 per 100 000, a +10-point shift in overall GHS Index score is associated with −26.7 per 100 000 mortality reduction” (Results, description of Figure 1). Original model illustration, not an observed intervention benefit; the starting value matters because the model is nonlinear on the raw scale. ^f4
- **Limited causal claim:** “this was a correlation study and we cannot infer causation” (Study strengths and limitations). Original design limit. ^f5

## Views

- Boyd, Baker and Wilson interpret the non-island association as supporting use of a revised GHS Index for preparedness investment, and propose better measurement of border biosecurity and exclusion/elimination capacity for islands. They acknowledge that their all-jurisdiction association disappears after correcting several weaknesses of earlier models (Discussion). ^v1

## Summary

The study revisits whether pre-pandemic GHS scores were associated with subsequent excess mortality, distinguishing islands from non-islands. It uses 2019 scores, purchasing-power-parity income, log-transformed GDP, cube-root-transformed age-standardized excess mortality and a corruption control. Models step through changes to earlier specifications, and the authors apply multiplicity corrections in a hierarchical analysis.

The main favorable result occurs in non-islands: model 3 includes 128 complete cases, with β −0.046 on the cube-root mortality scale, p=0.000683. The corresponding island association is nonsignificant. The result does not support a uniform global predictive relationship. A model illustration associates ten additional GHS points with 26.7 fewer deaths per 100,000 only at a specified starting mortality of 100 per 100,000; that is a conditional statistical illustration, not a causal yield from raising a score.

The authors explicitly distinguish their analysis from the 2022 Lancet null study: they combine infection and fatality into excess mortality, use fewer pre-standardizations and split geographical groups. Data availability sharply reduces samples when trust controls are added. Island definitions are heterogeneous, model-based death estimates remain uncertain, and score categories do not identify the effect of reviewing a regulator or implementing recommendations. The paper provides a useful later, partly favorable result while preserving the limits and contradictions of the validation literature.

## Key numbers

- 194 jurisdictions in the scored dataset; main non-island model n=128 (Setting/Results).
- Non-island β −0.046, p=0.000683; island β 0.012, p=0.734 (Results/Abstract).

## Methods and limits

- Ecological regression with prespecified score timing, transformations and control variables; geography and complete-case selection matter.
- Full-model explained variance is not the fraction uniquely explained by GHS; no score-only R² is inferred here.
- No causal estimate of peer review, capacity investment or border policy.
