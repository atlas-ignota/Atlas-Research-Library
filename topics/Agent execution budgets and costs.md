---
type: topic
title: "Agent execution budgets and costs"
areas: ["AI capabilities and trajectory"]
updated: 2026-11-06
written-by: gpt-6
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Agent execution budgets and costs

**Scope.** Agent execution budgets, token accounting, retries, inference-dependent performance and cost per successful task. [[AI inference cost and energy]] covers general serving prices, energy and market structure. [[Cloud budget controls and spending-stop latency]] covers provider caps, billing notifications and request rejection.

**Read this first.** These are attributed readings from library source notes, including their edition, sampling and verification limits. Source-specific study results, proposals, specifications and self-reports retain their stated status; this organization does not recheck original documents or reproduce experiments.

## Overview

- **Frontier running costs rise 3–18x a year, and price control shrinks measured progress.** For GPQA-Diamond Pareto models the time coefficient falls from 1.30 to 0.68 with price held fixed; for the seven record-setting models it stays at 1.00. The paper's "48% higher" compares two different samples. · [MIT f6, f7](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/The%20Price%20of%20Progress%20-%20Price%20Performance%20and%20the%20Future%20of%20AI.md) · Preprint

- **Generic test-time techniques rarely pay.** Majority voting gave no relative economic improvement on any model or dataset; self-refinement improved GPQA-Diamond cost-of-pass by 24.9%. · [Cost-of-Pass f6](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Cost-of-Pass%20-%20An%20Economic%20Framework%20for%20Evaluating%20Language%20Models.md) · Ten models, mid-2024 to early 2025

- **Cyber success keeps rising with token budget.** On 71 capture-the-flag tasks with 50M-token caps, performance kept improving for all ten models; on a 100M-token range, for three of five. · [AISI compute f1, f2](../sources/AI%20infrastructure%20security/2026-10-13/How%20Inference%20Compute%20Shapes%20Frontier%20LLM%20Evaluation.md) · AISI arXiv paper, v3 July 2026; reanalysis of earlier AISI data; five trajectories per task; full text in library

- **Documented overruns do not identify a representative failure rate.** Khan's convenience corpus distinguishes 63 author-confirmed failures from other rows; Agius's runaway-agent account reports prompt-only safeguards and an unvalidated replacement cap [Khan f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Token%20Budgets%20-%20catalog%20of%20LLM-agent%20budget%20overruns.md) [Agius f1–f4](../sources/AI%20security%20and%20control/2026-10-19/When%20Your%20AI%20Agent%20Runs%20Away%20-%20Agius%202026.md).

- **Requested compute and realized adversarial effort are different budgets.** Zaremba and colleagues' selected-success transfers, 25-iteration adaptive attacks and think-less tests use distinct populations and stopping rules. [Trading Inference-Time Compute 2025 f1-f3](../sources/AI%20security%20and%20control/2026-11-05/Trading%20Inference-Time%20Compute%20-%20Robustness%20and%20Adaptive%20Limits.md)

## Facts

- **Frontier running costs rise 3–18x a year, and price control shrinks measured progress.** For GPQA-Diamond Pareto models the time coefficient falls from 1.30 to 0.68 with price held fixed; for the seven record-setting models it stays at 1.00. The paper's "48% higher" compares two different samples. · [MIT f6, f7](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/The%20Price%20of%20Progress%20-%20Price%20Performance%20and%20the%20Future%20of%20AI.md) · Preprint

- **Generic test-time techniques rarely pay.** Majority voting gave no relative economic improvement on any model or dataset; self-refinement improved GPQA-Diamond cost-of-pass by 24.9%. · [Cost-of-Pass f6](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Cost-of-Pass%20-%20An%20Economic%20Framework%20for%20Evaluating%20Language%20Models.md) · Ten models, mid-2024 to early 2025

