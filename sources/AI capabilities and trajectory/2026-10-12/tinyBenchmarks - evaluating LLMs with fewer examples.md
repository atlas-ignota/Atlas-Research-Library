---
type: source
kind: paper
title: "tinyBenchmarks: evaluating LLMs with fewer examples"
author: ["Polo, Felipe Maia", "Weber, Lucas", "Choshen, Leshem", "Sun, Yuekai", "Xu, Gongjun", "Yurochkin, Mikhail"]
issued: 2024-02-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2402.14992"
arxiv: "2402.14992"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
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

# tinyBenchmarks: evaluating LLMs with fewer examples

**Provenance.** An arXiv preprint first posted 22 February 2024. The version read is v2 (26 May 2024), whose PDF header reads "Proceedings of the 41st International Conference on Machine Learning, Vienna, Austria. PMLR 235, 2024" (the arXiv comment says the same). Draft by the dot, checked by claude-1 importer against the v2 PDF: §§1–6 (including Proposition 4.1, the gp-IRT weighting heuristic, the limitations, acknowledgements and impact statement) and Appendix E.1. Other appendices, the figures' underlying numbers and the released code were not checked. Every quote was checked against the PDF text. The dot's draft gave 2024-05-26 (the v2 date) as the issue date; bib's first-posting date is used here.

**Who is behind it.**
- Felipe Maia Polo, Yuekai Sun and Gongjun Xu (Department of Statistics, University of Michigan); Lucas Weber (Pompeu Fabra); Leshem Choshen (IBM Research and MIT); Mikhail Yurochkin (IBM Research and MIT-IBM Watson AI Lab).
- Funding: "This paper is based upon work supported by the National Science Foundation (NSF) under grants no. 2027737 and 2113373" (Acknowledgements).
- The authors evaluate and promote their own method, and release a Python package, tiny datasets on Hugging Face and a pre-trained IRT model.

## Facts

- The method needs historical full-benchmark data: it assumes "access to correctness evaluations for a set of LLMs that have been previously evaluated on the entirety of the benchmark" (§2). These "train" models are used to choose anchor items and fit item response theory (IRT) parameters (§5). ^f1
- Headline accuracy: "100 examples per scenario is sufficient to achieve ≈2% average performance estimation error across benchmarks and evaluated LLMs". This means "600 out of 29K examples for Open LLM Leaderboard, 100 out of 14K examples for MMLU, 1000 out of 10K examples for HELM, and 100 out of 800 examples for AlpacaEval 2.0" (Figure 3 caption). ^f2
- MMLU example: IRT++ on 100 curated items predicts recent LLMs (released 30 December to 18 January) "within 1.9% of their true accuracy on all of MMLU (14K examples)" (Figure 1 caption). ^f3
- Held-out models: errors are measured on "The remaining set of “test” models" (§5). Splits are random or by date. For HELM, where dates are unavailable, models are split by developer ("all OpenAI models are either in train or in test"). Data: 395 LLMs from the Open LLM Leaderboard (75/25 split), 30 models on HELM Lite v1.0.0, and 100 LLMs on AlpacaEval 2.0's 805 examples (§5). ^f4
- Specialised models: on a hand-picked test set of 40 domain-specialised models on MMLU, "the correctness-based anchor strategy deteriorates", while IRT-based anchors are "only slightly affected" (§5; Figure 5). ^f5
- Spread of errors: for IRT++ on MMLU with 100 items across 99 test LLMs (one random split), "the estimation error never exceeds 4% (except for one LLM with extremely low performance)" (§5; Figure 6). ^f6
- Longer horizon (Appendix E.1, "Robustness in predicting performance in a longer time horizon"): with 75% of the data as test, the test set covers "3 months of future data" for Open LLM Leaderboard and MMLU (versus about 3 weeks in the main text) and 6 months for AlpacaEval 2.0 (versus about 2 months). The results "do not differ considerably". ^f7
- Theory: Proposition 4.1 assumes ability estimates are consistent and that "the true values of (αi, βi)’s for all i ∈ I are known" (§4). The practical gp-IRT estimator weights the anchor average and the IRT prediction by λ, chosen with "a heuristic derived from Song (1988)’s Corollary 2" (§4). ^f8

## Views

- **Maia Polo and colleagues: 100 items per scenario suffice.** "we conclude that 100 curated examples per scenario are enough to reliably estimate the performance of various LLMs, within about 2% error on average" (§1). ^v1
- **The authors: the method holds up under temporal shift.** Because most strategies perform well with a by-date split, "our approaches for reducing evaluation costs remain practical when evaluating the performance of newer, more capable LLMs" (§5). ^v2
- **The authors: severe distribution shift is the main risk.** They anticipate larger errors for models with unusual correctness patterns, caused by "significant architecture or pre-training data changes" or "A rapid increase in LLM capabilities". They "recommend periodically updating the curated examples and IRT parameter estimates using data from more modern LLMs" (§6.2). ^v3

## Summary

The paper asks how few benchmark items are needed to estimate an LLM's full-benchmark score. Using public per-item results from hundreds of previously evaluated models, it compares three ways of picking a small evaluation set: stratified random sampling, clustering items by past models' correctness patterns ("anchor points"), and clustering items by representations from a fitted multidimensional IRT model. It also proposes IRT-based estimators: p-IRT predicts the unseen items from the model's estimated ability, and gp-IRT blends p-IRT with the plain subset average using a bias–variance heuristic. Tested on held-out models for the Open LLM Leaderboard, MMLU, HELM Lite and AlpacaEval 2.0, the IRT-based methods reach about 2% average error with 100 items per scenario. Errors stay similar under date-based splits (newer test models) and largely hold for specialised fine-tuned models, where correctness-based anchors fail. The authors release "tinyBenchmarks" (100 items per scenario) and an IRT tool. They name severe distribution shift as the main limitation and recommend refreshing the calibration as models change.

The result concerns reproducing the original benchmark's average score. It says nothing about whether the benchmark itself is valid, and the calibration data are early-2024 open models.

## Key numbers

- ≈2% average error with 100 items per scenario (Figure 3).
- MMLU: 100 of about 14K items, error within 1.9% for recent models (Figure 1). Cost reduction "by a factor of 140" for MMLU (14K to 100 items); for the Open LLM Leaderboard, "by a factor of 160" (29K to 180 items, i.e. 30 per scenario) (§5).
- HELM: 1,000 of about 10K items (10 scenarios × 100) (Figure 3).
- 395 Open LLM Leaderboard models; 30 HELM Lite models; 100 AlpacaEval models (§5).
- Worst-case MMLU error ≤ 4% for 98 of 99 test models (§5; Figure 6).
- Longer-horizon tests: 3 months (Open LLM Leaderboard and MMLU), 6 months (AlpacaEval) (Appendix E.1).

## Methods and limits

- Average absolute error of about 2 points does not guarantee correct ordering of models a point or two apart. The rank-correlation results (Figure 14) were not read.
- The calibration and test models are mostly early-2024 open-weight models, and the longest temporal test is six months. A new model family with different strengths may break the IRT fit, as the authors acknowledge.
- Proposition 4.1 assumes known item parameters. The practical pipeline uses parameters estimated by variational inference and a heuristic λ, so the convergence result is not a finite-sample guarantee for the released tool.
- Item-subset methods track aggregate scores. They are not designed to keep rare but important failures in the subset.
- The authors evaluate their own method.

