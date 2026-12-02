---
type: "source"
kind: "paper"
title: "Exploring Decentralized Prediction Markets: Accuracy, Skill, and Bias on Polymarket"
author: ["Reichenbach, Felix","Walther, Martin"]
issued: "2025"
publisher: "Elsevier BV"
link: "https://doi.org/10.2139/ssrn.5910522"
doi: "10.2139/ssrn.5910522"
accessed: "2026-10-19"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Prediction market accuracy and aggregation"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Exploring Decentralized Prediction Markets: Accuracy, Skill, and Bias on Polymarket

**Provenance.** Read the author-uploaded [March 3, 2026 edition](https://www.researchgate.net/publication/398660802_Exploring_Decentralized_Prediction_Markets_Accuracy_Skill_and_Bias_on_Polymarket_December_2025) through a reading sub-agent. Methods, accuracy and discussion inspected. Helper downloads were blocked. Bib verifies the work; later SSRN abstract describes a larger sample and is not substituted for this edition.

**Who is behind it.** Academic researchers at TU Berlin and German International University. Exploratory observational work, not a regulator or platform audit; no funding declaration verified in this edition.

## Facts
- Dataset: 124.5m API records, approximately 974,000 traders and 68,000 markets, November 2022–September 2025 (§3.1, p. 9). Tennis comparison: "492 markets with 984 outcomes" through August 2025 (§4.2, p. 17). Original analysis, March 2026 edition; records count both transaction sides. ^f1
- Scoring uses "mean absolute difference between the implied probability and the outcome (0 or 1)" (p. 18). At match start, Polymarket MAE is 0.372 versus Bet365 0.3801 and Pinnacle 0.3836; market prices are closer in 69.9% of games (p. 20 prose). Original matched-tennis analysis; not Brier. ^f2

## Views
- Authors judge these tennis prices slightly more accurate than bookmaker probabilities, with lifecycle calibration distortions elsewhere (pp. 13–20). ^v1

## Summary
Calibration uses ten lifecycle intervals, last-ten-trade averages and fifty equal-size probability groups. The tennis test manually checks match starts and normalizes bookmaker overround. This supports a narrow matched-target comparison, with uncertainty about generalization.

## Key numbers
- Tennis N=492; start-time MAE 0.372 (pp. 17–20).

## Methods and limits
- Lifecycle intervals differ from fixed calendar leads. Infrequent early traders may be missing. Calibration's eligible-market count is not separately established. October 2026 DOI 7552098 is a separate unresolved lead; same-work status was not verified.
