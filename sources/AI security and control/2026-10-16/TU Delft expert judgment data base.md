---
type: "source"
kind: "paper"
title: "TU Delft expert judgment data base"
author: ["Cooke, Roger M.", "Goossens, Louis L.H.J."]
issued: "2008-05"
publisher: "Reliability Engineering & System Safety"
link: "http://dx.doi.org/10.1016/j.ress.2007.03.005"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Validation of quantitative risk assessments"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
doi: "10.1016/j.ress.2007.03.005"
---

# TU Delft expert judgment data base

## Provenance
Authors' journal copy read from [Cooke's website](https://rogermcooke.net/rogermcooke_files/RESS3860-TUDdatabase.pdf), especially §§2–4; found through the classical-model validation literature. Bibliography verified by DOI helper. Full-text copy unavailable: its cover prohibits "reproduction and distribution" and posting to third-party websites.

## Who is behind it
Cooke, at Resources for the Future/TU Delft, developed the classical model; Goossens worked in Delft safety science. This is a practitioner/developer evaluation of their own method and database, not independent validation. Applications were professionally commissioned.

## Facts
- The collection covers "45 expert panels" (abstract, p. 657), generally using domain questions with known subsequent realizations. As of 2006; original database synthesis, not 45 accident-rate observations. ^f1
- Performance weighting strictly beats equal weighting and the best expert in 27 cases and coincides with the best expert in 15 (§3, p. 662). This is an in-sample comparison of the "combined score" (§3): weights and performance use the same calibration questions. As of 2006; original analysis. ^f2
- A property-rent case checked predictions against rents retrieved "After one year" (§4.1, p. 668); the space-debris example instead illustrates unsuccessful seed selection (§4.5, p. 671). Original examples; underlying case reports not separately read. ^f3

## Views
- Cooke and Goossens say persistence of calibration differences beyond seeds is unresolved (§4, pp. 667–668); their support is empirical rather than a theorem that weighting always wins. ^v1

## Summary
The classical model weights elicited distributions using statistical accuracy on seed questions and informativeness. Its 45-panel collection supports a method of testing expert uncertainty, while chiefly measuring performance on the questions used to set the weights. That is weaker evidence than predicting unobserved target outcomes. The paper supplies examples of robustness checks and badly chosen seeds; follow its debate through [[Comment on Cooke's classical method]] and [[Cross validation for the classical model of structured expert judgment]].

## Key numbers
- 45 panels; 27 strict combined-score wins and 15 ties with the best expert (§3, p. 662).

## Methods and limits
Seed variables span disparate domains. Calibration scores are goodness-of-fit p-values, not catastrophic-risk probabilities. This record does not establish calibration of complete engineered-system safety cases.