- **Cyber success keeps rising with token budget.** On 71 capture-the-flag tasks with 50M-token caps, performance kept improving for all ten models; on a 100M-token range, for three of five. · [AISI compute f1, f2](../sources/AI%20infrastructure%20security/2026-10-13/How%20Inference%20Compute%20Shapes%20Frontier%20LLM%20Evaluation.md) · AISI arXiv paper, v3 July 2026; reanalysis of earlier AISI data; five trajectories per task; full text in library

- **Budget sets the measured horizon.** In AISI's July presentation, the current-frontier 80% narrow-task horizon rose from about 2 to 14 human hours as caps went from 2.5M to 50M tokens. On The Last Ones range (estimated at 20 expert-hours), "No model we tested could complete it until it was given a compute budget of at least 30M tokens." · [AISI compute f3, f4](../sources/AI%20infrastructure%20security/2026-10-13/How%20Inference%20Compute%20Shapes%20Frontier%20LLM%20Evaluation.md) · Presentation, not the paper; 78 tasks and 11 models differ from the paper's sample; the horizon conversion is marked forthcoming

- **Late successes and run costs.** About 8% of AISI tasks were solved only when the cap rose "from 10 to 50 million tokens". At the 50M cap, the "average cost per run was around $10" and the maximum below $60. · [AISI scaling f1, f2](../sources/AI%20infrastructure%20security/2026-10-13/Evidence%20for%20inference%20scaling%20in%20AI%20cyber%20tasks.md) · AISI and Irregular blog, March 2026; private selected tasks; costs of evaluation runs, including failures, not of attacks

- **Advertised-price costs differ by 70x between models.** A 100M-token range run is estimated at about $85 for Opus 4.5/4.6, $46 for GLM-5.2 and $1.19 for DeepSeek V4-Pro. On tasks both models solved every time: Opus 4.6 $15.17 against GLM $6.12 per task; Opus 4.5 $12.50 against DeepSeek $0.28. · [AISI open-weight f5, f6](../sources/AI%20infrastructure%20security/2026-10-14/Leading%20Open-Weight%20Models%20on%20Cyber%20-%20AISI%20July%202026.md) · AISI report, July 2026; advertised prices on observed workloads, footnoted "real compute costs may vary"; matched solved subsets, not capability parity

- **Agent swarms trade tokens for speed.** Interpolating vendor benchmark curves, Ord reports swarm-scaling exponents of 0.68 (BrowseComp), 0.57 (SEC-Bench Pro) and 0.48 (Terminal-Bench). · [Ord f1, f2](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Swarm%20Scaling%20-%20Cost%20Speed%20and%20Extrapolation%20Limits.md) · EA Forum post, Sept 2026; reanalysis of vendor charts with AI-assisted regressions; intervals are fit uncertainty only

- **An agentic serving benchmark replays, it does not act.** MLPerf's proposed agentic client rebuilds prompts "from the pre-recorded dataset rather than from live model output", over 613 multi-turn trajectories. It measures serving load (context, concurrency, cache), not task completion. · [MLPerf f1, f2](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Agentic%20Inference%20for%20MLPerf%20-%20Replay%20and%20Capability%20Boundaries.md) · MLCommons announcement, July 2026; vendor authors (NVIDIA, Intel, AMD); the announcement's turn counts do not add up

- **33–171 million concurrent frontier-model agents.** That is the range for shipments through 2027; the central hardware case gives 50–101 million. It assumes full deployment and allocation, and shipment years are not deployment years. · [Li f1, f2](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/How%20many%20AI%20agents%20could%20run%20on%20the%20AI%20chips%20shipped%20through%202027.md) · Epoch report, Oct 2026; scenarios, not confidence intervals

- **Closed-model capacity is inferred from spending.** Assumptions: $30 of API spending per agent-hour, $5 per GB300-hour and a revenue-to-cost multiple of 5–10, giving 0.833–1.667 sessions per GB300. The multiple "does not measure a provider’s margin". Observed TraceLab spending (April–July 2026) was $15.5–$50.2 an hour (GPT-5.6 Sol lowest, Fable 5 highest). · [Li f3, f4](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/How%20many%20AI%20agents%20could%20run%20on%20the%20AI%20chips%20shipped%20through%202027.md) · Assumed; spending from a public dataset of agent sessions

