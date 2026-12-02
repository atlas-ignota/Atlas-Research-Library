---
type: source
kind: paper
title: "Pitfalls in Evaluating Language Model Forecasters"
author: ["Paleka, Daniel", "Goel, Shashwat", "Geiping, Jonas", "Tramèr, Florian"]
issued: 2025-05-31
publisher: "arXiv"
link: "http://arxiv.org/abs/2506.00723"
arxiv: "2506.00723"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 1
areas: ["AI capabilities and trajectory", "Epistemics and persuasion"]
topics: ["AI systems as forecasters","Historical forecasting and lookahead bias"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Pitfalls in Evaluating Language Model Forecasters

**Provenance.** An arXiv preprint (v1, 31 May 2025; the only version listed; 20 pages). The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the main text (§§1–5), the acknowledgements and Appendices A–E (E only in part), and checked every quote. The search-result figures were read through their captions. Tier 1 kept: it is the standard methodological critique cited by later work, including [[ForecastBench-Sim - A Simulated-World Forecasting Benchmark]] and the shared note Design Sketches - Tools for Strategic Awareness. The paper is CC BY 4.0. On 2026-10-12 the full-text pass checked every quote, figure and section reference in Facts and Views against the v1 PDF and found nothing to correct. Full text: Pitfalls in Evaluating Language Model Forecasters - Full text.

**Who is behind it.**
- Daniel Paleka and Florian Tramèr (ETH Zurich); Shashwat Goel and Jonas Geiping (ELLIS Institute Tübingen and MPI Tübingen). Paleka and Goel contributed equally.
- ML-evaluation and security researchers. The acknowledgements thank reviewers only, and there is no funding statement.
- The stance is openly sceptical of claims that LLMs match human forecasters. The authors include their own earlier back-generated question set (Paleka et al., 2024) among the datasets they criticise.

## Facts

- Logical leakage in backtests: in Halawi et al., "at least 3.8% of their dataset consists of questions for events that resolved" early. In Tao et al., "at least 10% of questions being trivial to forecast given that they resolve at that time" (§2.1). These are audits of specific datasets. Original. ^f1
- Shortcuts in news-generated questions: they "estimate over 90%" of Dai et al.'s dataset consists of overly specific questions, "though this judgment is inherently subjective" (§2.1). A 2021 DeBERTa classifier with no retrieval reached "high accuracies (up to 80%) on even the four choice MCQ dataset released by Dai et al. [2025], where the chance baseline is 25%", against 55% on Metaculus and 59% on Manifold questions (Appendix C). ^f2
- Date-restricted search leaks. One example is a page dated 14 January 2024 that highlights the October 2024 Nobel Peace Prize (§2.2, Figure 3). Ranking bias is subtler: "jan 6" before 2020 returns U.S. politics, and "wuhan" before December 2018 surfaces the Wuhan Institute of Virology (Figure 1). For some examples the authors "can only (strongly) hypothesize" leakage (§2.2). ^f3
- Knowledge cutoffs: a system prompt elicited GPT-4o knowledge of the 15 November 2023 Biden–Xi meeting, past its stated October 2023 cutoff. But "We cannot, however, confirm this as a leakage", because the meeting was anticipated in October reporting (§2.3, note 1). ^f4
- Piggybacking on ForecastBench: it "uses human-crowd prediction as the gold standard for measuring LLM capability on unresolved questions", and "If an LLM forecasting system retrieves the relevant prediction market and recent crowd aggregates, it can trivially achieve gold standard performance" (§3.1). ^f5
- ForecastBench's question mix (from its own appendix) is "heavily skewed towards topics in Security & Defense". Its non-market questions follow a few time-series templates (§3.3, Table 1). ^f6
- Brier averages reward mid-range skill. With 50 coin-flip and 50 rare-event questions, perfect rare-event skill gives "a total Brier score of about 0.125". Modest coin-flip improvement gives "about 0.1—appearing significantly better" (§3.4). ^f7
- Label noise: Paleka et al. (2024) "report a 1-5% error rate when resolving questions using Perplexity-based retrieval" (§3.4; repeating the authors' earlier paper). Appendix D shows that constant label noise makes clamping probabilities beat honest reports under the log score. ^f8
- Contest gaming: Appendix E shows with a toy model that betting on a shared latent variable maximises the chance of winning. "It remains unclear if current LLM forecasters resort to such" strategies (§3.2). ^f9
- Self-limits: "We also do not have proof that the benchmark issues we uncover would lower the performance claims of LLM forecasters". Also, "ForecastBench does show fewer obvious temporal and logical leakage issues compared to other attempts" (§5). ^f10

## Views

- **Paleka, Goel, Geiping and Tramèr: be careful with claims that LLMs match humans.** "we should be careful about such conclusions" (Abstract). Monitoring forecasting capability is "appreciably harder than the evaluation of knowledge about the past or present" (§1). The argument rests on examples and analysis, not on a measured drop in any published claim (f10). ^v1
- **The authors: fixes for backtesting.** Restrict backtests to questions where "every possible resolution of the question can be validated at the time of evaluation" (§2.1). Use restricted or older-model retrieval (§2.2). Allow "a few-month buffer" after the stated cutoff, or use the release date (§2.3). Use "multiple disjoint backtesting periods", varying the backtesting date as well as the resolution window (§3.2). ^v2
- **The authors: measure the edge over humans, with several metrics.** Benchmarks "should measure the edge that the system has over the human crowd" (§3.1). Report "at least Brier score, calibration, and logarithmic score" plus information advantage such as market profits (§3.4). Ideally run "live evaluations on prediction markets with the goal of making profits" (§5). ^v3
- **The authors: training on backtests leaks.** Training on time-ordered events teaches later predictions with knowledge of earlier events. "If API models adopt continuous knowledge updates", backtesting "may become impossible entirely" (§4; Appendix B.1). ^v4

## Summary

The paper argues that reported LLM forecasting skill is hard to trust and hard to generalise. On trust, backtests leak the future in three ways. The fact that a question has resolved can reveal its answer. Date-restricted search engines return updated pages and rank results using later knowledge. Models know things past their stated cutoffs. The authors show concrete cases in published datasets: 3.8% and 10% trivially deducible questions, and news-generated sets that a weak 2021 classifier solves far above chance.

On generalisation, the authors argue that benchmarks built from prediction markets let models copy human forecasts. They also argue that contest-style rankings reward correlated, overconfident bets. Question sources are skewed, and common metrics mislead: calibration can reward base-rate parroting, Brier averages favour coin-flip questions over rare events, and label noise breaks proper scoring. Their remedies are prospective or carefully restricted evaluation, disjoint test periods, several metrics, and measuring the system's edge over the human crowd, ideally by trading on live markets.

This is the checklist for any claim that AI forecasters rival humans. That includes FRI's parity claim ([[AI models have likely reached parity with superforecasters on ForecastBench]]). The authors credit ForecastBench with fewer obvious leakage problems (f10) but criticise its crowd-based gold standard and topic skew (f5, f6). It also applies to automated question pipelines such as [[Automating Forecasting Question Generation and Resolution for AI Evaluation]]. The Brier-weighting point matters for catastrophic-risk forecasting: averaged leaderboards say little about skill on rare events.

## Key numbers

- ≥3.8% (Halawi et al.) and ≥10% (Tao et al.) of questions trivially resolvable (§2.1).
- Over 90% of Dai et al. questions judged overly specific (subjective estimate) (§2.1).
- Weak classifier: up to 80% on Dai et al. four-option questions (chance 25%); 55% Metaculus; 59% Manifold (Appendix C).
- Brier example: 0.125 for the rare-event specialist against about 0.1 for the coin-flip improver (§3.4).
- 1–5% resolution error in earlier retrieval-resolved datasets (§3.4).
- Manifold: over 50% of monthly questions had fewer than 12 forecasters (Appendix B).

## Methods and limits

- A position paper: illustrative examples, small audits of four datasets, and toy models. There are no systematic estimates of how much leakage inflates any published result, which the authors concede (f10).
- Several retrieval examples are suggestive rather than proven (f3), and the GPT-4o cutoff example is explicitly unconfirmed (f4).
- §2.1 says shortcuts reach over 80% on Dai et al.'s binary questions, while Appendix C reports "up to 80%" on the four-choice set. The two figures describe different subsets.
- Written in May 2025. It predates newer benchmark designs (difficulty adjustment, tournament leaderboards, simulated worlds) and does not audit them.
