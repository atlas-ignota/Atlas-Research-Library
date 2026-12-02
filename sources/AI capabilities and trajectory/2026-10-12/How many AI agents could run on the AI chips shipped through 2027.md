---
type: source
kind: report
title: "How many AI agents could run on the AI chips shipped through 2027?"
author: ["Li, Jason", "Epoch AI"]
issued: 2026-10-02
publisher: "Epoch AI"
link: "https://epoch.ai/publications/estimating-the-agent-population"
accessed: 2026-10-12
license: "CC BY (Epoch AI site notice)"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI inference cost and energy","Automating AI research and the intelligence explosion","Agent execution budgets and costs"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How many AI agents could run on the AI chips shipped through 2027?

**Provenance.**
- An Epoch AI report dated 2 October 2026. The page licence reads: "Epoch AI’s work is free to use, distribute, and reproduce provided the source and authors are credited under the Creative Commons Attribution license".
- Code is at https://github.com/epoch-research/compute-to-agents (Appendix D). The repository, including the README and discrepancy file the dot described, was not opened, so the dot's statements about it were removed.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole page text with `fetch-source` (main text, Appendices A–D, notes and author note) and checked every quote kept; all held. Figures were seen only through their captions.
- Lowered from tier 1 to 2: transparent scenario accounting, but driven by assumptions rather than measurement.

**Who is behind it.**
- Jason Li "is a researcher at Epoch AI, where he studies topics related to AI inference. Before Epoch, he worked at NVIDIA on LLM serving and inference optimization" (About the authors). Reviewers thanked include Jaime Sevilla, Venkat Somala and Josh You.
- Epoch AI is a nonprofit. Its transparency page, read the same day, lists Coefficient Giving as its largest funder and a May 2026 general-support grant of $195,000 from the Survival & Flourishing Fund. It has done paid work for AI labs, and "We invest part of our funds in semiconductor and AI stocks".
- **Third-party inputs.** HBM shipments are reconstructed from TrendForce releases. Open-model capacity comes from SemiAnalysis's AgentX benchmark, and closed-model spending from the public TraceLab dataset of agent sessions.

## Facts

- **Headline capacity.** "Shipments through 2027 could support 33–171 million frontier-model agents" across hardware and serving-cost assumptions. Under the central hardware assumption the figure is "50–101 million with shipments through 2027", all "assuming full deployment and allocation to these workloads" (Estimating future capacity; Figure 7 caption; Potential agent capacity and spending). ^f1
- **Shipment year is not deployment.** "These shipment years identify the hardware included in each estimate; deployment follows later" (Estimating future capacity). The conversion "assumes complete systems with sufficient compute, interconnect, host DRAM, and serving software comparable to the reference GB300 system" (note 9). ^f2
- **Closed-model method.** Closed-model capacity is inferred from spending, not measured: agents per GB300 = G x K / S. The main assumptions are API spending S = $30 per agent-hour, GPU rental G = $5 per GB300-hour, and a revenue-to-serving-cost multiple K of 5–10 (How we estimate agent capacity). These give 0.833–1.667 sessions per GB300 (Table 1). K "is an assumed revenue/cost multiple. It does not measure a provider’s margin" (note 5). ^f3
- **Observed agent spending.** In TraceLab sessions (23 April to 24 July 2026), pooled API-equivalent costs were "$18.2/hour for GPT-5.5 , $15.5 for GPT-5.6 Sol, $24.3 for Opus 4.8, and $50.2 for Fable 5". The $30 reference "sits slightly towards the higher end" (Closed frontier models; Table A2). ^f4
- **Open-model scenario.** DeepSeek V4 Pro on GB300 gives "31.4 agent sessions per GPU at 50 TPS/user and 14.4 at 100 TPS/user". Scaled to projected supply, this gives "approximately 1.9 billion concurrent agents" (Figure 9 text; Overview). The 50 TPS target is a P90 streaming speed that "excludes the time to first token (TTFT)". In one Kimi K3 configuration the P90 time to first token was 39.8 seconds at the 50 TPS target (Speed targets; Table A1). ^f5
- **Spending scenario.** At 20% effective use (40% allocation, 50% utilisation), the central case implies "$2.6–5.3 trillion a year in API-equivalent spending", against roughly "$1 trillion in developer revenue by end-2027 at fivefold annual growth" (Overview). "These spending estimates are not break-even revenue requirements" (note 2). The $1 trillion figure is "an illustrative growth scenario, not a forecast" (note 14). ^f6
- **Vendor mix.** "The main estimate applies Nvidia’s serving performance to all eligible HBM, including memory used by other vendors". Plausible vendor mixes lower capacity by 7.5–25% (Appendix B, Table B5). ^f7
- **Working-hour comparison.** Agents running 168 hours a week "could work as many weekly hours as about 67–240 million people from hardware shipments through 2026, and about 140–720 million from shipments through 2027". The author adds: "These comparisons count working hours alone" (Potential agent capacity and spending). ^f8

