---
type: "source"
kind: "paper"
title: "Comment on Cooke's classical method"
author: ["Clemen, Robert T."]
issued: "2008-05"
publisher: "Reliability Engineering & System Safety"
link: "http://dx.doi.org/10.1016/j.ress.2008.02.003"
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
doi: "10.1016/j.ress.2008.02.003"
---

# Comment on Cooke's classical method

## Provenance
Read the [author-hosted journal article](https://people.duke.edu/~clemen/bio/Published%20Papers/40.Comment-RESS-08.pdf), especially §§3–4, following citations in Colson and Cooke (2017). DOI helper verified the bibliography.

## Who is behind it
Duke Fuqua decision analyst Robert Clemen researches forecast aggregation; supported by NSF SES-0317867. An independent methodological critic who acknowledges Cooke's data/software assistance.

## Facts
- Leave-one-out reweighting used 14 datasets; "These 14 are not a random sample" (§3, p. 762). As of 2008; original reanalysis of the TU Delft collection, selected for topic/sample-size variety. ^f1
- Combined-score differences between performance weighting and equal weighting were nonsignificant: "Wilcoxon" p=0.48 (§3, p. 762). As of 2008; original analysis. ^f2
- On median proximity to realizations, performance weighting wins four studies; three tie (§3, p. 764). The paper calls this a "simple, scale-free method"; it is distinct from the classical model's own combined score. As of 2008; original analysis. ^f3

## Views
- Clemen finds equal weighting competitive outside the fitting sample and asks for all available datasets and other scoring metrics (§4, pp. 764–765). His proposed mechanism is that averaging reduces location errors and excessive confidence. ^v1

## Summary
Clemen challenges both incentive claims for individual elicitation questions and the use of fitting data to establish aggregation performance. His held-out-seed exercise finds no significant combined-score advantage for performance weighting, and greater variability. Later [[Cross validation for the classical model of structured expert judgment]] gives stronger support on a larger dataset and a different training/test comparison. Neither tests whole-system accident probabilities.

## Key numbers
- 14 convenience-sampled studies; p=0.48 for combined-score comparison (§3).

## Methods and limits
Each held-out seed is predicted by a different reweighted combination. The sample covers fewer than a third of available studies. Read the later methodological debate alongside this result.
