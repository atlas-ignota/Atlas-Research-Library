---
type: source
kind: paper
title: "Cost-of-Pass: An Economic Framework for Evaluating Language Models"
author: ["Erol, Mehmet Hamza", "El, Batu", "Suzgun, Mirac", "Yuksekgonul, Mert", "Zou, James"]
issued: 2025-04-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2504.13359"
arxiv: "2504.13359"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI inference cost and energy","Agent execution budgets and costs"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Cost-of-Pass: An Economic Framework for Evaluating Language Models

**Provenance.**
- An arXiv preprint, v1 posted 17 April 2025 and v2 on 26 February 2026. The v2 PDF is headed "Published as a conference paper at ICLR 2026"; the ICLR proceedings version itself was not checked. Code is at https://github.com/mhamzaerol/Cost-of-Pass (not opened).
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the v2 PDF with `fetch-source` (main text, acknowledgments, Appendix B, C.1–C.2, C.8 and D in full; other appendices only where cited) and checked every quote kept; all held.

**Who is behind it.**
- Five Stanford University authors (Erol, El and Suzgun co-first; Yuksekgonul and Zou co-senior).
- Funding, from the acknowledgments: "MHE gratefully acknowledges support from the Fulbright Foreign Student Program. BE gratefully acknowledges the support of the Stanford Knight-Hennessy Scholarship. MS gratefully acknowledges the support of an HAI-SAP Fellowship and a Google PhD Fellowship." No competing-interest statement was seen. No Google model is among those evaluated.
- The authors propose and advocate their own metric.

## Facts

- **The metric.** Cost-of-pass is per-attempt cost divided by success probability: "the expected number of attempts to obtain the first correct solution is 1/Rm(p), assuming independent trials" (§2.2). A model that never succeeds gets "the cost-of-pass becomes infinite" (§2.2). ^f1
- **Human fallback.** The frontier is the minimum over models and a human expert, who is assumed near-perfect: "We assume experts typically achieve near-perfect correctness (Rexpert(p) ≈ 1) for tasks they are qualified for" (§2.4). In the experiments expert pay is set "to the upper-bound value to ensure the approximation of the expert accuracy being 1" (Appendix B). Human costs are estimated from qualifications, pay rates and time per problem, not measured (§2.6.1; Appendix A). ^f2
- **Design.** Ten models in three price-defined families (lightweight, under "$1 per million input and output tokens"; large; reasoning) on six benchmarks (Two-Digit Addition, GSM8K, BBQ, GPQA-Diamond, MATH-500, AIME-2024) (§3.1). "we sample up to 128 instances and run each model" "n = 8 times" (Appendix B; the extracted text shows a stray "§" between the two parts, probably a footnote or symbol artefact). Prices are list API prices from the original providers, with open models all served by TogetherAI (Appendix B, Table 4). ^f3
- **Cost trend.** Fitting a e^(−bt) + c to the frontier, "for complex quantitative tasks, between May 2024 and February 2025, the frontier cost-of-pass for MATH-500 halved approximately every 2.6 months, whereas for AIME-2024, the halving time was 7.1 months" (§3.3). The halving time is "for the exponential component of the cost", not the total (§3.3). Original to this paper. ^f4
- **Which families mattered.** In the leave-one-family-out analysis, reasoning models account for 74.4% (MATH-500) and 81.0% (AIME 2024) of the frontier improvement; lightweight models 93.5% on Two-Digit Addition; large models 44.7% on BBQ and 33.3% on GPQA-Diamond (Figure 3). ^f5
- **Inference-time techniques.** "majority voting (despite potentially enhancing accuracy) does not offer relative economic improvement across the tested models and datasets"; self-refinement gave "24.9% improvement on GPQA-Diamond"; the budget-aware TALE-EP helped on more tasks (§3.5, Table 2). ^f6
- **Agentic extension.** On Tau-bench "We sample 8 tasks per category (airline, retail), totaling 16 tasks", with "4 independent trials per run". The human baseline is a call-centre wage of $20.59 an hour and "an average of 6 minutes per task (Zendesk, 2025), which yields $2.06 per task" (Appendix C.2). ^f7
- **The authors' own stress test.** The metric "has a structural weak spot that an extremely cheap yet essentially random agent can appear economically optimal, despite being useless (or even malicious)". A Llama-3.1-8B random guesser beat every reported model on BBQ and GPQA-Diamond (Appendix C.8, Table 13). ^f8