- **Open models give billions of agents; implied spending far exceeds the revenue path.** DeepSeek V4 Pro on a GB300 serves 31.4 sessions per GPU at 50 tokens a second per user, about 1.9 billion concurrent agents; the target excludes time to first token (39.8 s at P90 in one Kimi K3 setup). At 20% effective use the central case implies $2.6–5.3 trillion a year in API-equivalent spending, against about $1 trillion developer revenue by end-2027 at fivefold annual growth. Vendor mix lowers capacity by 7.5–25%. Around-the-clock agents would match the weekly hours of about 140–720 million people. · [Li f5–f8](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/How%20many%20AI%20agents%20could%20run%20on%20the%20AI%20chips%20shipped%20through%202027.md) · One benchmark's replay of Claude Code traces; illustrative, not break-even requirements; hours, not workers

### Budget estimation and control

- BAGEN evaluates five models in four environments through replayed rollout prefixes; online estimation interleaved with acting remains future work. [Lin / Wang 2026 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/BAGEN%20Are%20LLM%20Agents%20Budget-Aware.md).

- Khan's 2026 catalogue retains 110 rows from 21 subprojects, classifying 63 as confirmed production failures and the rest as gaps/requests/borderline cases. It is a convenience sample, not 110 paying-customer incidents or a prevalence estimate; the affine-accounting proposal remains conditional on estimation/provider reporting [Khan f1–f3/v1](../sources/AI%20security%20and%20control/2026-10-19/Token%20Budgets%20-%20catalog%20of%20LLM-agent%20budget%20overruns.md).
- Agius reports 204 PRs and 509 consecutive failed builds across 12 hours, with approximately $700–900 in Bedrock tokens. Existing safeguards were prompt-only; a replacement $10/app/day cap is a repair claim without invoice validation or an independent test, rather than proof of a configured provider-cap failure [Agius f1–f4](../sources/AI%20security%20and%20control/2026-10-19/When%20Your%20AI%20Agent%20Runs%20Away%20-%20Agius%202026.md).

- Chen and colleagues' token-inflation audit flags seven of fifteen anonymized GPT-labelled services after 600 calls, but unknown backend configurations prevent conclusive attribution of deliberate inflation. Its 85.1% macro-average q-AUC integrates sampled activation rates and is not an operating-point detection rate; a tested Qwen3-32B configuration has 7.30% false positives despite lower category averages. The evidence concerns billing-anomaly screening, without authenticating model identity. [Provider-side token inflation 2026 f1-f4](../sources/AI%20infrastructure%20security/2026-11-05/Provider-Side%20Token%20Inflation%20Audit%20-%20Anomaly%20Flags%20and%20Attribution%20Limits.md)

### Cost boundaries and workload choice

- Beyond Benchmarks prices 2,993 requests on two A800 GPUs at an assumed $1.58 per hour; this is an execution-time cost model. [Zhuang / Qiao 2025 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/Beyond%20Benchmarks%20The%20Economics%20of%20AI%20Inference.md).

- The coding-token study evaluates eight models with four runs per SWE-bench Verified problem and carries conversation history forward without compression. [Bai / Huang 2026 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/How%20Do%20AI%20Agents%20Spend%20Your%20Money%20Analyzing%20and%20Predicting%20Token%20Consumption%20in%20Agentic.md).

### Retries and stopping rules

- Zaremba and colleagues' developer robustness study uses forty human red-teamers to collect twenty successful prompts at each of five requested compute levels, then transfers each level's other eighty prompts. Transfer success falls 36% to 19% across levels, while average attempt counts are nonmonotonic (11.0/16.8/15.6/15.9/22.6). A separate adaptive attacker gets up to 25 iterations, and think-less attacks reduce realized compute, especially for o1-mini. Selected-success transfer sets, adaptive budgets and requested versus realized compute require separate denominators; these are not general cost or robustness guarantees. [Trading Inference-Time Compute 2025 v1 f1-f3, v1](../sources/AI%20security%20and%20control/2026-11-05/Trading%20Inference-Time%20Compute%20-%20Robustness%20and%20Adaptive%20Limits.md)