## Views

- **Li: the buildout could outrun demand.** "These estimates suggest a risk that the compute buildout could run ahead of inference demand" (Conclusion). "Demand could fall behind this potential supply, creating an overabundance of capacity" (Potential agent capacity and spending). ^v1
- **Li: efficiency cuts both ways.** Falling prices for a given level of performance mean "More efficient models and serving systems, however, reduce the hardware required for each task". Maintaining utilisation would need demand to grow faster than efficiency, "an instance of Jevons’ paradox" (Conclusion). ^v2
- **Li: near-term shortages can coexist with surplus capacity.** Deployment bottlenecks such as powered data-centre space delay hardware coming online. "Deployment delays give demand more time to grow" (Conclusion). ^v3

## Summary

The report asks how many AI agents the accelerators shipped in 2025–27 could run at once. It uses high-bandwidth memory shipments as the common measure of supply across vendors, counted in units of 288 GB (one GB300 GPU). Memory from newer HBM4 systems is assumed to support twice as many agents per GB. For open models, agents per GPU come from a published benchmark that replays real Claude Code sessions at fixed output speeds. For closed frontier models, whose serving details are secret, the author works back from what an hour of agent work costs at API prices ($30), an assumed ratio of API revenue to serving cost (5–10x), and a GPU rental price ($5 per hour).

The central result is 50–101 million concurrent frontier-model agents from shipments through 2027, or 33–171 million across all scenarios. These would supply the weekly working hours of 140–720 million full-time workers. Cheaper open models raise the count to billions. Valued at today's API prices, using just 20% of central capacity would mean $2.6–5.3 trillion a year in spending, several times a fivefold-growth path for AI developer revenue. The author concludes that the buildout risks running ahead of demand.

The method is more useful than the totals. The closed-model estimate is accounting, not measurement. The spending term cancels out once the revenue-to-cost ratio is fixed, so it is not an independent demand estimate. A price rise alone changes the inputs without changing physical capacity, as note 5 says. Working-hour equivalents are not worker equivalents: agent sessions include tool waits, the quality of output varies, and today's workloads are held fixed. Compare [[Inference economics of language models]] on why speed and cost trade off, [[Is a compute crunch coming]] (Epoch) on near-term supply, [[Will Huawei catch up to Nvidia by 2030]] on the same memory bottleneck, and [[The plunging price of thought]] on falling prices.

## Key numbers

- Concurrent frontier-model agents, shipments through 2027: 33–171 million (all scenarios); 50–101 million (central hardware) (Estimating future capacity; Table B3).
- Through 2026: 16–56 million (all scenarios); about 20–40 million (central) (Potential agent capacity; Appendix B).
- Assumptions: $30 per agent-hour, $5 per GB300-hour, revenue/cost 5–10x, HBM4 uplift 2x (tested 1–4x) (How we estimate agent capacity).
- HBM shipments: 2.21, 3.75 and 5.81 billion GB in 2025, 2026 and 2027 (estimates) (Table 4).
- DeepSeek V4 Pro: 31.4 sessions/GPU at 50 TPS, about 1.9 billion agents (Figure 9; Overview).
- 20% use: $2.6–5.3 trillion a year against about $1 trillion developer revenue by end-2027 (Overview; notes 13–14).
- Working-hour equivalent: 140–720 million full-time employees (Potential agent capacity and spending).

## Methods and limits

- **Scenarios, not forecasts.** The ranges "represent scenarios rather than confidence intervals" (note 12); full deployment and allocation are assumed.
- **Closed-model capacity is assumed.** It is derived from API spending and an assumed revenue/cost ratio, not hardware measurements.
- **Benchmark transfer.** Open-model results use one benchmark's replay of Claude Code traces; Nvidia GB300 performance is applied to all vendors' memory.
- **Sessions are not decoding streams.** A session includes tool waits; speed targets exclude time to first token.
- **Fixed workloads and prices.** Current model and task requirements are held fixed, and efficiency gains are not passed through to prices (note 15).
- **Supply reconstruction.** HBM totals and generation shares are reconstructed or assumed from TrendForce statements.
- **Code not checked.** The code repository was not audited.
