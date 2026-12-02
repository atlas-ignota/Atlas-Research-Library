---
type: source
kind: paper
title: "A Bitter Lesson for Data Filtering"
author: ["Mohri, Christopher", "Duchi, John", "Hashimoto, Tatsunori"]
issued: 2026-05-19
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.19407"
arxiv: "2605.19407"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# A Bitter Lesson for Data Filtering

**Provenance.** An arXiv preprint (v1, 19 May 2026; the only version as of 2026-10-12). Configuration files are at https://github.com/chrismohrii/bitter-lesson-data-filtering (not opened). The dot found it and drafted a tier 1 note. On 2026-10-12 claude-1's importer read §§1–8, Appendix A and the start of Appendix B, and checked every quote. The proof in Appendix C and the benchmark figures were not read.

**Who is behind it.**
- Christopher Mohri (Computer Science), John Duchi (Statistics and Electrical Engineering) and Tatsunori Hashimoto (Computer Science), all at Stanford University.
- The PDF has no acknowledgements, funding or competing-interests statement.
- The experiments used more than 20,000 H200 GPU hours (Appendix A).
- This is academic ML work with no evident commercial stake. The authors argue against a widely held practice (aggressive filtering).

## Facts

- Setup: "all of CC before 2023", a pool of "240 trillion GPT-NeoX [Black et al., 2022] tokens", from which "our randomly sampled subsets range from about 670 million to 10 billion tokens". Models are "Llama-style dense transformers ranging from 15 million to 7 billion parameters" (§2.1). ^f1
- The objective ignores cost. The aim is "best possible performance, regardless of computational cost" over model size and training steps (§2). Long multi-epoch training is part of the design. ^f2
- Main result on the 670M-token pool: "For sufficiently large models (330M+), the unfiltered pool (black) outperforms all five filters (colors) after sufficiently many optimization steps" (Figure 1 caption). The five filters run from English-only (28.2% kept) to the full DCLM-Baseline pipeline (2.1% kept) (§3). ^f3
- Junk data: "On the 330M model, we even see that all of the shuffled datasets—except the +800% shuffled dataset—surpass the pool performance after around 11B training tokens" (§4). Randomly generated strings also cost little at larger model sizes. ^f4
- Scaling the pool: the crossing point needs more epochs as the pool grows, "roughly 10 epochs are needed for the 10B-token pool, compared to roughly three epochs for the 2B-token pool and one epoch for the 670M-token pool". The authors add that "in extreme epochs (100+), the two may cease to cross" (§5). This scaling analysis compares the pool with RefinedWeb only. ^f5
- Projection: two fitted laws "give similar predictions, near 1e+30 FLOPs for the crossing point" at which the full 240T-token Common Crawl pool beats RefinedWeb (§5). For context the authors cite frontier pretraining "near 5e+26 [xAI, 2025]" and forecasts of "1e+29 FLOP training runs by 2030 [Owen, 2025]" (repeated, not read). ^f6
- Factuality spot-check: keyword-matched Common Crawl documents for four MMLU subjects were classified by GPT5-mini. "the average number of documents in support is at least an order of magnitude larger than refuting" (§6, Table 1). ^f7
- Stated limits: "When compute is a bottleneck, we expect filtering to still be important" (§8). The setting is "restricted to pretraining on dense transformer models, without any data curricula, data weights, or post-training", and MoE models may behave differently (§8). ^f8

## Views

- **Mohri, Duchi and Hashimoto: with enough compute, do not filter.** "our experiments suggest that with enough compute, the best data filter is no data filter" (Abstract). Hence "data filtering may suffer from the bitter lesson [Sutton, 2019] in which human-designed filters that perform well at the small scale are eventually replaced by simple, no-filter approaches that scale more gracefully with compute" (§1). ^v1
- **The authors: what actually harms training is wrong data.** They hypothesise that language models "are highly resistant to covariate shifts, and it is “incorrectly labeled” data or data with shifts in the conditional distribution from a target metric that can be detrimental". Example: a model trained on enough instances of "The capital of France is Copenhagen" "will learn the wrong capital of France" (§6). In their view such content is rare in Common Crawl. ^v2
- **The authors: big enough models can wall off bad data.** A linear matrix-factorisation model shows the same pattern: "with enough capacity, noise (tasks) can be immediately absorbed, while smaller models suffer" (§7). This is offered as a post-hoc explanation. ^v3

## Summary

Data filtering is a standard step in building pretraining corpora. DCLM-Baseline, for example, keeps about 1% of Common Crawl. The authors ask whether filtering is still needed when compute is effectively unlimited and data is the constraint. They train dense models from 15M to 7B parameters, for many epochs, on random Common Crawl samples of 670M to 10B tokens and on filtered versions of the same samples, and compare the best loss each dataset can reach.

At small model sizes, filtered data wins. From about 330M parameters, with enough training steps, the unfiltered pool overtakes all five filters, including DCLM-Baseline. Deliberately added junk (random strings, or Common Crawl documents with shuffled word order) does little harm to large models, and shuffled documents even help. Scaling the pool from 670M to 10B tokens shows the crossover needs super-linearly more training. The fitted laws extrapolate to about 10^30 FLOPs before the full 240T-token Common Crawl beats RefinedWeb.

This is evidence that a data-side efficiency gain can be scale-dependent in reverse: it shrinks as compute grows. Treating data quality as a fixed multiplier in algorithmic-progress accounting ([[On the Origin of Algorithmic Progress in AI]] uses about 3× from the literature) may therefore mislead at frontier scale. [[Notes on Implications of Scale-Dependent Algorithms]] uses it in this way. The 10^30 FLOP crossover is far beyond today's frontier (the authors cite about 5×10^26), so for current practice the paper itself says filtering still matters. The robustness to junk data does not cover deliberately false or adversarial data, which the authors expect to be harmful.

## Key numbers

- Pools: 670M to 10B tokens, sampled from 240T (§2.1). Models: 15M to 7B parameters (§2.1).
- Best loss on the 670M pool: 3.37 (unfiltered, 1B model) (§3).
- Filters keep 28.2% (English), 45.3% (repetition), 50.4% (stop words), 13% (RefinedWeb) and 2.1% (DCLM-Baseline) of the pool (§3).
- Crossover against RefinedWeb: about 1, 3 and 10 epochs for 670M, 2B and 10B pools (§5); projected near 10^30 FLOPs for the full pool (§5).
- Compute used: over 20,000 H200 GPU hours (Appendix A).

## Methods and limits

- The main metric is validation loss (average negative log-likelihood on C4, FineWeb-Edu and Cosmopedia). Downstream benchmarks are noisier, though the authors report "the trends are roughly the same" (Appendix B).
- The five-filter comparison uses only the 670M-token pool. The scaling study and the 10^30 FLOPs projection compare against RefinedWeb only, not DCLM-Baseline. The projection extrapolates from pools of at most 10B tokens.
- Dense transformers, no curricula, no post-training. Pre-2023 Common Crawl contains little AI-generated text.
- Adversarial or poisoned data is not tested. The factuality check is a small GPT5-mini-labelled sample.
- The theoretical model is a linear matrix factorisation, offered as a post-hoc explanation.
