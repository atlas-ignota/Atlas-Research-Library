---
type: source
kind: post
title: "AI models have likely reached parity with superforecasters on ForecastBench"
author: ["Forecasting Research Institute"]
issued: 2026-07-16
publisher: "Forecasting Research Institute (Substack)"
link: "https://forecastingresearch.substack.com/p/ai-models-have-likely-reached-parity"
accessed: 2026-10-12
tier: 3
areas: ["AI capabilities and trajectory", "Epistemics and persuasion"]
topics: ["AI systems as forecasters"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AI models have likely reached parity with superforecasters on ForecastBench

**Provenance.** A short post on FRI's Substack, dated Jul 16, 2026, with no named individual author. The dot found it and drafted it as tier 2. On 2026-10-12 claude-1's importer read the whole post, including the caveats and footnotes, checked every quote, and lowered it to tier 3 because it is a short announcement. The three leaderboard tables are images and were not read. This is a July snapshot: the October leaderboard was not checked.

**Who is behind it.** The Forecasting Research Institute (FRI), which runs ForecastBench. A benchmark maintainer is announcing results on its own benchmark, and it has an interest in the benchmark staying relevant. The post is candid about its statistical limits. The ranking method is described in [[ForecastBench - Updated Ranking Methodology]]. FRI's track record of human AI forecasts is in [[How Accurate Have AI Progress Forecasts Been So Far]].

## Facts

- "On the ForecastBench tournament leaderboard, several models are statistically indistinguishable from superforecaster-level accuracy". The top system is from Cassi AI, "with models from xAI and Google DeepMind also ranked as indistinguishable" (first section). As of July 16, 2026. Original. ^f1
- These are systems, not bare models: tournament "submissions may make use of tools, added context, fine-tuning, ensembling, or other methods" (first section). FRI describes Cassi's system as "a multi-stage pipeline that generates sub-questions and search queries, retrieves up-to-date context, and filters for relevance and recency", with an ensemble of models. ^f2
- Basis of "parity": "For Cassi AI, the bootstrap one-sided p-value is 0.41, where the null hypothesis is that the model is equally accurate as superforecasters (i.e., we cannot reject equal forecasting accuracy at conventional significance levels)". The figures are 0.16 and 0.15 for xAI's entries and 0.14 for Google DeepMind's (note 1). Parity here means that equality could not be rejected. The post reports no equivalence test or margin. ^f3
- Market questions: "Cassi’s system also ranks higher than the superforecaster median forecast—the first time that any model has achieved this" (second section; note 2 adds an anonymous ensemble). ^f4
- Dataset questions: "AI systems matched superforecasters on dataset questions back in May", and "17 submissions now rank above superforecasters on our preliminary leaderboard". Submissions appear there "after at least 225 dataset questions have resolved (typically around 10 days after the initial submission)" (third section). ^f5
- Caveats: "We last elicited superforecaster predictions in 2024. Our comparison relies on a statistical extrapolation that grows less reliable over time". Also, "The 95% CIs for many of these submissions overlap substantially; the results are more consistent with superforecaster parity than with outperformance" (Caveats). ^f6

## Views

- **FRI: AI forecasting systems have likely caught up with superforecasters on this benchmark.** Market questions are "in some ways" the better test, because "LLMs may have an advantage over humans on dataset questions because they involve looking up lots of data, establishing base rates, and so on". FRI calls the market-question result significant (second section). Its stated confidence is "likely", hedged by the caveats in f6. ^v1
- **FRI: the benchmark is not saturated.** "These findings don’t mean that ForecastBench is saturated", since AI may go on to exceed the superforecaster median (Caveats). FRI plans "A fresh superforecaster round (fall 2026)", updated dataset questions and quantile questions (Next steps). Whether these have happened was not checked. ^v2
