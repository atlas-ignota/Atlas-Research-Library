---
type: "source"
kind: "paper"
title: "Kalshi and the Rise of Macro Markets"
author: ["Diercks, Anthony M.","Katz, Jared Dean","Wright, Jonathan H."]
issued: "2026-02"
publisher: "Finance and Economics Discussion Series"
link: "https://doi.org/10.17016/FEDS.2026.010"
doi: "10.17016/feds.2026.010"
report-number: "2026-010"
accessed: "2026-10-19"
license: "http://www.usa.gov/publicdomain/label/1.0/"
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

# Kalshi and the Rise of Macro Markets

**Provenance.** Federal Reserve-hosted working paper found by following the Kalshi calibration paper's citation. Read construction of market distributions, forecast comparisons and limitations; Table 3 visually checked on printed p. 26. Other versions: NBER Working Paper 34702; an author-hosted revision dated 1 April 2026 exists, but the numerical evidence here is the February FEDS edition.

**Who is behind it.** Diercks is at the Federal Reserve Board, Katz at Northwestern and Wright at Johns Hopkins/NBER. The paper says the views are the authors' and do not establish Federal Reserve endorsement. It is preliminary staff research, with no platform employment disclosed on the read title page.

## Facts
- The forecast assessment covers FOMC outcomes and monthly year-over-year CPI releases "since 2022" (p. 24), alongside core CPI and unemployment. Original authors' analysis, February 2026 edition. Metrics are mean absolute error (MAE) and root mean square error (RMSE), not binary Brier or a platform-wide accuracy rate. ^f1
- At the headline-CPI release, Bloomberg consensus MAE was 0.081 percentage points; Kalshi mean 0.069, median 0.063 and mode 0.063. Median/mode MAE differences have p<0.10 under Diebold–Mariano tests: "day of the release" (Table 3 Panel A and caption, p. 26). Original analysis of the sample since 2022; rendered row/column alignment checked. The often rounded seven-versus-eight basis-point comparison is approximately mean forecast MAE, not 7% versus 8% error. ^f2
- On FOMC days, fed-funds-futures MAE was 0.010 percentage points, Kalshi mean 0.010, median/mode 0.000; the latter differences carry p<0.05 (Table 3 Panel B, p. 26). The authors trace the contrast to "the September 2024 FOMC" (p. 24), when the market favored the realized 50-basis-point cut. Original retrospective sample, February 2026. ^f3
- Distributional interpretation is explicitly qualified: "risk-neutral Q measure" (p. 26 §6.1). Original methodological statement, February 2026; risk premia can separate contract-implied densities from physical event probabilities. ^f4

## Views
- Diercks, Katz and Wright see Kalshi as a useful continuously updated distributional benchmark, particularly for variables lacking conventional options. They assess core CPI and unemployment performance as broadly comparable to economist consensus, with an advantage in headline CPI in this sample. Their claims concern specified macro series and horizons. ^v1

## Summary
This paper constructs probability distributions from Kalshi threshold contracts and compares their mean, median and mode with economist surveys and conventional financial instruments on corresponding macroeconomic releases. It therefore supplies a stronger comparison than setting unrelated platforms' average Brier scores side by side. The relevant forecast tests use MAE and RMSE on the day of an economic release, with Diebold–Mariano comparisons of forecast errors. Headline-CPI median and modal forecasts have MAE 0.063 percentage points versus Bloomberg's 0.081; this difference reaches the paper's ten-percent significance threshold, not its five-percent one (Table 3, p. 26). Kalshi's mean has RMSE 0.080 versus Bloomberg's 0.100, a five-percent-significant difference.

For FOMC outcomes, the sample's zero MAE for Kalshi's median and mode is tied in the discussion to the September 2024 large rate cut. It should not be converted into a claim of universal macro forecasting perfection. At longer horizons the authors find performance similar to the New York Fed's Survey of Market Expectations, while emphasizing that Kalshi keeps updating between survey releases. Densities respond to news and reveal higher moments, but are risk-neutral distributions and may embed risk premia or participant differences. The paper does not estimate wash trading or measure the cost of moving a price.

## Key numbers
- Headline CPI release-day MAE: Bloomberg 0.081pp; Kalshi mean 0.069pp, median/mode 0.063pp (Table 3A, p. 26).
- FOMC-day MAE: fed funds futures 0.010pp; Kalshi median/mode 0.000pp in the observed sample (Table 3B, p. 26).

## Methods and limits
- Comparable release targets and horizons; MAE/RMSE are in the units of the underlying rates. The tested series are a selected macroeconomic subset.
- Significance is based on Diebold–Mariano tests; a perfect observed modal record is not a bound on future error. The inspected table does not print an observation count, so none is inferred here.
- Risk-neutral prices need not equal objective probabilities; the authors' conclusions are preliminary and edition-specific.