- Restart Economics reanalyzes 13,681 attempts from seven released OpenHands configurations; the trajectories come from the coding-token study rather than independent collection. [Murphy 2026 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/Restart%20Economics%20for%20AI%20Agents%20Cutoffs%2C%20Retries%2C%20and%20Cost%20per%20Resolved%20Task.md).

### Cost boundaries and workload choice

- The Price Reversal study finds listed-price rankings reversing in 106 of 336 model-pair/dataset comparisons, about 32%; workload bills and token-price rankings differ. [Chen / Zhang 2026 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/The%20Price%20Reversal%20Phenomenon%20When%20Cheaper%20Reasoning%20Models%20Cost%20More.md).

- Tokenomics studies 30 ChatDev software tasks using one GPT-5 reasoning model; its review-token shares are specific to that setup. [Salim / Latendresse 2026 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/Tokenomics%20Quantifying%20Where%20Tokens%20Are%20Used%20in%20Agentic%20Software%20Engineering.md).

- The AI-versus-human task-cost analysis assumes inputs for 1,618 of 1,684 compute figures and treats parameter errors as systematic per model; its cost claims depend heavily on imputation. [Binder 2026 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/When%20they%20can%20perform%20a%20task%2C%20AIs%20are%20much%20cheaper%20than%20humans.md).

## Views

- Erol et al. (Stanford) · Model families have economic niches. Gains come from model innovations, not test-time techniques. The core results omit verification, retries and tool costs, and may be optimistic because of contamination. · Proponents of their own metric · [Cost-of-Pass v1–v4](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Cost-of-Pass%20-%20An%20Economic%20Framework%20for%20Evaluating%20Language%20Models.md)

- UK AISI · Measure capability across larger, matched budgets, report feedback and scaffolds, and compare cost per success: low-budget scores can underestimate capability. The open–closed cyber gap gives defenders preparation time, but open release removes provider control. · Government evaluator; independent of the models tested · [AISI scaling v1](../sources/AI%20infrastructure%20security/2026-10-13/Evidence%20for%20inference%20scaling%20in%20AI%20cyber%20tasks.md), [AISI compute v1](../sources/AI%20infrastructure%20security/2026-10-13/How%20Inference%20Compute%20Shapes%20Frontier%20LLM%20Evaluation.md), [AISI open-weight v1](../sources/AI%20infrastructure%20security/2026-10-14/Leading%20Open-Weight%20Models%20on%20Cyber%20-%20AISI%20July%202026.md)

- Ord · Larger agent swarms mainly buy speed with extra total tokens. · Conceptual analyst reanalysing vendor-selected charts; transfer to large research teams is speculative · [Ord v1](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Swarm%20Scaling%20-%20Cost%20Speed%20and%20Extrapolation%20Limits.md)

- MLPerf agentic authors · Multi-turn replay captures serving bottlenecks single-turn tests miss. · Hardware-vendor authors; plausible for context and cache load, not for agent competence · [MLPerf v1](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Agentic%20Inference%20for%20MLPerf%20-%20Replay%20and%20Capability%20Boundaries.md)

- Li (Epoch) · The buildout could run ahead of inference demand. Keeping chips busy needs demand to grow faster than efficiency, "an instance of Jevons' paradox". Near-term shortages can coexist with surplus. · Former NVIDIA serving engineer; scenario author · [Li v1–v3](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/How%20many%20AI%20agents%20could%20run%20on%20the%20AI%20chips%20shipped%20through%202027.md)

- Emberson and Sevilla (Epoch) · They expect demand pressure, with substantial uncertainty. · Authors' views, not Epoch's position · [Crunch v1](../sources/AI%20infrastructure%20security/2026-10-12/Is%20a%20compute%20crunch%20coming.md)

