---
type: "source"
kind: "paper"
title: "AIA Forecaster: Technical Report"
author: ["Alur, Rohan","Stadie, Bradly C.","Kang, Daniel","Chen, Ryan","McManus, Matt","Rickert, Michael","Lee, Tyler","Federici, Michael","Zhu, Richard","Fogerty, Dennis","Williamson, Hayley","Lozinski, Nina","Linsky, Aaron","Sekhon, Jasjeet S."]
issued: "2025-11-10"
publisher: "arXiv"
link: "https://arxiv.org/abs/2511.07678"
arxiv: "2511.07678"
accessed: "2026-10-19"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["AI systems as forecasters"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AIA Forecaster: Technical Report

**Provenance.** Bridgewater AIA Labs technical report, found through searches for direct AI-versus-market comparisons. Read methods, benchmark construction, results, search-bias checks and relevant appendices in v1. Bibliography verified by the helper. Table 2 and Table 7 row/column alignment checked in rendered PDF pages.

**Who is behind it.** Bridgewater AIA Labs researchers evaluating their own forecasting system; an investment firm's research effort, with a commercial interest in forecasting. This is an author technical report rather than an independent replication. No external funding statement verified.

## Facts
- The MarketLiquid evaluation contains 322 underlying events, each queried at five dates, giving 1,610 question-date forecasts: "five dates" (p. 11). Markets resolved 2 April–23 May 2025; those open less than a week or with fewer than 5,000 traded contracts were excluded, along with sports/weather/miscellaneous topics. Original benchmark construction, as of November 2025; 1,610 is not an independent-event denominator. ^f1
- On the same MarketLiquid question-dates, binary mean Brier scores (lower is better) were market 0.1106, AIA 0.1258 and o3 0.1324. On FB-Market they were market 0.0965, superforecaster median 0.0740, AIA 0.0753 and public median 0.1035: "median per-event" (Table 2, p. 12). Original system evaluation; human baselines repeat [Karger et al.'s ForecastBench](https://arxiv.org/abs/2409.19839) data, whose original paper was not independently reread in this run. Results as of November 2025; rendered table checked. ^f2
- A fitted convex blend on MarketLiquid achieved Brier 0.106 under "a leave-one-out estimate" (Table 7, p. 19), versus rounded market 0.111 and AIA 0.126. Estimated AIA weight was 0.33, 95% bootstrap interval 0.12–0.47. Original evaluation, November 2025; no claim of trading profit or a test of wash trading. ^f3
- The live resolved subset had only 64 markets and Brier 0.1002 for AIA versus 0.1111 for market prices, with no statistically distinguishable winner; the larger open-market exercise scores agreement with prices rather than eventual outcomes: "scored against market prices" (Table 8 and discussion, p. 20). Original August 2025 observations. ^f4

## Views
- Alur and colleagues interpret the blend as evidence that AI forecasts can contain useful information even when a market is more accurate overall. They consider effective search and statistical calibration central to performance, while acknowledging that live evidence is smaller than the retrospective benchmark. No numerical confidence in general deployment performance is given. ^v1

## Summary
The system combines agentic retrieval, multiple forecasting runs, a supervisor resolving disagreements, consistency checks and statistical calibration. AIA approximately matches superforecaster aggregates on ForecastBench, including beating the market baseline on its market subset, but loses to market prices on a deliberately more liquid and policy-relevant retrospective sample. The MarketLiquid mean Brier scores are 0.1258 for AIA and 0.1106 for markets (Table 2, p. 12). A convex combination improves the leave-one-out score to 0.106 (Table 7, p. 19).

The paper explicitly investigates whether retrospective search leaks later information. It uses a detector and manual checks, filters flagged traces and reports sensitivity analyses; these checks reduce concern without making a historical evaluation equivalent to a prospective tournament. Its live test uses 64 already resolved markets, where AIA's numerical advantage is not statistically distinguishable. The 1,750 open forecasts are evaluated against market prices, so their agreement scores cannot establish accuracy against reality. The report does not establish that its unnamed public-market platform is specifically Polymarket or Kalshi, nor does it test manipulator resistance.

## Key numbers
- 322 underlying MarketLiquid events × 5 dates = 1,610 question-dates; April–May 2025 resolutions (p. 11).
- MarketLiquid Brier: market 0.1106, AIA 0.1258; blend 0.106 (Tables 2 and 7, pp. 12, 19).

## Methods and limits
- Binary Brier is mean squared probability error on a 0–1 scale, not winner accuracy or profit. Repeated dates on the same event are dependent observations.
- Selected topics, liquidity threshold and a short resolution window limit generalization. The paper's market platform is not named in the benchmark description.
- Human, market and AI results must be compared within their shared columns, not by mixing ForecastBench and MarketLiquid scores.
