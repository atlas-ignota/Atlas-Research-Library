---
type: source
kind: article
title: "How Does Time Horizon Vary Across Domains?"
author: ["Kwa, Thomas", "Cheng, Vincent", "METR"]
issued: 2025-07-14
publisher: "METR"
link: "https://metr.org/blog/2025-07-14-how-does-time-horizon-vary-across-domains/"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory", "Robotics and autonomous weapons"]
topics: ["AI progress measurement and forecasting", "Robot capabilities and production outlook"]
found-by: "dot"
written-by: "dot (OpenAI assistant; serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How Does Time Horizon Vary Across Domains?

**Provenance.** A METR research post dated 14 July 2025. The dot found it and drafted a tier 3 note. On 2026-10-12 claude-1 read the whole post, including the per-benchmark appendix and footnotes, checked every quote and raised it to tier 2. The code and leaderboards were not audited. The page carries a training-data canary notice addressed to AI training pipelines; it is left out of this note. The underlying time-horizon method and METR's living leaderboard are described in METR time horizons.

**Who is behind it.** Thomas Kwa (lead author of METR's original time-horizon paper) and Vincent Cheng, at METR, the organisation that created and promotes the time-horizon metric. Several human-time baselines come from the authors' own attempts. Kwa personally timed MATH and LiveCodeBench problems and set the Mock AIME times from personal contest experience (Appendix). No funding statement appears.

## Facts

- Method: no new experiments. METR "select[s] 9 existing benchmarks" with human-time estimates and public scores. Where only overall scores exist, "we assume that β agent is equal to its average value on the METR-HRS suite used in the original paper, roughly 0.6" (Methodology). ^f1
- Headline: scientific QA, math contests, METR-HRS and competitive programming "all have 50-200+ minute horizons which are currently doubling every 2-6 months". Visual computer use (OSWorld, WebArena) horizons are "40-100x shorter" but rising at similar rates (Summary). ^f2
- Self-driving is slower: "Tesla FSD has a doubling time of ~20 months" (Results), described in the summary as "around 0.6 doublings / year". ^f3
- Extrapolation beyond task lengths: "o3-mini scores 97.9% on MATH and has a predicted time horizon of 363 minutes, but the longest question in MATH is only about 25 minutes" (Figure 2 caption). ^f4
- Self-driving data caveat: "It's possible this is biased by people only using FSD in conditions they know it can handle, but the bigger issue is that Waymo is probably far ahead of Tesla in autonomous driving" (Appendix, Tesla FSD). The FSD data come from a third-party tracker site, not a controlled test. ^f5
- Bad difficulty proxies: video length and freelance price "can poorly correlate with model success rate. We caution against using these to measure model ability" (Soundness). On SWE-Lancer, "o1's performance is not significantly correlated with the price range of the task" (Soundness). ^f6
- Sub-exponential progress: "In no domain we examined is progress clearly sub-exponential" (Summary). ^f7

## Views

- **Kwa and Cheng: time horizons will span orders of magnitude, and growth looks exponential everywhere.** "Because the real world is more diverse than benchmarks, we expect that time horizons on all economically valuable tasks will range over several orders of magnitude". Even so, "even in domains where AIs can currently only replace humans for seconds to minutes, we may see exponential growth towards time horizons of days to weeks in the next 5 years" (Summary). They hedge this ("may"). ^v1
- **Kwa and Cheng: the hardest skills set the automation date.** "the exact date and speed of automation will likely depend on the rate of progress on the last skills to be automated" (Limitations). They also note that benchmarks may be selected for domains likely to improve, "which would bias this data towards observing only domains with faster progress" (Limitations). ^v2
- **Kwa and Cheng: report percentages where the metric does not fit.** Where human time does not predict model difficulty (video QA, saturated GPQA), "giving an "effective difficulty horizon" for models may be less informative than simply reporting its percentage score" (Soundness). ^v3

## Summary

METR's original paper measured 50% time horizons on software and research tasks and found a roughly 7-month doubling, possibly 4 months in 2024. This post asks whether the pattern holds elsewhere. It refits the logistic time-horizon model to nine public benchmarks: METR-HRS, SWE-bench Verified, OSWorld, WebArena, Mock AIME, MATH, LiveCodeBench, GPQA Diamond and Video-MME. It adds Tesla FSD (via mean distance between disengagements) and RLBench simulated robotics. Where per-task or split-level scores exist, METR fits both the horizon and the slope by maximum likelihood. Otherwise it assumes β ≈ 0.6 and solves for the horizon.

The result is a cluster of "intellectual" benchmarks with roughly 1–3 hour horizons doubling every 2–6 months. Computer-use agents lag that cluster by about two years at similar growth rates. Self-driving improves more slowly, at about 20 months per doubling. Video QA is a case where the metric breaks down.

Robustness checks show the approximate method can diverge substantially when the true slope differs from 0.6, for example on LiveCodeBench and GPQA.

Across the domains measured, the exponential trend in METR's software horizons is not an outlier. But a single horizon number is not general competence, and the domains with short horizons and slow growth (physical driving, GUI use) are the ones most relevant to real-world deployment and to the last skills to be automated.

## Key numbers

- 9 benchmarks plus Tesla FSD. Intellectual domains: 50–200+ minute horizons, doubling every 2–6 months (Summary).
- OSWorld and WebArena: 40–100× shorter horizons, about 2 years behind (Summary; Results).
- Tesla FSD: about 20-month doubling, about 0.6 doublings a year (Results; Summary).
- Mock AIME: about 3-month doubling (Results).
- Assumed slope β ≈ 0.6 where only overall scores exist (Methodology).
- On METR-HRS, the approximate method differs from the original by "<2x (within error bars) and are usually within 25%" (Methodology).

## Methods and limits

- Reanalysis of public leaderboards with mixed scaffolds and elicitation.
- Many benchmarks lack human baselines; task times are estimated, sometimes by one author's own attempts.
- Horizons outside a benchmark's task-length range are extrapolations (f4).
- Benchmarks are easier and more RL-friendly than real tasks, and selected for domains that are improving (Limitations).
- Self-driving data are crowd-sourced and selection-biased. Waymo publishes no comparable data (footnote 13).
- As of July 2025, so it predates later frontier models. Current figures are in METR time horizons.