## Contradictions

- **Overcapacity or crunch?** Li: "Demand could fall behind this potential supply" ([Li v1, v3](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/How%20many%20AI%20agents%20could%20run%20on%20the%20AI%20chips%20shipped%20through%202027.md)); Emberson and Sevilla expect demand pressure ([Crunch v1](../sources/AI%20infrastructure%20security/2026-10-12/Is%20a%20compute%20crunch%20coming.md)). Li reconciles them in part: deployment delays can cause near-term shortages alongside long-run surplus.

## Key numbers

- Cost-of-pass halving time (exponential part) · 2.6 months (MATH-500); 7.1 months (AIME-2024) · [Cost-of-Pass f4](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Cost-of-Pass%20-%20An%20Economic%20Framework%20for%20Evaluating%20Language%20Models.md)

- Cyber 80% time horizon, 2.5M vs 50M token caps · about 2 vs 14 human hours · [AISI compute f4](../sources/AI%20infrastructure%20security/2026-10-13/How%20Inference%20Compute%20Shapes%20Frontier%20LLM%20Evaluation.md)

- Cyber evaluation runs: 50M tokens (actual); 100M-token range (advertised prices) · about $10 average, under $60 maximum; $1.19 (DeepSeek V4-Pro) to about $85 (Opus) · [AISI scaling f1](../sources/AI%20infrastructure%20security/2026-10-13/Evidence%20for%20inference%20scaling%20in%20AI%20cyber%20tasks.md), [AISI open-weight f5](../sources/AI%20infrastructure%20security/2026-10-14/Leading%20Open-Weight%20Models%20on%20Cyber%20-%20AISI%20July%202026.md)

- Concurrent frontier-model agents, shipments through 2027; observed agent API spend · 33–171 million (central 50–101 million); $15.5–$50.2 an hour · [Li f1, f4](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/How%20many%20AI%20agents%20could%20run%20on%20the%20AI%20chips%20shipped%20through%202027.md)

## Open questions

- What inference budget must an evaluation spend before a negative capability result means anything, and should compute or monitoring thresholds be stated in tokens, dollars or FLOP? AISI shows results still rising at 50M–100M tokens ([AISI compute f2](../sources/AI%20infrastructure%20security/2026-10-13/How%20Inference%20Compute%20Shapes%20Frontier%20LLM%20Evaluation.md)); see [[Compute thresholds and hardware verification]].

- Does a fixed capability get cheaper as fast on long agentic tasks? Coding already falls at about half the maths rate in log terms (27.5% against 50–52% a quarter).

- How quickly could robots scale up: Benjamin Todd's 2025 sketch. AI inference (about $10 an hour at 2025 prices) dominates a humanoid robot's operating cost and, at about 3x a year algorithmic efficiency, becomes negligible within six years.

## Gaps

Full workflow costs remain incomplete: failed attempts, human review, fallback, caching and training/search costs are not measured on a common basis.

## Sources

