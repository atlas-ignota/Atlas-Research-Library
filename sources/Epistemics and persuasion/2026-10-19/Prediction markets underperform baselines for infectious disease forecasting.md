---
type: "source"
kind: "paper"
title: "Prediction Markets Underperform Simple Baselines For Infectious Disease Forecasting"
author: ["Dudley, Carson","Magdaleno, Reiden"]
issued: "2026-05-11"
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.11220"
arxiv: "2605.11220"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Prediction market accuracy and aggregation"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Prediction Markets Underperform Simple Baselines For Infectious Disease Forecasting

**Provenance.** Open preprint found during cross-domain market-accuracy searches; all seven substantive pages read. The arXiv-ID bib call returned HTTP 429; a sequential DOI-form lookup verified the same title and authors. Submitted 11 May 2026; PDF title page dated 13 May. The note preserves inconsistencies in the first version.

**Who is behind it.** Dudley and Magdaleno write on infectious-disease forecasting and cite their own related forecasting work. The read manuscript supplies no institutional affiliation or funding declaration; no platform affiliation was verified. This is an early preprint, not an established replicated benchmark.

## Facts
- The flu analysis has 16 weekly cumulative U.S. hospitalization-rate markets from January–May 2026: "covering 16 markets" (§2, p. 3). Prices are reconstructed at hourly fidelity, scored across the lifetime and matched to the same CDC quantity after converting FluSight forecasts into market bins. Original analysis, May 2026. This is a small selected disease set, not Polymarket's overall accuracy. ^f1
- Flu market mean multiclass Brier was 0.154 and mean negative log score 0.243 (§3.1, pp. 3–4). The ensemble mixture optimizing these two rules puts "zero weight on the prediction market" (p. 4). CRPS instead has optimum 82% FluSight / 18% market, scoring 1.873 versus 1.885 for FluSight alone; authors regard the gain as possibly sampling noise. Original sample analysis, May 2026. ^f2
- The first flu market assigns 7.84% probability to already impossible cumulative-count bins, illustrated by "below the most recent observed cumulative count" (§4, p. 5). Original diagnostic, early 2026; this is probability mass, not a proportion of traders or dollar volume. ^f3

## Views
- Dudley and Magdaleno conclude these thin disease markets are weaker than the FluSight ensemble and measles statistical baselines. They propose low participation and failure to respect cumulative-count constraints as explanations, without a randomized test of either mechanism. They recommend caution about market signals in this domain. ^v1

## Summary
The paper compares Polymarket prices with professional-model ensembles and a simple univariate baseline on the same infectious-disease targets. It reconstructs influenza range-bin prices and measles threshold contracts into probability distributions, then maps forecasts from other systems to those same bins. Evaluation uses multiclass Brier, negative log score and CRPS, rather than comparing binary winner accuracy with continuous count error. Sixteen influenza markets produce mean Brier 0.154 and log score 0.243 (§3.1). The FluSight ensemble wins, and fitting a mixture on the same full sample gives no market weight under those two rules. The CRPS result has a small positive market weight and negligible improvement, so the abstract's sweeping no-complementarity language needs that qualification.

The time comparison is asymmetric: market scores average every available snapshot, including later information, whereas expert forecasts start at their scheduled submission date. The authors argue this favors markets. It is still not a clean fixed-lead comparison. In addition, the sample is small and the blend weight is fitted and assessed on the same events. The manuscript contains unresolved internal inconsistencies: flu prose says seventeenth percentile on both scores while Figure 1 says fourteenth and twenty-third; methods describe measles May 2025–April 2026 while results describe January–April 2026. These defects warrant checking the data or a corrected revision before using fine numerical rankings.

## Key numbers
- Flu: 16 markets; mean multiclass Brier 0.154 and negative log score 0.243 (§3.1, pp. 3–4).
- CRPS blend: 1.873 versus ensemble-only 1.885, at 18% market weight (p. 4).

## Methods and limits
- Multiclass Brier sums over bins and is not directly interchangeable with binary mean Brier from Kalshi/AIA studies.
- Later market snapshots versus earlier expert submissions; small samples; mixture optimized on full sample; no causal identification of low volume.
- Contradictory flu rank captions and measles date windows are uncorrected in the read v1. Do not adopt a precise percentile or measles-market denominator from this version.
