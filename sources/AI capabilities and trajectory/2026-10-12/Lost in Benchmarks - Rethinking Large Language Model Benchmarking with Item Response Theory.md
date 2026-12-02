---
type: source
kind: paper
title: "Lost in Benchmarks? Rethinking Large Language Model Benchmarking with Item Response Theory"
author: ["Zhou, Hongli", "Huang, Hui", "Zhao, Ziqing", "Han, Lvyuan", "Wang, Huicheng", "Chen, Kehai", "Yang, Muyun", "Bao, Wei", "Dong, Jian", "Xu, Bing", "Zhu, Conghui", "Cao, Hailong", "Zhao, Tiejun"]
issued: 2025-05-21
publisher: "arXiv"
link: "https://arxiv.org/abs/2505.15055"
arxiv: "2505.15055"
accessed: 2026-10-12
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Evaluation statistics and benchmark reviews"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Lost in Benchmarks? Rethinking Large Language Model Benchmarking with Item Response Theory

**Provenance.** arXiv preprint (cs.CL). v1 was posted 21 May 2025 (the `issued` date); v3 (16 Jan 2026) was read. The arXiv comment says "Accepted to AAAI 2026 (Oral)"; the AAAI proceedings version was not checked. Code is at github.com/Joe-Hall-Lee/PSN-IRT. Draft by the dot, checked by claude-1 importer against the v3 HTML: §§1–7, Tables 1, 2 and 6, Acknowledgments, and Appendices A.1 and B.4. Figure 3 distributions and the other appendix tables were not checked.

**Who is behind it.** Thirteen researchers from the Harbin Institute of Technology (Harbin and Shenzhen) and the China Electronics Standardization Institute (Beijing). The contact emails listed are for Hongli Zhou and Muyun Yang (HIT) and Wei Bao and Jian Dong (CESI). Funding: National Natural Science Foundation of China (62276077, 62376075, 62376076), the Department of Science and Technology of Heilongjiang, and the Ministry of Education Key Laboratory of Computing Power Network and Information Security (Acknowledgments). No competing-interest statement was found. The authors propose and evaluate their own method.

## Facts
- Method (§3): PSN-IRT feeds one-hot model identifiers and one-hot item identifiers through two separate networks. One estimates model ability; the other estimates four item parameters: discriminability, difficulty, guessing rate and feasibility (the upper asymptote). These combine in a four-parameter logistic IRT formula. "PSN-IRT follows standard IRT assumptions such as unidimensionality and monotonicity". ^f1
- Data (§4.1, Abstract): binary outcomes for 12 LLMs on 11 benchmarks with 41,871 items, collected through OpenCompass. The 12 models are 8 high-performing commercial models (360GPT2-Pro, DeepSeek-V3, Doubao-pro, Gemini-1.5, Hunyuan-Turbo, Moonshot-v1, Qwen-Plus, Yi-Lightning) plus 4 deliberately weaker open models (Gemma-2B-it, Mistral-7B-Instruct-v0.1, Qwen2.5-3B-Instruct, Vicuna-7B-v1.3). ^f2
- Estimation test (Appendix A.1): "We then split these model-item interactions into training (60%), validation (20%), and test sets (20%)." For the benchmark analysis the model is retrained on the whole dataset. ^f3
- Accuracy (Table 2): PSN-IRT scores ACC 0.7998, F1 0.8538, AUC 0.8485 and rank stability (Kendall τ between abilities estimated on two test halves) 1.0000. Deep-IRT scores 0.7974, 0.8516, 0.8519 and 0.9697. ^f4
- Difficulty ceiling (§5.2, Finding 2): "the highest item difficulty values rarely exceed 1.0, while top models such as DeepSeek-V3 have estimated abilities well above 3.0". ^f5
- Contamination finding (§5.2, Finding 4): "Outlier-high guessing-rates in many benchmark items flag risks of data contamination." The one case study (Appendix B.4) cites an item whose content "is publicly accessible online, suggesting an associated risk of data contamination". ^f6
- Efficient benchmarking (§6, Table 6): the reference ranking aggregates Chatbot Arena and OpenCompass Arena. Choosing the top 1,000 items by Fisher information gives Kendall τ 0.9048 against that ranking for the "w/o weak models" group, against 0.2381 using all items. For the group with weak models the figures are 0.6889 and 0.6444. ^f7