## Views

- **Erol et al.: different model families have different economic niches.** "lightweight models are most cost-effective for basic quantitative tasks, large models for knowledge-intensive ones, and reasoning models for complex quantitative problems, despite higher per-token costs" (Abstract). ^v1
- **The authors: progress comes from models, not test-time tricks.** "complementary model-level innovations are the primary drivers of cost-efficiency" (Abstract); "common inference-time techniques typically increase the cost-of-pass" (§5). They qualify this for risk-averse settings, where heavier techniques could win (Appendix D.3). ^v2
- **The authors: the core results leave out real deployment costs.** The evaluations omit "evaluation/verification overheads, wait times, invocation retries, tool-call charges etc." (Appendix D.3). They suggest adding verification by an expert, tool costs and losses from failures to the cost vector (Appendix D.1). ^v3
- **The authors: results may be optimistic.** Public benchmarks may be in training data, so the findings "may provide an optimistic view of the attainable economic frontier" (Appendix D.3). ^v4

## Summary

The paper borrows the production-frontier idea from economics to put accuracy and cost into one number. For each problem, cost-of-pass is the expected dollar cost of getting one correct answer: cost per attempt divided by the chance an attempt succeeds, assuming independent retries. The "frontier" is the cheapest option among available models and a human expert, who is assumed always to succeed at an estimated wage. Averaging the per-problem frontier across a benchmark gives a cost index that can be tracked as models are released.

On ten models released May 2024 to February 2025 and six benchmarks, the authors find that cheap models dominate easy arithmetic, large models matter for knowledge questions, and reasoning models dominate competition mathematics despite their higher token prices. The fitted exponential part of the frontier halved every 2.6 months on MATH-500 and every 7.1 months on AIME-2024. Majority voting never lowered cost-of-pass, and self-refinement helped only on knowledge tasks.

The paper is mainly useful as a way of thinking about "cost per correct output" rather than cost per token. Its own appendices show the main caveats. The cost of recognising success (verification) is not counted. The model with the lowest cost on each problem is picked after the fact, which assumes a perfect router. Human costs are assumed, not measured. A random guesser can "win" on multiple-choice tests. The agentic test covers only 16 Tau-bench tasks. Compare the broader price-trend work in [[The plunging price of thought]] and [[The Price of Progress - Price Performance and the Future of AI]]. The paper cites the NeurIPS 2025 workshop version of the latter as Gundlach et al. (2025).

## Key numbers

- 10 models, 6 benchmarks, up to 128 instances each, 8 runs per model and problem (§3.1; Appendix B).
- Halving time of the exponential component, May 2024 to February 2025: 2.6 months (MATH-500), 7.1 months (AIME-2024) (§3.3).
- Reasoning models' share of the frontier improvement: 74.4% (MATH-500), 81.0% (AIME 2024) (Figure 3).
- Self-refinement gain on GPQA-Diamond: 24.9%; majority voting: 0% everywhere (§3.5, Table 2).
- Tau-bench: 16 tasks, 4 trials, human baseline $2.06 per task (Appendix C.2).

## Methods and limits

- **Perfect routing after the fact.** The frontier takes the cheapest model separately for each problem, then averages. No router is built or tested.
- **Small samples per problem.** Success rates come from 8 runs. A model with 0 of 8 successes is given infinite cost, so the human baseline takes over for that problem.
- **Assumed human costs.** Expert pay and time are estimated from dataset documentation, tutoring rates and similar sources; human success is assumed, not measured. Hybrid human-AI workflows are not modelled (Appendix D.3).
- **Prices, not compute.** Costs are list API prices at one point in time, and the "lightweight" family is itself defined by price.
- **Narrow window and model set.** Ten models from mid-2024 to early 2025; one prompt and one set of sampling settings.
- **No uncertainty on the trends.** Appendix C.7 gives bootstrap intervals for Table 1, but the halving times come from a three-parameter curve fit on a handful of release dates.
