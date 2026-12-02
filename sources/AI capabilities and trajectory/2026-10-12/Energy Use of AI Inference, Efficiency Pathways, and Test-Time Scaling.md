---
type: source
kind: paper
title: "Energy use of AI inference, efficiency pathways, and test-time scaling"
author: ["Oviedo, Felipe", "Kazhamiaka, Fiodar", "Choukse, Esha", "Kim, Allen", "Luers, Amy", "Nakagawa, Melanie", "Bianchini, Ricardo", "Lavista Ferres, Juan M."]
issued: 2026-08
publisher: "Joule"
link: "http://dx.doi.org/10.1016/j.joule.2026.102430"
doi: "10.1016/j.joule.2026.102430"
arxiv: "2509.20241"
accessed: 2026-10-12
license: "arXiv v2: CC BY-SA 4.0; journal version: Elsevier TDM user licence (per Crossref)"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI inference cost and energy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Energy Use of AI Inference, Efficiency Pathways, and Test-Time Scaling

**Provenance.**
- A Microsoft study published in Joule (2026, article 102430). The arXiv preprint has v1 of 24 September 2025 and v2 of 9 June 2026. The arXiv comment also mentions a Zenodo preprint (not opened).
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the arXiv v2 author version in full with `fetch-source` (main text, declarations and Supplemental Notes S1–S5). Page numbers below are from that PDF. The journal version and v1 were not read. Quotes were checked against the v2 text; all kept quotes held.
- One draft quote, the symbol in "scale factor β=1.31", could not be confirmed because the symbol is garbled in the extracted text, so it is paraphrased below.
- Lowered from tier 1 to 2: a useful, well-documented model, but a company-authored estimate from public data rather than measurement.

**Who is behind it.**
- Eight authors, all listed at Microsoft, Redmond; individual roles are not given in the paper. Lavista Ferres "supervised the study" (Author contributions). Declaration of interests: "All authors are Microsoft employees. All analysis is this perspective is based on open-source models and publicly disclosed algorithms and performance metrics."
- Microsoft runs one of the largest AI inference fleets. The paper's policy message, that "alarmist claims drawn from narrow benchmarks should be avoided" (p. 13), aligns with its employer's interests.
- No external funding is stated. The acknowledgements thank Microsoft colleagues.

## Facts

- **Baseline.** "the median energy per query in a baseline of models over 200B parameters is 0.31 Wh (IQR: 0.16–0.60)" (p. 7). The baseline pools three open models: DeepSeek-R1 671B, Llama 3.1 405B and Llama 3.1 Nemotron Ultra 253B (p. 7). It is a Monte Carlo estimate, not a measurement. It assumes 8xH100 nodes at FP8, node power centred on 70% of maximum, PUE between 1.05 and 1.40, 500 input tokens and a median of 300 output tokens (pp. 2–3). ^f1
- **Saturated nodes.** The framework focuses "on at-scale deployments where nodes are saturated through batching, high concurrency, and optimized serving" (p. 2). Throughput comes from NVIDIA TensorRT-LLM benchmark data (p. 3). ^f2
- **Long queries.** For test-time-scaling queries (median 5,000 output tokens) the estimate is "a median estimate of 3.91 Wh per query (IQR: 2.15–7.05)" (p. 8). The throughput model is trained on data "of up to 4,000 output tokens", beyond which "we hold TPS at the plateau ... This simplification likely underestimates energy for very long generation" (p. 3). ^f3
- **Agents are only partly covered.** Agentic workflows are treated as multiple queries, but "additional orchestration, tool calling and long context management overhead leading to increased energy use are out of scope of this study" (p. 3). ^f4
- **Overestimates in other studies.** Benchmarks run outside production (AI Energy Score at about 1.01 Wh for Llama 3.1 70B; IEA at about 1.25 Wh for Mixtral 8x22B and 2.25 Wh for DeepSeek-R1) "did not consider basic in-production optimization techniques, including batching and inference acceleration, leading to 4–20× overestimation of energy per query" (p. 5). Comparisons rely on author normalisations, for example "a throughput gain of 1.7x for quantization at FP8 compared to BF16 or FP16" (Table 1 caption, p. 5). ^f5
- **Efficiency pathways.** Model, serving and hardware improvements are simulated one category at a time; the Figure 2 caption calls them "independent and non-additive". The 8–20x combined figure is arithmetic: "For a conservative illustrative stack (about ~1.5× from hardware/datacenter advances, ~2× from serving/workflow optimization, and ~2.5–3× from model improvements), the overall reduction is ~8–9×", and an optimistic stack gives about 20x (p. 10). ^f6
- **A billion queries a day.** "The naïve “Baseline” scenario leads to 0.73 GWh" per day, after a 1.31 scale factor "to account for non-uniform demand, networking, and redundancy at rack and datacenter level" (p. 11; derived in Supplemental Note S5). With 10% long queries, "having 10% of total queries be long inference can more than double the daily energy footprint", and with efficiency gains the mixed case is 0.8 GWh (p. 11). ^f7
- **Sensitivity.** Making node power rise with throughput, instead of treating the two as independent, raised the median by 3% for ordinary queries, but "the median energy per query increased by 20%" for long queries (Supplemental Note S4). ^f8
- **Inconsistencies in the supplement.** Supplemental Note S2 says "in-distribution R2 has a median of 0.921", but the table row is labelled "Leave-one-out cross-validation R2". It also lists an R2 (0.893) for Nemotron Ultra, which the text says uses "directly the maximum TPS" rather than the regression. Note S5 assumes "node peak power" of 11.3 kW, against 10.2 kW for an 8xH100 node in Methods (p. 3). ^f9

