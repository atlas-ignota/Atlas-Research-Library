---
type: source
kind: paper
title: "ForecastBench-Sim: A Simulated-World Forecasting Benchmark"
author: ["Lee, Jaeho", "Merrill, Nick", "Karger, Ezra"]
issued: 2026-06-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.18686"
arxiv: "2606.18686"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI capabilities and trajectory", "Epistemics and persuasion"]
topics: ["AI systems as forecasters"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# ForecastBench-Sim: A Simulated-World Forecasting Benchmark

**Provenance.** A 15-page workshop paper on arXiv (v1, 17 June 2026). The arXiv comment says "Spotlight presentation at Forecasting as a New Frontier of Intelligence / Workshop on AI Forecasting, ICML 2026". The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF, including Appendices A–G, and checked every quote. The figures were read only through their captions and the text. The released artifacts and simulator were not examined. This is a separate work from the ForecastBench ranking report ([[ForecastBench - Updated Ranking Methodology]]) and the parity post ([[AI models have likely reached parity with superforecasters on ForecastBench]]).

**Who is behind it.**
- Jaeho Lee, Nick Merrill and Ezra Karger of the Forecasting Research Institute (FRI); Merrill is also at UC Berkeley.
- The paper has no acknowledgements, funding or competing-interest statement.
- FRI maintains ForecastBench, so the authors are validating a sister benchmark partly by its agreement with their own real-world benchmark.

## Facts

- Design: Freeciv game rollouts are frozen at "turn 60". Forecasters see a structured world report and predict hidden future states at horizons H1–H7, which are 30-turn steps out to turn 270 (§2.1–2.2). The benchmark has 4,655 binary and 2,310 continuous forecasting questions over 11 worlds, plus 562 and 165 report-reading (H0) checks (Table 1). Original. ^f1
- Scoring: Brier for binary questions. Continuous questions elicit "five quantiles" and are scored by CRPS, normalised by fixed ranges (cities 40, technologies 60, treasury 2000) (§2.2–2.3). ^f2
- Model results: across nine curated models, mean binary Brier runs "from 0.220 (GPT-5.1) to 0.313 (Gemini 2.5 Flash)". Normalised CRPS runs from 0.283 (o3) to 0.590 (Gemini 2.5 Pro) (§4). The main run covered 30 models on binary and 31 on continuous questions. ^f3
- Agreement with real-world forecasting: ForecastBench-Sim binary Brier correlates with ForecastBench Dataset Brier at "Spearman ρ = +0.43 (p = 0.018, N = 30 overlapping models)", and with the Epoch Capabilities Index at |ρ| = 0.48 (§4). By horizon, the correlation with ForecastBench is not significant at H3–H5 (Table 3). ^f4
- Horizon: mean Brier rises from 0.205 at H1 to 0.264 at H7, peaking at 0.287 at H5. Normalised CRPS rises from 0.134 to 0.639 (§4). ^f5
- Human pilot: "10 participants, 24 continuous questions, and 240 individual forecasts". The crowd's normalised CRPS was 0.154 against 0.152 for a uniform baseline, so "the pilot does not clearly beat the uninformed baseline" (Appendix C). The model comparison in Figure 5 "is not a matched head-to-head comparison" (Figure 5 caption). ^f6
- Interventions: two pilots edit the savegame (switch a civilisation to Republic; add 500 gold). Mean intervention gain is positive for every curated model (+0.029 to +0.057 and +0.013 to +0.062) (§3). In an Opus 4.5 placebo test, a null conditional left Brier at 0.165 against 0.169, "while the real Republic conditional rises to 0.360" (§3; Figure 11). ^f7
- Not yet released: the observational-conditional slice "is not yet part of the released artifact" (§3). ^f8
- Tail calibration (repeating a companion anonymous analysis): the share of treasury outcomes below the model's stated 10th percentile rises "to roughly 50% by H6–H7" (§3; Appendix G). ^f9

## Views

- **The FRI authors: a substrate, not a ranking.** The contribution is "not a final empirical ranking of forecasters, but a reusable evaluation substrate on which later work can make narrower claims about calibration, causal updating, and rare-event forecasting behavior" (§7). "We do not intend this workshop paper to be a final model-ranking paper" (§4). ^v1
- **The authors: it complements real-world benchmarks and does not replace them.** "ForecastBench-Sim is not a substitute for real-world forecasting benchmarks". With "a fixed ruleset and rule-based AI opponents", skill "may not transfer cleanly to worlds with adaptive, human-like adversaries" (§6). ^v2
- **The authors: Freeciv is the best single world for this.** It "is likely the best single fit among simulated worlds to assess general forecasting ability", and could be supplemented by social or epidemiological simulators (§5). ^v3
- **The authors: the placebo shows the effect comes from the intervention's content.** They call the Opus result "the clearest current evidence that the score shift is tied to intervention content rather than only to the presence of an “if” clause" (Appendix F). ^v4

## Summary

Real-world forecasting benchmarks resolve slowly, rarely see tail events, and cannot score counterfactuals. ForecastBench-Sim uses Freeciv strategy-game worlds instead. A model or person reads a turn-60 report and forecasts future cities, technologies, treasury and comparisons. The simulator then runs on and scores the forecasts immediately. Because worlds can be forked, the benchmark can also ask scored "what if" questions and sample rare shocks densely.

Validation is modest but positive. Models that read the reports correctly still find forecasting hard, and errors grow with horizon. Rankings line up moderately with real ForecastBench and with a general capability index. A 10-person human pilot showed the task can be given to people, but the crowd did no better than a uniform guess. The intervention pilots and the tail-risk example are demonstrations rather than results.

The interest is methodological. Scored counterfactual and conditional forecasting is what decision-makers need (for example "if this policy, then what?"), and real-world benchmarks cannot provide it. The open question is transfer: whether skill in a rule-based game predicts skill in open, adversarial human affairs, including AI development itself. Nothing here tests that.

## Key numbers

- 4,655 binary and 2,310 continuous forecasting questions; 11 worlds; horizons of +30 to +210 turns (Table 1; §2.2).
- Binary Brier 0.220–0.313; CRPS 0.283–0.590 across nine curated models (§4).
- ρ = 0.43 with ForecastBench Dataset Brier (N = 30); |ρ| = 0.48 with ECI (N = 31) (§4; Table 3).
- CRPS rises 4.8× from H1 to H7 (§4).
- Human pilot: 10 people, 24 questions, crowd 0.154 against uniform 0.152 (Appendix C).
- Opus 4.5 Republic pilot: 0.169 baseline, 0.165 placebo, 0.360 with the real intervention (§3).

## Methods and limits

- Questions share 11 worlds, so the thousands of questions are far from independent tests.
- The human reference is a small general-population pilot that did not beat chance. No human-versus-model claim is possible yet.
- Tension in the intervention evidence: §3 reports positive mean gains for every curated model, while the Opus 4.5 Republic pilot became much worse with the real intervention (0.169 to 0.360). Opus 4.5 is not among the nine curated models (Table 2), so both can be true. Still, the paper does not explain the Opus result, and the authors cite it as evidence of sensitivity to content rather than of benefit (v4).
- Fixed rules and rule-based opponents; one game; report format may affect results.
- FRI validates the benchmark partly against its own ForecastBench, and the tail-risk example comes from an anonymous companion paper not available to read.