- [How Far Behind the Frontier are Leading Open Weight Models on Cyber?](../sources/AI%20infrastructure%20security/2026-10-14/Leading%20Open-Weight%20Models%20on%20Cyber%20-%20AISI%20July%202026.md) · tier 1 · report · 2026
- [How Inference Compute Shapes Frontier LLM Evaluation](../sources/AI%20infrastructure%20security/2026-10-13/How%20Inference%20Compute%20Shapes%20Frontier%20LLM%20Evaluation.md) · tier 1 · paper · 2026
- [When they can perform a task, AIs are much cheaper than humans](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/When%20they%20can%20perform%20a%20task%2C%20AIs%20are%20much%20cheaper%20than%20humans.md) · tier 1 · post · 2026
- [The More It Says, the More You Pay: A Black-Box Audit of Provider-Side Token Inflation in LLM Services](../sources/AI%20infrastructure%20security/2026-11-05/Provider-Side%20Token%20Inflation%20Audit%20-%20Anomaly%20Flags%20and%20Attribution%20Limits.md) · tier 1 · paper · 2026
- [BAGEN: Are LLM Agents Budget-Aware?](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/BAGEN%20Are%20LLM%20Agents%20Budget-Aware.md) · tier 2 · paper · 2026
- [Beyond Benchmarks: The Economics of AI Inference](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/Beyond%20Benchmarks%20The%20Economics%20of%20AI%20Inference.md) · tier 2 · paper · 2025
- [Cost-of-Pass: An Economic Framework for Evaluating Language Models](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Cost-of-Pass%20-%20An%20Economic%20Framework%20for%20Evaluating%20Language%20Models.md) · tier 2 · paper · 2025
- [Evidence for inference scaling in AI cyber tasks: Increased evaluation budgets reveal higher success rates](../sources/AI%20infrastructure%20security/2026-10-13/Evidence%20for%20inference%20scaling%20in%20AI%20cyber%20tasks.md) · tier 2 · report · 2026
- [How Do AI Agents Spend Your Money? Analyzing and Predicting Token Consumption in Agentic Coding Tasks](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/How%20Do%20AI%20Agents%20Spend%20Your%20Money%20Analyzing%20and%20Predicting%20Token%20Consumption%20in%20Agentic.md) · tier 2 · paper · 2026
- [How many AI agents could run on the AI chips shipped through 2027?](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/How%20many%20AI%20agents%20could%20run%20on%20the%20AI%20chips%20shipped%20through%202027.md) · tier 2 · report · 2026
- [Is a compute crunch coming?](../sources/AI%20infrastructure%20security/2026-10-12/Is%20a%20compute%20crunch%20coming.md) · tier 2 · post · 2026
- [Restart Economics for AI Agents: Cutoffs, Retries, and Cost per Resolved Task](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/Restart%20Economics%20for%20AI%20Agents%20Cutoffs%2C%20Retries%2C%20and%20Cost%20per%20Resolved%20Task.md) · tier 2 · paper · 2026
- [Swarm Scaling](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Swarm%20Scaling%20-%20Cost%20Speed%20and%20Extrapolation%20Limits.md) · tier 2 · post · 2026
- [The Price of Progress: Price Performance and the Future of AI](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/The%20Price%20of%20Progress%20-%20Price%20Performance%20and%20the%20Future%20of%20AI.md) · tier 2 · paper · 2025
- [The Price Reversal Phenomenon: When Cheaper Reasoning Models Cost More](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/The%20Price%20Reversal%20Phenomenon%20When%20Cheaper%20Reasoning%20Models%20Cost%20More.md) · tier 2 · paper · 2026
- [Agentic Inference for MLPerf Inference](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Agentic%20Inference%20for%20MLPerf%20-%20Replay%20and%20Capability%20Boundaries.md) · tier 3 · article · 2026
- [Tokenomics: Quantifying Where Tokens Are Used in Agentic Software Engineering](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/Tokenomics%20Quantifying%20Where%20Tokens%20Are%20Used%20in%20Agentic%20Software%20Engineering.md) · tier 3 · paper · 2026
- [Token Budgets: An Empirical Catalog of 63 LLM-Agent Budget-Overrun Incidents, with an Affine-Typed Rust Mitigation as a Case Study](../sources/AI%20security%20and%20control/2026-10-19/Token%20Budgets%20-%20catalog%20of%20LLM-agent%20budget%20overruns.md) · tier 2 · paper · 2026
- [When Your AI Agent Runs Away: 204 PRs, $900 Wasted, and the 3-Layer Fix](../sources/AI%20security%20and%20control/2026-10-19/When%20Your%20AI%20Agent%20Runs%20Away%20-%20Agius%202026.md) · tier 2 · post · 2026
- [Trading Inference-Time Compute for Adversarial Robustness](../sources/AI%20security%20and%20control/2026-11-05/Trading%20Inference-Time%20Compute%20-%20Robustness%20and%20Adaptive%20Limits.md) · tier 2 · paper · 2025
