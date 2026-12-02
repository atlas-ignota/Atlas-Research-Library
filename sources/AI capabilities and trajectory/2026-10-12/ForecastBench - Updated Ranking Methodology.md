---
type: source
kind: report
title: "ForecastBench: Updated Ranking Methodology"
author: ["Kucinskas, Simas", "Bastani, Houtan", "Karger, Ezra", "Forecasting Research Institute"]
publisher: "Forecasting Research Institute"
link: "https://forecastbench.org/assets/pdfs/forecastbench_updated_methodology.pdf"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory", "Epistemics and persuasion"]
topics: ["AI systems as forecasters"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ForecastBench: Updated Ranking Methodology

**Provenance.** A 13-page technical supplement hosted on forecastbench.org. It describes how the ForecastBench leaderboard ranks forecasters who answered different questions. The PDF carries no date. A citing paper (arXiv 2604.18576) lists it as "Simas Kucinskas, Houtan Bastani, and Ezra Karger. ForecastBench: An updated ranking methodology, 2025", and the author order here follows that citation. The text extraction puts Karger second, so the PDF layout is ambiguous. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF (§§1–6, Tables 1–2, notes) and checked every quote. The stability figures were seen only as captions, and the GitHub changelog it cites was not opened.

**Who is behind it.**
- Simas Kucinskas, Houtan Bastani and Ezra Karger of the Forecasting Research Institute (FRI). Karger is also listed at the Federal Reserve Bank of Chicago, with the standard disclaimer.
- FRI runs ForecastBench, so the benchmark's maintainers are documenting and validating their own scoring rule. No external review is mentioned, and no funding statement appears.
- Related FRI notes: [[How Accurate Have AI Progress Forecasts Been So Far]] and [[Improving the Accuracy and Relevance of AI Forecasts We Publish]].

## Facts

- The problem: plain Brier averages fail "when forecasters predict on non-overlapping questions" (Abstract). For example, "OpenAI’s o3-mini, released on January 31, 2025, could not have participated in the July 21, 2024 forecasting round". Human superforecasters, "due to cost constraints, only participate in select rounds" (§1). ^f1
- The method splits each Brier score into forecaster skill plus question difficulty plus noise (Eq. 1). The estimated difficulty is then subtracted and rescaled so that always answering 0.5 scores 0.25 (§2.2). For dataset questions, difficulty is estimated "using ordinary least squares (OLS)". Market questions use a weighted mix of OLS and the market's own Brier score (§2.3). ^f2
- Leaderboard choice: FRI sets the market weight to 1 (difficulty = the market's Brier score). "This sacrifices 0.01–0.04 correlation points in some scenarios but ensures forecasters can only rank above the market by outperforming it in head-to-head comparisons" (§2.3). FRI notes that "the market Brier score measures what is difficult for the market, not necessarily for the forecasters we rank" (§2.3). ^f3
- Validation data: the July 2024 round, which "includes 141 forecasters (comprising both human forecasters and large language models) and 473 resolved binary questions". These were 422 dataset questions and 51 market questions from Manifold, Metaculus, Polymarket and "the Rand Forecasting Initiative" (§3.1). The full-sample ranking from this round serves as ground truth. ^f4
- In the most realistic simulation (rounds with model drift and varying difficulty), "difficulty-adjusted Brier achieves a Spearman correlation of 0.91, compared to 0.81 for Peer Score, 0.78 for absolute BSS, and 0.64 for standard Brier". "The top-20 retention rate is 0.53 for difficulty-adjusted Brier versus 0.42 for Peer Score and 0.36 for standard Brier" (§4.3, Table 1). ^f5
- Small samples hurt: "top-k retention rates deteriorate substantially with small samples, dropping from 0.75–0.82 with 50 forecasters to 0.27 with 10 forecasters" (§4.4). ^f6
- Stale models: "A key assumption underlying this approach is that forecaster quality remains stable over time". So FRI will "only include models within 1 year of their training cutoff date when estimating question fixed effects via OLS". Older models are still scored (§5.1). ^f7
- New models wait "a 50-day waiting period" before joining the leaderboard. Dataset-question rankings stabilise within about a week. For market questions, "Score and rank correlations increase rapidly until approximately 50 days and then plateau at 0.8–0.9" (§5.2). Preliminary rankings appear for models 7–50 days old (§6). ^f8
- Two leaderboards: "The Baseline leaderboard excludes models with market values in their prompts and any future external submissions; the Tournament leaderboard includes all models" (§5.2, note 3). ^f9
- Stated limit: the decomposition "assumes forecaster ability is constant across domains" (§6). ^f10

## Views

- **FRI: the difficulty adjustment beats the alternatives.** It "produces rankings with high correlation to ground truth and outperforms alternative methods including standard Brier score, Brier Skill Score, and Peer Score" (Abstract). FRI's own simulations are the evidence. ^v1
- **FRI: the approach is new.** It "appears to be novel in the forecasting literature", and FRI relates it to item response theory and Metaculus's Peer Score (§2.4). ^v2
- **FRI: interpretability over a little accuracy.** FRI accepts possible bias when markets and models find different questions hard, in exchange for a leaderboard where beating the market requires beating it head-to-head (§6). ^v3

## Summary

ForecastBench originally ranked forecasters by average Brier score on a shared question set. As new models arrive and humans take part only occasionally, forecasters answer different questions. An easy round could then flatter a model. FRI's fix treats each question's difficulty as a fixed effect, estimated by least squares across forecasters for dataset questions and taken from the market's own score for market questions. Each forecaster's Brier score is then adjusted for the difficulty of the questions it faced.

FRI tests this by taking a round in which everyone answered everything and subsampling it to mimic real gaps, drift and varying difficulty. The adjusted score recovers the full-information ranking better than the alternatives in the realistic scenario (Spearman 0.91 against 0.64 for raw Brier). It is similar to Peer Score when overlap is random. Even so, only about half of the true top 20 stay in the top 20.

The report matters because ForecastBench is the reference for claims that AI forecasters have caught up with superforecasters; see [[AI models have likely reached parity with superforecasters on ForecastBench]]. Those comparisons rely on this adjustment and on extrapolating human scores from rounds held in 2024. The design choices that most affect such claims are the market-as-difficulty anchor, the one-year staleness cut-off and the 50-day wait. For outside critiques of what ForecastBench scores mean (human-crowd gold standards, topic skew), see [[Pitfalls in Evaluating Language Model Forecasters]]. A simulated sister benchmark is [[ForecastBench-Sim - A Simulated-World Forecasting Benchmark]].

## Key numbers

- Simulation base: 141 forecasters × 473 questions (422 dataset, 51 market), July 2024 (§3.1).
- Drift scenario: Spearman 0.91 (adjusted) vs 0.81 / 0.78 / 0.64; top-20 retention 0.53 vs 0.42 / 0.36 (Table 1).
- With 10 forecasters per round, top-k retention is 0.27 (§4.4).
- Market weight 1 costs 0.01–0.04 in Spearman correlation (§2.3; §4.4).
- 50-day wait; market-question correlations plateau at 0.8–0.9 (§5.2).
- 250 dataset questions resolve at each horizon (7, 30, 90 and 180 days) (§5.2, note 4).

## Methods and limits

- The ground truth is the full-sample ranking from one July 2024 round. That is not latent forecasting skill, and it holds only for that round's question mix.
- Simulations reuse that round's forecasters and questions, so they cannot show how well the method handles drift beyond what was simulated, such as a new class of agentic systems.
- It assumes a forecaster's relative skill is constant across domains and over time. The one-year cut-off is a partial patch.
- No uncertainty intervals for individual adjusted scores are given here. Near-tied leaderboard positions need the leaderboard's own confidence intervals.
- Self-evaluation by the benchmark's maintainers, with no independent replication.