## Views

- **Oviedo et al.: public estimates are inflated.** Their first conclusion is that "Non-production energy use per query is overestimated", by 4–20x, so "alarmist claims drawn from narrow benchmarks should be avoided" (p. 13). ^v1
- **The authors: efficiency can contain test-time scaling, but rebound is possible.** Line-of-sight measures "can plausibly yield 8–20× line-of-sight reductions" (p. 13). They also caution: "Efficiency gains do not guarantee lower absolute energy use", and a rebound effect "can increase total inference energy even as systems become more efficient" (p. 12). ^v2
- **The authors: inference is a manageable grid load.** Even 10 billion queries a day would be about 1.2 TWh a year, "about ~5.5% of the current energy use by large hyperscalers such as Microsoft or Google". "The greatest strain on power grids from new AI workloads is not from inference energy use, but from training loads, the rapid rate of AI adoption, and concentrated capacity build-up" (p. 11). ^v3
- **The authors: history suggests over-forecasting.** "In our opinion, the current surge in AI inference demand may seem unprecedented, but it appears to repeat the same historical pattern" of past over-forecasts of digital energy use (p. 12). ^v4

## Summary

The paper builds a bottom-up estimate of the energy per query of large language models served at scale. Energy is node power times PUE, divided by tokens-per-second throughput, times the number of tokens. Throughput comes from published TensorRT-LLM benchmarks on H100s with continuous batching, fitted with a log-linear model. Power, PUE and output length are sampled from distributions.

For three open models above 200B parameters, the median ordinary query (about 300 output tokens) uses 0.31 Wh. That is in line with disclosures from OpenAI (0.34 Wh) and Google (0.24 Wh, [[Measuring the environmental impact of delivering AI at Google Scale]]), and 4–20 times below widely cited benchmark-based estimates. A reasoning-length query of about 5,000 tokens uses 3.91 Wh. The authors list efficiency levers already near production (distillation, quantisation, disaggregated serving, routing, Blackwell hardware) and argue that, stacked, they could cut energy per query 8–20 times. At a billion queries a day the baseline is 0.73 GWh. A 10% share of long queries more than doubles it, and efficiency gains bring that back to 0.8 GWh.

The paper is a careful corrective to estimates from unbatched benchmarks. But it is a model, not a measurement of any provider's fleet, and its authors work for a major inference provider. The long-query figure is probably an underestimate, as the authors say. Agent orchestration and tool calls are excluded. The 8–20x range multiplies category gains that were simulated separately. The authors themselves flag rebound, and nothing in the paper estimates total future demand.

## Key numbers

- Baseline ordinary query: 0.31 Wh, IQR 0.16–0.60 (p. 7).
- Long (test-time scaling) query: 3.91 Wh, IQR 2.15–7.05 (p. 8).
- Non-production estimates are 4–20x too high, per the authors (p. 5).
- Efficiency stack: about 8–9x conservative, about 20x optimistic (p. 10).
- 1 billion queries/day: 0.73 GWh baseline; more than double with 10% long queries; 0.8 GWh with efficiency gains (p. 11).
- Datacentre scale factor 1.31 (p. 11; Supplemental Note S5).
- Coupling power to throughput: +3% (ordinary), +20% (long) median energy (Supplemental Note S4).

## Methods and limits

- **Modelled, not measured.** Public benchmark throughput, assumed power and PUE distributions; open models stand in for proprietary ones.
- **Single-node view.** The authors note it "does not fully capture inter-node orchestration overhead, ramp-up dynamics, token throughput and power utilization correlation, or network latency" (p. 12).
- **Long-generation plateau.** Throughput is held flat beyond 4,000 output tokens, which understates long-query energy.
- **Agentic overhead excluded.** Tool calls, orchestration and long-context prefill are out of scope.
- **Combined savings are arithmetic.** Category gains were simulated separately and then multiplied by hand.
- **Supplement inconsistencies.** See ^f9; replication should check the code ("Analysis scripts will be open sourced at the time of publication", p. 13).
- **Versions.** The Joule version was not compared with arXiv v2.
