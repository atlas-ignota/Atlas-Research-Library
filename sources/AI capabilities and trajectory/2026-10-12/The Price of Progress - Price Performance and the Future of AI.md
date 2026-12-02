---
type: source
kind: paper
title: "The Price of Progress: Price Performance and the Future of AI"
author: ["Gundlach, Hans", "Lynch, Jayson", "Mertens, Matthias", "Thompson, Neil"]
issued: 2025-11-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.23455"
arxiv: "2511.23455"
accessed: 2026-10-12
license: "arXiv perpetual non-exclusive license (http://arxiv.org/licenses/nonexclusive-distrib/1.0/)"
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

# The Price of Progress: Price Performance and the Future of AI

**Provenance.**
- An arXiv preprint from MIT FutureTech: v1 of 28 November 2025 and v2 of 23 March 2026 (the PDF is marked "Preprint. March 24, 2026"). No journal version was found. Another version is cited elsewhere: [[Cost-of-Pass - An Economic Framework for Evaluating Language Models]] lists "The price of progress: Algorithmic efficiency and the falling cost of ai inference", NeurIPS 2025 Workshop on Evaluating the Evolving LLM Lifecycle (https://openreview.net/forum?id=JEsU87WUUb; not opened). Data and code are at github.com/hansgundlach/Algorithmic Progress Inference (Appendix A; not opened).
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole v2 PDF with `fetch-source`, including Appendices A–D and the data tables, and checked every quote kept; all held. The draft's licence claim was not stated and was replaced with the arXiv licence.
- Lowered from tier 1 to 2.

**Who is behind it.**
- Hans Gundlach, Jayson Lynch and Neil Thompson are at MIT FutureTech and CSAIL; Matthias Mertens is at MIT FutureTech and Sloan. Thompson leads FutureTech (per [[On the Origin of Algorithmic Progress in AI]]) and is a co-author of Ho et al. (2024) on algorithmic progress (reference list).
- The acknowledgements thank only Zachary Brown; no funding statement or competing-interest statement appears. The group's related paper, [[On the Origin of Algorithmic Progress in AI]], states funding from Open Philanthropy/Good Ventures (now Coefficient Giving), but this paper does not.
- Most of the data come from Epoch AI's Benchmarking Hub, with prices from Artificial Analysis.

## Facts

- **Data.** Prices are the cheapest provider's token prices from Artificial Analysis, recovered via the Internet Archive, "from April 2024 to November 2025". They are multiplied by Epoch's per-benchmark token counts (§2.1). "for GPQA-Diamond, which is our largest benchmark sample, we have 138 price data points with 93 unique models; our smallest sample is SWE-bench Verified, which has 21 data points with 19 unique models" (§2.1). ^f1
- **Excluded price rises.** "in our dataset, we sometimes observe price increases for some models ... Since we believe that these kinds of price increases are not representative of price-performance decreases, we do not include them in our analysis" (Appendix B). Zero-price offers are also dropped (Appendix B). ^f2
- **Main result.** For models on the price-performance Pareto frontier, prices fall "annually by a factor of 5−10× for models on the cost-performance Paretofrontier" on GPQA-Diamond and AIME (§2.3). Annual reduction factors are 5.3 for GPQA-Diamond (90% CI 2.4–11.5, n = 53) and 11.7 for AIME (5.3–25.9, n = 42). SWE-bench Verified gives 4.7 with a 90% CI of 0.68–32.2 (n = 13) (Table 1). ^f3
- **SWE-bench uncertainty.** "the data for SWE-bench Verified is so limited that our confidence bounds are large enough to be consistent with there having been no progress at all" (§7). ^f4
- **Algorithmic progress estimate.** Using Pareto open-weight models only and dividing by hardware price-performance gains of 30% a year (Rahman 2024), "the remaining price reduction factor is around 3× per year, which can be interpreted as the contribution of algorithmic progress to declining price" (§2.4; Appendix C.1, Table 2). Without the Pareto restriction, the open-weight GPQA-Diamond factor is 1.214 (90% CI 0.607–2.426) before hardware adjustment (Table 1). ^f5
- **Price-controlled progress.** For GPQA-Diamond Pareto models, the logit-performance time coefficient falls from 1.30 to 0.68 when benchmark price is controlled for. For the seven record-setting "Frontier" models it stays at 1.00 with or without the control (Table 3). The text's statement that "The Frontier trend is 48% higher than the Pareto-adjusted group" (§4.2) compares the unadjusted frontier sample with the price-adjusted Pareto sample. ^f6
- **Frontier costs rising.** "the cost of evaluating (and therefore using) frontier-level models on these benchmarks have nonetheless increased at an approximately exponential rate, on the order of 3–18× per year" (§5). ^f7
- **Faster declines at the top.** "models in the highest GPQA-Diamond bin declined in price by 31× per year, whereas models in the lowest bin declined by only 1.7× per year" (§2.5). The conclusion gives "almost 32× per year" (§7). ^f8

## Views

- **Gundlach et al.: algorithmic progress is the biggest driver of falling prices.** "We estimate that algorithmic progress has played the largest part in overall LLM cost reduction" (Figure 2 caption). The open-weight trend is taken to reflect technical change because open models "will not be priced at a significant markup relative to the necessary GPU resources to run them" (§2.2). That premise is the authors' assumption, not a measured margin. ^v1
- **The authors: some benchmark progress is bought with spending.** "for some benchmarks a significant portion of apparent benchmark progress can be attributed to using more expensive models" (§7). For GPQA-Diamond, "roughly half of measured progress is associated with increasing inference prices" (§1). AIME and SWE-bench Verified are less affected, possibly because they "benefited significantly from RL enhancements" (§4). ^v2
- **The authors: rising frontier costs could concentrate access and slow iteration.** "if frontier inference costs continue to rise, access may concentrate among a smaller set of high-budget users and organizations". Costlier evaluations would also slow RL and post-training iteration (§5). ^v3
- **The authors: evaluators should publish costs.** "We therefore call for evaluators and researchers to publish price and resource data on evaluations more widely" (§7). ^v4

## Summary

The authors build what they call the largest dataset of benchmark-level AI prices. They take token counts from Epoch AI's benchmark runs and multiply by the cheapest historical token prices from Artificial Analysis, recovered through the Internet Archive for April 2024 to November 2025. Regressing log benchmark cost on time while controlling for performance gives the rate at which a fixed score gets cheaper.

For models on the cost-performance frontier, a fixed score on GPQA-Diamond or AIME gets about 5–11 times cheaper each year. That is much slower than the "up to 1,000x" per-token estimates, and close to [[Cost-of-Pass - An Economic Framework for Evaluating Language Models]]. The authors attribute the gap to counting whole-benchmark cost, which captures reasoning models' extra tokens. SWE-bench data are too thin to rule out no progress. Restricting to open-weight models, whose prices are assumed to track hardware cost, and dividing out hardware gains leaves about 3x a year, which the authors call algorithmic progress. Running the best model, however, is getting 3–18 times more expensive each year. For GPQA-Diamond, about half of measured progress disappears when spending is held fixed.

The paper is a counterweight to headline price-collapse figures, and a reminder that frontier capability is getting more expensive even as old capability gets cheap. The algorithmic-progress figure is a residual. It assumes open-model prices carry stable margins and that a single hardware-cost trend applies. It depends on the Pareto restriction, since without it the open-weight trend is near zero. Observed price increases were dropped. Epoch's later [[The plunging price of thought]] uses fuller cost curves and finds faster declines (13x a year). It cites this paper as finding 5–10x and as "The most thorough analysis yet" before its own. The demand side is in [[The Emerging Market for Intelligence - Pricing, Supply, and Demand for LLMs]], and algorithmic progress more broadly in [[Algorithmic progress in language models]] and [[Measuring the Dark Energy of AI Progress]].

## Key numbers

- Data: April 2024 to November 2025; GPQA-Diamond 138 points / 93 models; SWE-bench Verified 21 / 19 (§2.1).
- Pareto annual price-reduction factors: GPQA-Diamond 5.3 (CI 2.4–11.5); AIME 11.7 (5.3–25.9); SWE-V 4.7 (0.68–32.2) (Table 1).
- Hardware-adjusted, open-weight Pareto: GPQA-Diamond 3.2; AIME 3.3, so "around 3×" (Table 2; §2.4).
- Highest vs lowest GPQA-Diamond bin: 31x vs 1.7x per year (§2.5).
- Frontier model running costs: up 3–18x per year (§5).
- GPQA-Diamond Pareto time coefficient: 1.30 without, 0.68 with price control (Table 3).

## Methods and limits

- **Residual, not decomposition.** The "algorithmic" factor is what remains after an assumed hardware trend and an assumed competitive-margin story; it is not separately identified.
- **Selective samples.** The main estimates use Pareto-frontier models only; price rises and zero-price offers are excluded; unmatched or underspecified benchmark runs are dropped.
- **Small samples.** SWE-bench Verified has 13 Pareto points; open-weight SWE-bench estimates are impossible.
- **Price data.** The cheapest provider only, with gaps where Internet Archive pages failed to load; current cache prices are used for SWE-bench.
- **Sample switching.** The 48% GPQA-Diamond figure compares the frontier sample with the cost-adjusted Pareto sample (Table 3).
- **Unreviewed preprint.** No peer-reviewed version was located.
