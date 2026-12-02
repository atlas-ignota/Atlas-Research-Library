---
type: source
kind: paper
title: "Measuring the environmental impact of delivering AI at Google Scale"
author: ["Elsworth, Cooper", "Huang, Keguo", "Patterson, David", "Schneider, Ian", "Sedivy, Robert", "Goodman, Savannah", "Townsend, Ben", "Ranganathan, Parthasarathy", "Dean, Jeff", "Vahdat, Amin", "Gomes, Ben", "Manyika, James"]
issued: 2025-08-21
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.15734"
arxiv: "2508.15734"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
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

# Measuring the environmental impact of delivering AI at Google Scale

**Provenance.** An arXiv preprint (v1 only, 21 August 2025) by Google staff. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole paper (main text, acknowledgements and Appendix A) with `fetch-source` and checked every quote kept; all held. The figures are images and were read only through their captions.

**Who is behind it.**
- All twelve authors are listed at Google, Mountain View; the paper gives no roles. Patterson and Dean co-authored earlier papers on the carbon footprint of machine learning, which this paper cites (references 2 and 5).
- **Google is measuring its own product**, using internal telemetry that outsiders cannot check. No funding or competing-interest statement is given; the acknowledgements thank only Google colleagues.
- The paper promotes Google's efficiency work. For example, it calls Google data centres "among the industry’s most efficient" (§4.3), and its comparisons ("less energy than watching nine seconds of television") are framed for a public audience (Abstract).

## Facts

- **Headline.** "the median energy consumption for a Gemini Apps text prompt in May 2025 is 0.24 Wh" (§4.1). Of this, active accelerators are 0.14 Wh (58%), host CPU and DRAM 0.06 Wh (25%), idle reserved machines 0.02 Wh (10%) and data-centre overhead 0.02 Wh (8%) (§4.1, Table 1). Original to this paper. ^f1
- **How it is measured.** The "Comprehensive Approach" is "based on internal telemetry deployed across Google’s AI serving fleet". It includes "all supporting models for scoring, ranking, classification, and other prompt routing tasks", and divides machine energy by prompt counts over "a day or longer" (§3.2). ^f2
- **The median is a model-level median.** "we first determine the average energy/prompt for each model, and then rank these models by their energy/prompt values. We then construct a cumulative distribution of text prompts along this energy-ranked list to identify the model that serves the 50-th percentile prompt" (§3.4). The authors chose the median because the distribution is skewed by "small subsets of prompts served by models with low utilization or with high token counts" (§3.4). ^f3
- **Narrow comparison.** A narrower "Existing Approach" gives 0.10 Wh. It counts only active accelerator energy and "subsamples energy consumption data from the top 10% most energy-efficient data centers" (§3.2). So the 2.4-fold gap between the two methods mixes a wider boundary with a different sample (§4.1). ^f4
- **Exclusions.** External networking and end-user devices are excluded for "a lack of operational control". Data-centre networking "is estimated to be negligible for an AI assistant text prompt", and "LLM training & data storage" are out of scope (§3.1). ^f5
- **Emissions and water.** Emissions use "the previous calendar-year’s average annual grid emission factors across Google data centers, following marketbased (MB) standards" (§3.3). For 2024 that was 94 gCO2e/kWh market-based against 345 gCO2e/kWh location-based (§3.3). Water is consumption for cooling at a fleet-average WUE of "1.15 L/kWh" (§3.3). The comprehensive figures are 0.03 gCO2e and 0.26 mL of water per median prompt (Table 2). ^f6
- **Inconsistency in the paper.** For the narrow method, Table 2 lists 0.02 gCO2e and 0.12 mL, but the §4.2 text gives "0.01 gCO2e and 0.15 mL of water consumption". The comprehensive values agree in both places. ^f7
- **One-year change.** "By tracking these metrics from May 2024 to May 2025, we demonstrate a 44x reduction in the total emissions per median Gemini Apps text prompt over 12 months" (§4.3). This includes "A 33x reduction in per-prompt energy consumption driven by software efficiencies—including a 23x reduction from model improvements, and a 1.4x reduction from improved machine utilization" (§4.3). These are changes in the median-prompt metric, not in Google's total electricity use. ^f8
- **Overhead multiplier.** "a scaling of 1.72 would need to be applied to active AI accelerator energy consumption to include the energy consumed in a production serving environment, compared to a 2 times scaling from existing estimates" (§4.1). ^f9