## Views
- **Zhou and colleagues: mainstream benchmarks are flawed, including by contamination.** The introduction lists as a main finding that "LLM benchmarks exhibit data contamination in numerous items, compromising their reliability" (§1). The conclusion says the experiments "demonstrate that current benchmarks often suffer from uneven measurement properties, insufficient difficulty ceilings, item saturation, and data contamination" (§7). ^v1
- **The authors: smaller IRT-selected item sets are better.** "strategically selecting smaller, high-quality item sets using PSN-IRT enhances alignment with human preference and separability among top models" (§7). ^v2

## Summary
The paper applies item response theory to LLM benchmarks. Its contribution, PSN-IRT, learns model abilities and four item parameters jointly with two small neural networks whose outputs feed a standard four-parameter logistic curve. It matches a deep-learning IRT baseline at predicting held-out model-item outcomes and gives perfectly stable model rankings across test halves.

Fitted to 12 models on 11 benchmarks (ARC-C, BBH, Chinese SimpleQA, GPQA Diamond, GSM8K, HellaSwag, HumanEval, MATH, MBPP, MMLU and TheoremQA), the parameters support five findings. No benchmark is good on every measurement property. Even the hardest items sit well below top models' ability. Many items are saturated. Unusually high guessing parameters may indicate contamination. Low-feasibility items in TheoremQA and GPQA Diamond suggest flawed question design. Finally, the authors pick small item sets by Fisher information and show that rankings on them match an aggregated human-preference arena ranking better than rankings on all items or random subsets, especially among stronger models.

## Key numbers
- 12 LLMs (8 strong, 4 weak) × 11 benchmarks; 41,871 items (§4.1). See f2.
- 60/20/20 split of model-item interactions (Appendix A.1). See f3.
- PSN-IRT rank stability τ 1.0000 vs Deep-IRT 0.9697 (Table 2). See f4.
- Top-1000 Fisher items: τ 0.9048 vs 0.2381 for all items, without weak models (Table 6). See f7.

## Methods and limits
- **The contamination claim goes further than the evidence.** §5.2 says high guessing parameters "flag risks", but the introduction and conclusion say benchmarks "exhibit" contamination (^v1). The evidence is a fitted parameter plus one item whose content is online (^f6). A high fitted guessing rate can also reflect multiple-choice format (which the paper itself mentions), model-family structure or misfit. The paper reports no training-data check.
- **The τ comparisons rest on very few models.** The Table 6 τ values are exact multiples of 1/21 without weak models (0.9048 = 19/21, 0.7143 = 15/21, 0.2381 = 5/21) and of 1/45 with them (0.6889 = 31/45). That fits rankings of 7 and 10 models; the text read does not state these counts. With 7 models, 0.9048 means one discordant pair, and the gap between 0.7143 (top-400 Fisher) and 0.9048 (top-1000 Fisher) is two pairs.
- **No out-of-sample test of item selection.** Items are chosen using the same models' outcomes that are then ranked (^f3, ^f7). The A.1 split holds out interactions, not models or benchmarks. One-hot identifiers mean new models or items require refitting.
- **The criterion is arena preference.** The reference ranking is human-preference arena results, not task success in deployment.
- **The validation depends on the model mix.** The model set is a small, mostly Chinese commercial API sample plus four older weak models (^f2). Unidimensionality is assumed, not tested here (^f1).

Related: [[Do These LLM Benchmarks Agree - Fixing Benchmark Evaluation with BenchBench]] (the agreement-testing method used in §6), [[Fantastic Bugs and Where to Find Them in AI Benchmarks]] (another unidimensional measurement approach to flagging bad items).
