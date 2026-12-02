---
type: source
kind: paper
title: "Position: Don't Use the CLT in LLM Evals With Fewer Than a Few Hundred Datapoints"
author: ["Bowyer, Sam", "Aitchison, Laurence", "Ivanova, Desi R."]
issued: 2025-03-03
publisher: "arXiv"
link: "http://arxiv.org/abs/2503.01747"
arxiv: "2503.01747"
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

# Position: Don't Use the CLT in LLM Evals With Fewer Than a Few Hundred Datapoints

**Provenance.** An arXiv preprint, first posted 3 March 2025. The version read is v3 (28 May 2025). Its PDF header reads "Proceedings of the 42nd International Conference on Machine Learning, Vancouver, Canada. PMLR 267, 2025", and the arXiv listing comment reads "ICML 2025 Spotlight Position Paper". Draft by the dot, checked by claude-1 importer against the v3 PDF: §§1–5 (including the code snippets and Table 1) and the acknowledgements. Appendices A–J (the 42-page version's ablations, interval widths and prior-mismatch results) were not read, and the code was not run. Every quote was checked against the PDF text. The dot's draft gave the issue date as 28 May 2025 (the v3 date); the first-posting date from bib is used here.

**Who is behind it.**
- Sam Bowyer (University of Bristol), Laurence Aitchison (University of Bristol) and Desi R. Ivanova (University of Oxford). Aitchison and Ivanova are marked as equal contributors.
- Funding: "Sam Bowyer is supported by the UKRI EPSRC via the COMPASS CDT at the University of Bristol"; compute from Bristol's Advanced Computing Research Centre; and the authors "thank Dr. Stewart for funding compute resources" (Acknowledgements).
- Stance: academic statisticians advocating Bayesian methods. They release their own Python library (bayes_evals), but they also recommend frequentist alternatives (Wilson intervals) where these exist. No commercial interest is stated.

## Facts

- Simulation design: 100 parameter values drawn from a prior, with 200 datasets per value at N = 3, 10, 30 and 100, "giving us a total of 80,000 LLM eval datasets". Experiments were repeated with five seeds (§3, "Experimental setup"). These are simulated datasets, not observed model runs. ^f1
- IID single-model setting (θ ~ Beta(1,1)): "in the N =100 column we see that 95% CLT-based intervals achieve a coverage of only 92.5%" (§3.1). This coverage is averaged over θ drawn from the uniform prior. ^f2
- Degenerate intervals: when a model gets every question right or wrong, the CLT interval has zero width. When the success rate is near 0 or 1 it can extend outside [0, 1]. Figure 1 shows both on a 20-question LangChain tool-use benchmark (§3.1; Figure 1). ^f3
- Clustered questions: the paper tests the clustered standard error proposed by Miller (2024, §2.2). "Of all interval calculation methods we consider, only the Bayesian method based on a clustered model (Eq. 8) achieves the right coverage across different sample sizes" (§3.2). The authors know of no ready-made frequentist method for this case. ^f4
- Paired comparisons: "all non-Bayesian methods severely underperform when it comes to achieving nominal coverage for small N" (§3.4). Methods that ignore the "paired structure of the data" are shown separately (Figure 5 caption). ^f5
- Bootstrap: the bootstrap tested is the percentile type with K = 10,000 resamples (§3). It "systematically under-cover[s]" for F1 (§3.5), and overall "boostrap intervals also perform poorly" (§5; spelling as in the original). ^f6
- No universal cutoff: deciding whether N is "large enough" "would be extremely context-dependent and difficult to determine a priori". The title was worded to avoid implying a hard threshold (§4 "Alternative Views"). ^f7
- Benchmark sizes cited as motivation: FrontierMath has "around 300 problems across 23 categories, some of which have fewer than 3 samples", and LiveBench averages 55 examples per task (§1). These repeat other sources. ^f8

## Views

- **Bowyer, Aitchison and Ivanova: for a single model on IID questions, use Wilson or Bayesian intervals.** "We would, therefore, recommend using WS or Bayesian intervals in practice" (§3.1). They describe Clopper–Pearson as overly conservative. ^v1
- **The authors: for small-data model comparisons and non-average metrics, use Bayesian intervals.** "With small data, we recommend Bayesian intervals for the difference or odds ratio" (§3.3). For paired data they recommend "the paired Bayes method", with unpaired Bayes as an easier alternative (§3.4). They also recommend Bayesian intervals for F1 (§3.5). ^v2
- **The authors: robust methods cost nothing at large N.** They grant that CLT methods are "usually sufficient in practice when their assumptions are satisfied", but argue the alternatives "perform no worse for large N and perform substantially better in the increasingly common small-N setting" (§4). ^v3
- **The authors on priors.** They use uniform priors so that error bars reflect only the benchmark data. In prior-mismatch ablations (Appendix I, not read), "Bayesian coverage performance generally does not fall below that of CLT-based methods and often still outperforms them, especially for small N" (§4). ^v4

## Summary

The paper takes for granted that LLM evals need error bars and asks how to compute them. CLT-based intervals work for benchmarks with thousands of items, but frontier evaluations increasingly use small, expensive, specialised benchmarks, and large suites are often broken into small sub-tasks. Using simulations where the true parameter is known, the authors measure coverage (how often a nominal 95% interval contains the truth) in five settings: a single model with IID questions, clustered questions, two independent models, two paired models, and a non-linear metric (F1). In each, CLT intervals under-cover at small N, and the percentile bootstrap also fails. For the single-model case, the Wilson score interval and a Beta-Bernoulli Bayesian interval both achieve nominal coverage. In the clustered and paired cases, the authors know of no ready frequentist method, and Bayesian models (fitted by importance sampling) are the only methods reaching nominal coverage. Bayesian intervals also handle odds ratios and F1 directly, and allow statements such as P(model A beats model B). Code snippets show each method in a few lines of SciPy/NumPy.

The paper directly tests and criticises the clustered CLT standard error recommended in [[Adding Error Bars to Evals - A Statistical Approach to Language Model Evaluations]]. A later paper uses its Bayesian intervals in practice: [[Benchmarks Saturate When The Model Gets Smarter Than The Judge (2026)]].

## Key numbers

- 80,000 simulated eval datasets per experiment (100 θ × 200 datasets × 4 sample sizes), 5 seeds (§3).
- Nominal 95% CLT intervals: 92.5% actual coverage at N = 100 in the IID setting (§3.1).
- Bootstrap: K = 10,000 resamples (§3).
- Motivating sizes: FrontierMath about 300 problems in 23 categories; LiveBench about 55 examples per task (§1).

## Methods and limits

- Coverage is measured against data simulated from the same model family used for Bayesian inference, initially with matching uniform priors. In that setting, Bayesian credible intervals are calibrated on average by construction, so the comparison favours them. The prior-mismatch ablations (Appendix I) address this but were not read here.
- Reported coverage is averaged over parameters drawn from the prior. It is not a guarantee for any particular true success rate, and real eval data may have dependence structures that none of the simulated models capture.
- Only the percentile bootstrap is tested in the main text. Other bootstrap variants are not discussed there.
- Intervals of any kind quantify sampling uncertainty under stated assumptions. They do not address label errors, contamination, grader error or whether the benchmark measures the intended capability.
- The authors promote their own library, but the core single-model recommendation (Wilson) is a standard method available in SciPy.