## Views

- **Google authors: narrow measurements understate serving energy.** "the environmental impact of AI serving can be significantly underestimated by existing, narrower measurement approaches" (§5). They call for a standard, comprehensive measurement boundary so that figures from different providers can be compared (§5). ^v1
- **Google authors: why their figures are lower than outside estimates.** Their per-prompt numbers are "one or two orders of magnitude smaller than many existing estimates or measurements of AI inference benchmarks". They attribute this to in-situ measurement, to open models in benchmarks being "likely not at the Pareto frontier", and to efficient batching at scale (§5). ^v2
- **Google authors: scale still matters.** "While the impact of a single prompt is low compared to many daily activities, the immense scale of user adoption globally means that continued focus on reducing the environmental cost of AI is imperative" (§5). ^v3

## Summary

Google instrumented its Gemini Apps serving fleet and reports the energy, emissions and water used per text prompt. Its main contribution is a broad measurement boundary. The boundary counts the accelerators, the host CPU and memory, machines held idle for reliability, data-centre overhead, and supporting models that route and score prompts. On that basis the median Gemini Apps text prompt in May 2025 used 0.24 Wh, 0.03 gCO2e (market-based) and 0.26 mL of water. A narrower benchmark-style method gives 0.10 Wh. Over May 2024 to May 2025 the median prompt's energy fell 33-fold and its emissions 44-fold, mostly through model changes.

The paper is first-party data that outsiders could not otherwise get, and it is clear about what is excluded. But the headline is easy to misuse. The "median" is the average energy of the model that serves the middle prompt once models are ranked by average energy. It deliberately ignores long, heavy prompts, and it says nothing about total demand. Multiplying it by prompt volume would not give Google's total serving energy. No model mix, token counts or prompt volumes are disclosed, so others cannot normalise or replicate the result. The emissions figures depend on market-based accounting, which credits Google's clean-energy purchases. The 33-fold fall partly reflects which models serve the median prompt. Compare the Microsoft-authored modelling in [[Energy Use of AI Inference, Efficiency Pathways, and Test-Time Scaling]], which uses public data and treats long-reasoning queries separately.

## Key numbers

- Median Gemini Apps text prompt, May 2025: 0.24 Wh, 0.03 gCO2e, 0.26 mL water (§4.1, Table 2).
- Breakdown: accelerators 0.14 Wh (58%), CPU and DRAM 0.06 Wh (25%), idle 0.02 Wh (10%), overhead 0.02 Wh (8%) (§4.1).
- Narrow method: 0.10 Wh, 2.4 times lower (§4.1).
- May 2024 to May 2025: 33x less energy per median prompt (23x from models, 1.4x from utilisation), 44x less emissions (§4.3).
- Emission factors: 2024 market-based 94 gCO2e/kWh against 345 location-based; WUE 1.15 L/kWh (§3.3).

## Methods and limits

- **Self-measurement.** Internal telemetry; no outside audit or replication is possible.
- **Model-level median.** The aggregate is not a median of individually metered prompts, and it is not a mean, so it cannot be scaled up to total demand or used for agentic workloads.
- **Product mix.** The trend metric can change when the mix of serving models changes, not only when a fixed model becomes more efficient.
- **Boundary.** Training, storage, external networking and user devices are excluded.
- **Accounting choices.** Emissions are market-based with prior-year fleet averages; water covers on-site cooling consumption only.
- **Internal inconsistency.** Table 2 and the §4.2 text disagree on the narrow-method emissions and water figures (see ^f7).
