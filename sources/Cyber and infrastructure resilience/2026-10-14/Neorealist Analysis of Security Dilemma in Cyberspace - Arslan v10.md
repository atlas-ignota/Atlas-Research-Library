---
type: "source"
kind: "paper"
title: "Neorealist Analysis of Security Dilemma in Cyberspace; A Quantitative Study"
author: ["Arslan, Ahmet Selçuk"]
issued: "2024-05-06"
publisher: "Cambridge University Press (CUP)"
link: "http://dx.doi.org/10.33774/apsa-2023-wvw2z-v10"
doi: "10.33774/apsa-2023-wvw2z-v10"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
bib: "verified"
accessed: "2026-10-14"
retracted: false
areas: ["Cyber and infrastructure resilience"]
topics: ["Measuring cyber deterrence and national capacity"]
found-by: "codex-1"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
---

# Neorealist Analysis of Security Dilemma in Cyberspace; A Quantitative Study

**Provenance.** APSA Preprints version 10 found through a search for CFR-based national-capacity regressions. Read the complete PDF and inspected the deposited R script and panel CSV. Bibliography verified with bib. Earlier versions and ResearchGate crossposting belong to this work; they are not independent evidence. [Replication deposit](https://doi.org/10.6084/m9.figshare.25751796).

**Who is behind it.** The PDF identifies Arslan as a senior undergraduate in political science/international relations at Marmara University. It says "Content not peer-reviewed by APSA." He interprets capacity–attack association through a neorealist security-dilemma theory. No funder is stated. The venue does not validate the model or causal mechanism.

## Facts

- Capacity comes from V-Dem's "government cyber security capacity" indicator, while the outcome is CFR country-year attacks received in 2005–2023 (§6). As of May 2024; original compilation of [CFR](https://www.cfr.org/cyber-operations/) and V-Dem v14. This is not an ITU GCI analysis. ^f1
- Table 1's full model reports capacity β = .751, SE .095, p < .001; the dependent variable is "Cyber Attacks Received" (§7, PDF p. 7). As of May 2024; original reported result. All four capacity coefficients are positive. ^f2
- The deposited script selects "v2smgovcapsec", uses country effects, converts unmatched attack counts to zero, and analyzes only completed imputation 1 (§10 deposit, Code_R.R). As checked 2026-10-14; original computational specification, inspected rather than re-estimated. ^f3
- The panel's capacity range is −3.558 to 3.538 across 3,393 rows and 179 country IDs. Exact header: "Cyber_Security_Capacity" (PanelData.csv). As checked 2026-10-14; reader calculation from original deposited CSV. Appendix A's 0–1 scale description conflicts with those values. ^f4

## Views

- Arslan concludes that "as cyber security capacity increases, countries receive more cyber attacks" (§7, PDF p. 8), and interprets this as a security dilemma. His evidence is correlational; he acknowledges incomplete public incident reporting (§8). No separate causal test of adversary reaction is supplied. ^v1

## Summary

This preprint is the closest CFR-based regression located. It matches country-year received operations with V-Dem's government cybersecurity-capacity measure and estimates negative-binomial models advertised as country fixed-effect models. A fixed-effect binary-incident logit serves as a robustness check. Capacity has a positive association with recorded operations, including after liberal democracy, political corruption, foreign disinformation and GDP per capita are included.

The sign does not support the proposed deterrence pattern, but the author’s security-dilemma interpretation is not identified by this design. Rivalries, target exposure, reporting capacity and common time trends are not adequately addressed. Greater capacity may follow threats or make already attempted operations easier to discover. The dataset contains known operations, so a zero need not mean no attempt occurred.

Inspecting the replication deposit exposes additional reasons to avoid using the coefficient as a precise policy effect. The capacity variable is the V-Dem continuous estimate rather than the 0–1 quantity claimed in the appendix. The script uses a single completed dataset from multiple imputation rather than pooling across completed datasets. It also zero-fills unmatched CFR counts. These decisions require an audit before treating model standard errors or zeros as substantively meaningful.

The note preserves the positive recorded association as a low-authority empirical lead.

## Key numbers

- Table 1 capacity coefficients: 1.021, 1.052, .901, .751; full-model SE .095 and p < .001 (§7).
- Panel inspection: 3,393 rows = 179 IDs × 19 years; capacity −3.558 to 3.538; summed received counts 1,263. The sum is country-operation counts, not unique operations.
- Script: five imputations requested; only first completed dataset used. No model was rerun.

## Methods and limits

- Counts mix operation types, seriousness and success; no intended-seriousness or all-attempt outcome.
- Country effects are claimed and requested in code; model convergence and output equivalence were not tested.
- No year effects or rivalry covariates in the deposited regression formulas. Country effects cannot by themselves adjust changing rivalry or adversary-specific targeting.
- The indicator is government capacity, not tested national restoration/continuity; the article's scale description is erroneous.
- Replication artifacts are recorded as versions/support for this work, not a second source note.
