---
type: source
kind: paper
title: "Forecasting Social Science: Evidence from 100 Projects"
author: ["DellaVigna, Stefano", "Vivalt, Eva"]
issued: 2025-11
publisher: "National Bureau of Economic Research"
link: "http://dx.doi.org/10.3386/w34493"
doi: "10.3386/w34493"
report-number: "NBER Working Paper 34493"
accessed: 2026-10-12
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["LLM simulation of human research subjects"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Forecasting Social Science: Evidence from 100 Projects

**Provenance.**
- An economics working paper. The bibliographic record is the NBER version (w34493, November 2025, per `bib`). `bib` also lists an accepted version on SSRN (doi 10.2139/ssrn.5795725).
- **Quotes and page numbers come from the authors' revised version dated "April 9, 2026"** (https://sdellavi.com/pdf/DellaVignaVivaltSSPP_paper.pdf). Its pagination may differ from the NBER PDF, which was not read.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the main text (§§1–8), the acknowledgements and Table 1, and checked every quote. The appendices and code were not examined.

**Who is behind it.**
- Stefano DellaVigna (UC Berkeley) and Eva Vivalt (University of Toronto). They run the Social Science Prediction Platform (SSPP) whose data they analyse: the SSPP was created "along the lines advocated in DellaVigna et al. (2019)", the authors recruited its forecaster panel themselves, and they thank SSPP staff.
- Funding: "We acknowledge gratefully funding from the Alfred P. Sloan Foundation, the Founders’ Pledge, Open Philanthropy, and another anonymous foundation". The SSPP itself is "currently funded by the Alfred P. Sloan Foundation".
- Seminar audiences included FRI. Philip Tetlock and Barbara Mellers are among those thanked.
- The platform's operators are assessing the value of the platform's own forecasts, so they have an interest in forecasting looking useful. They report unflattering results as well, such as unshrunk forecasts losing to a constant.

## Facts

- Data: "all 100 projects posted on the Social Science Prediction Platform from 2020 to 2024, which received 53,298 forecasts in total, including 66 projects for which we have results" (Abstract). There were 1,482 key questions and 4,721 forecasters (§2). Original. ^f1
- Selection: "the SSPP sample is not a representative sample". In "26 percent of cases the authors do not know the results of the study when posting the project", which means most posting authors already knew their results (§2, p. 6). ^f2
- Treatment-effect sample: 43 projects (29 RCTs and 14 lab or online experiments), "with 15,981 total forecasts placed on 436 key questions" (§3, p. 8). ^f3
- Overestimation: "The average treatment effect is 0.101 standard deviations", while "The average (median) forecast is 0.178 (0.100) standard deviations" (§3, p. 8). ^f4
- Signal: on 274 key questions with at least 20 forecasts, results regressed on average forecasts give "a regression slope of 0.453 (s.e. of 0.128), and an R-squared of 0.173" (§3, p. 9). ^f5
- Crowds: averaging 5 forecasts is "23.3 percent higher" in accuracy than a single forecast, rising to 27.1% (10 forecasts) and 29.2% (20) (§4.2, p. 11). ^f6
- Expertise: faculty "have a 17.1 percent higher accuracy than non-academics (p = 0.001)". Subfield expertise adds nothing: "there are no significant differences in accuracy when forecasters are predicting outside their field, in their field of expertise, or further in their subfield of expertise" (§4.3, pp. 12–13). ^f7
- Confidence: the high-confidence group "has a 16.2 percent lower accuracy (p = 0.004)" (§4.3, p. 14). With forecaster fixed effects the sign flips (not significant): "the perverse effect of confidence comes from persistent overconfidence" (§4.4, p. 16). ^f8
- Persistent skill: out-of-sample relative accuracy regressed on in-sample accuracy gives "a coefficient of 0.469 (s.e. of 0.057)". The top third is "33.3 percent" more accurate out of sample than the bottom third (§4.5, pp. 16–17). ^f9
- Shrinkage is essential: a constant forecast at the mean effect has an MSE "8.9 percent lower than the MSE associated with the re-centered wisdom-of-crowd forecast". A shrunk forecast reaches "an MSE of 0.0468, 10.4 percent lower than the constant forecast" (§5, p. 18). The weight on the crowd is about 0.4 (§1). ^f10
- Power: implied average cell size is 2,330, and "the actual average statistical power is 0.440". Using the optimal forecasts would give "an average sample size of 5,116 and a statistical power of 0.647" (§7, pp. 21–22). This is a counterfactual calculation. ^f11

## Views

- **DellaVigna and Vivalt: forecasts are informative but must be shrunk.** "In short, the forecasts contain a significant amount of information that could be used for study design" (§8). The authors recommend shrunk crowd averages that overweight forecasters with better track records, and using them to set power and choose treatment arms (§§5, 7). ^v1
- **The authors: high confidence signals overconfidence.** They "speculate" that predicting effect levels (as opposed to rankings) is "an example of the Dunning-Kruger effect" (§6). They flag this as conjecture. ^v2
- **The authors: AI tools are the next test.** "forecasts do not currently benefit from AI tools that are likely to be of help in the future", and the performance of these tools should be measured as they develop (§8). ^v3

## Summary

The SSPP collects predictions of research results before they are known. This paper pools its first 100 projects. Forecasters on average overestimate effect sizes, predicting 0.18 SD against 0.10 SD actual. Yet their average forecast correlates with the true effect. Academics beat non-academics, but field or subfield experts do no better than other academics. Confident forecasters are worse, because some people are persistently overconfident. Accuracy also persists across projects, so "superforecasters" of research results exist.

The practical lesson is statistical. A raw crowd average does worse than simply guessing the historical mean effect. A crowd average shrunk toward the mean (weight about 0.4) beats that guess by about 10%, and weighting better forecasters adds a few percent more. Used in power calculations, such forecasts would have raised the average power of the RCTs studied from 0.44 to about 0.65, at the cost of roughly doubling sample sizes.

The paper is a calibration benchmark for expert judgement about intervention effects. Expert enthusiasm overstates effects, domain specialism does not help, and the right use of forecasts is shrunk and aggregated rather than taken at face value. It is related to [[Forecasting long-run causal effects]], which the paper cites as Bernard and Schoenegger (2024). It also bears on whether AI forecasters could take over this role (v3). Transfer to AI-safety interventions is untested.

## Key numbers

- 100 projects; 1,482 key questions; 53,298 forecasts; 4,721 forecasters; 66 projects with results (Abstract; §2).
- Average effect 0.101 SD (median 0.040) against average forecast 0.178 SD (median 0.100) (§3, p. 8).
- Predictive slope 0.453, R² 0.173 (§3, p. 9).
- Crowd gains 23.3% / 27.1% / 29.2% for 5 / 10 / 20 forecasts (§4.2).
- Faculty +17.1%; high confidence −16.2% (§4.3).
- Shrunk forecast MSE 10.4% below a constant forecast (§5).
- Power 0.440 actual against 0.647 with optimal forecasts and samples of 5,116 rather than 2,330 (§7).

## Methods and limits

- The projects are self-selected and over-represent development and behavioural economics. Most posting authors already knew their results.
- Effects are normalised to standard deviation units, with sign reversals and winsorising at 1.5 SD around the actual result. The authors check robustness to winsorising.
- Small internal inconsistencies in the April 2026 revision: "29 RCTs" (p. 8), "30 RCTs" (p. 9) and "44 RCTs with results" (p. 17); 436 and 437 key questions (p. 8).
- The power gains are counterfactual and need samples about twice as large, so they are not gains at fixed cost.
- Only point forecasts are elicited, mostly without full distributions.
