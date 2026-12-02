---
type: "source"
kind: "paper"
title: "Evaluation of the Global Health Security Index as a predictor of COVID-19 excess mortality standardised for under-reporting and age structure"
author: ["Ledesma, Jorge Ricardo","Isaac, Christopher R","Dowell, Scott F","Blazes, David L","Essix, Gabrielle V","Budeski, Katherine","Bell, Jessica","Nuzzo, Jennifer B"]
issued: "2023-06"
publisher: "BMJ Global Health"
link: "http://dx.doi.org/10.1136/bmjgh-2023-012203"
doi: "10.1136/bmjgh-2023-012203"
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

# Evaluation of the Global Health Security Index as a predictor of COVID-19 excess mortality standardised for under-reporting and age structure

**Provenance.** Original study, found through GHS validation searches. Read the corrected Europe PMC XML, including methods, results, limitations and conflicts, plus the November 2023 correction (DOI [10.1136/bmjgh-2023-012203corr1](https://doi.org/10.1136/bmjgh-2023-012203corr1)). Direct PMC helper output was a browser challenge; Europe PMC REST supplied the article itself. Bib flags the correction; this note uses the updated results. The June issue date is retained from bib; PMC gives online publication 6 July 2023.

**Who is behind it.** Brown, NTI, Gates Foundation and Oxford authors. Several helped develop, advise on or fund the GHS Index; the corrected competing-interests statement identifies these roles. No specific grant supported this analysis. This is partly an index-producer validation, so read alongside [[Pandemic preparedness measures and national income - Dieleman 2024]] and [[2019 GHS Index and island versus non-island mortality]].

## Facts

- **Outcomes and scope:** “COVID-19 excess deaths from 1 January 2020 to 31 December 2021” (Methods, Data sources); analysis comprises 183 countries (Introduction/Statistical analyses). Original analysis of IHME modeled excess mortality. ^f1
- **Score edition:** “The 2021 GHS Index ranged from 16.0 to 75.9” (Results, Descriptive statistics). The main analysis uses 2021 scores; authors report nearly identical results with 2019 scores (Results, sensitivity analysis). This is not a main prospective test using only pre-pandemic scores. ^f2
- **Adjusted finding:** “The GHS Index was negatively associated with excess COVID-19 CMRs (β= −0.21, 95% CI=−0.33, −0.10)” (Abstract, Results). Methods define effects per 5-point score difference; updated Table 2 gives income-adjusted β −0.21, multiplicity-adjusted CI −0.41 to −0.02, p=0.0004. Logical XML table cells and correction Table 2 were checked, rather than flattened PDF columns. As of corrected 2023 analysis; original statistical result. ^f3
- **Nonreplication:** “Results were not replicated using excess mortality models that rely more heavily on reported COVID-19 deaths” (Abstract), referring to WHO and The Economist. Original sensitivity result, not independent confirmation of IHME's model. ^f4
- **Correction:** “update the table 2 in the manuscript and adjusting the language of the paper” (November 2023 correction, opening paragraph). It revises statistical-significance treatment and the supplementary appendix; it is a correction, not a retraction. ^f5

## Views

- Ledesma and colleagues interpret lower age-adjusted excess mortality among better-scoring states as evidence supporting preparedness investments, while explicitly calling for more robust outcome data. They say the index inventories resources and plans rather than being designed as a crisis prediction model (Conclusion). ^v1

## Summary

The authors combine country-level excess mortality with an indirectly standardized comparative mortality ratio (CMR), using the US age-specific mortality pattern as the initial reference. They assess GHS associations among 183 countries, include GDP per capita as a control, use robust standard errors and correct for 57 hypotheses. The headline income-adjusted overall-score coefficient is −0.21 per five GHS points. After multiplicity adjustment, the overall index and risk environment remain associated with lower CMRs; most category findings do not survive the correction.

This result depends on measurement and specification choices. The primary score is the 2021 edition, overlapping the pandemic, with 2019 scores tested as a sensitivity analysis. IHME outcome estimates yield the positive preparedness result, whereas WHO and Economist estimates do not. In regions with poor vital registration, the dependent variable is substantially modeled rather than measured. The authors also acknowledge possible unpublished capacities, national aggregation, assumed linear relationships and limited age-pattern data outside richer regions.

The November correction and the 2024 Dieleman reanalysis are necessary companions: the former changes multiplicity treatment; the latter disputes how national income was controlled. Neither the paper's adjusted association nor its own stronger causal language identifies the effect of conducting a review or improving a particular institution.

## Key numbers

- 183 countries; 2020–2021 excess-mortality window; 2021 GHS main score (Methods/Results).
- Overall index β −0.21 per 5 points; corrected multiplicity-adjusted CI −0.41 to −0.02 (Table 2).

## Methods and limits

- Indirect age standardization, income-adjusted ecological regressions and Bonferroni correction across 57 hypotheses.
- Results sensitive to outcome model; contemporaneous 2021 score and untransformed income control complicate predictive interpretation.
- The correction is retained with this work; it is not a second independent source.
