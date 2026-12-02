---
type: "source"
kind: "paper"
title: "Makers and Takers: The Economics of the Kalshi Prediction Market"
author: ["Bürgi, Constantin","Deng, Wanying","Whelan, Karl"]
issued: "2026-01-27"
publisher: "CESifo Working Papers"
link: "https://doi.org/10.65864/s9kc4p0b7t"
doi: "10.65864/s9kc4p0b7t"
report-number: "CESifo 12122; GWU Working Paper 2026-001"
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

# Makers and Takers: The Economics of the Kalshi Prediction Market

**Provenance.** Independent economics working paper identified from the FEDS bibliography. A reading sub-agent read the accessible [GWU PDF](https://www2.gwu.edu/~forcpgm/2026-001.pdf); parent checked the retrieved text. GWU cover says Makers or Takers and February 2026, while the article title page says Makers and Takers and January 2026. Bib verifies the CESifo title/date/DOI. These are versions of the same work, not separate notes.

**Who is behind it.** University College Dublin researchers Bürgi, Deng and Whelan. The GWU cover disclaims institutional endorsement. They analyze transactions and fit a model of heterogeneous beliefs and maker/taker choices; the belief mechanism is not directly observed. No platform employment or outside funding was verified in the read manuscript.

## Facts
- Historical sample: "46,282 different Yes contracts" across 12,403 events, from the platform's 2021 start through April 2025 (p. 9; introduction pp. 2–3). Original January 2026 manuscript analysis. Its 313,972 price observations include repeated daily horizons and both Yes/No sides; they are not that many independent forecasting questions. ^f1
- Selection requires at least $1,000 final volume, final spread no greater than 20 cents and at least 24 hours open (p. 9). Available prices span closing through ten daily lags. Quote: "at least 24 hours" (p. 2). Original sample design; hourly crypto/index contracts excluded. ^f2
- Accuracy uses "mean absolute error (MAE)" in binary outcome minus dollar price, not Brier (p. 14). Figure 4 uses matched-availability samples and reports improvement near closing; calibration groups actual wins by integer-cent prices (pp. 14–15). Original analysis as of April 2025. ^f3

## Views
- Bürgi and colleagues interpret low-priced contracts' low realized win rates, high-priced contracts' relatively high win rates and maker/taker differences as favorite–longshot bias. Their fitted microstructure model combines disagreement and small-probability overestimation; this is an explanatory model rather than identified causal evidence of those beliefs. ^v1

## Summary
The paper supplies independent evidence on both informativeness and systematic bias in Kalshi prices. It compares contract prices with realized outcomes using MAE and calibration plots, then studies how returns differ between traders making offers and those accepting them. The dataset contains 46,282 Yes contracts in 12,403 events; counting complementary sides and repeated daily horizons generates 313,972 price observations (p. 9). The abstract's more-than-300,000-contract wording should therefore not be interpreted as a distinct-question denominator.

Accuracy improves as contracts approach closing, especially in the final day, but prices do not behave as perfectly calibrated probabilities throughout the sample. Low-price claims win less often and high-price claims win more often than their pricing would suggest. Fees affect break-even returns and must be kept distinct from probability calibration. Makers earn better returns than takers, with the same broad favorite–longshot pattern.

The authors explain these patterns with a model in which participants hold different beliefs and select into maker or taker roles. A modest tendency to overstate small probabilities helps the model match the data. That exercise does not directly measure trader beliefs or rule out other mechanisms. The selection removes low-volume, wide-spread and very short-lived contracts, and the historical fee structure predates later maker fees. The paper has no matched human/AI baseline and does not measure wash trading or experimentally induced price persistence.

## Key numbers
- 46,282 Yes contracts; 12,403 events; 313,972 repeated/side-specific price observations (p. 9).
- Final volume ≥$1,000; spread ≤20c; open ≥24h; daily horizons 0–10 days.

## Methods and limits
- Absolute probability error and win-rate calibration, not binary Brier. A curve's improvement does not by itself establish superior calibration at every price or domain.
- Selected historical sample, multiple correlated contracts within events, and changing platform/fee regimes limit transfer to 2026.
- Returns, calibration, causal manipulation and forecasts versus experts are separate endpoints.
