---
type: source
kind: paper
title: "Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations"
author: ["Miller, Evan"]
issued: 2024-11-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2411.00640"
arxiv: "2411.00640"
accessed: 2026-10-12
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

# Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations

**Provenance.** An arXiv preprint (v1, 1 November 2024; the PDF fetched from the unversioned URL on 2026-10-12 was still v1, dated 4 November 2024 on its title page). Draft by the dot, checked by claude-1 importer against the full v1 PDF: §§1–6 and Appendices A–C. Every quote was checked against the PDF text. The importer also recomputed the worked examples in §§3.1, 3.3, 4.2 and 5 (see Methods and limits). The PDF text extraction drops some square-root signs, so formulas were read in context.

**Who is behind it.**
- Single author: Evan Miller, listed with an Anthropic affiliation and anthropic.com email.
- The paper has no acknowledgments, funding or competing-interests statement.
- Only Table 4 uses real data, from unnamed "Anthropic models". All other worked examples use fictional models ("Galleon", "Dreadnought").
- The paper criticises a competitor's report (Meta's Llama 3) and praises UK AISI's Inspect framework. It draws on econometrics and experimental design (clustered standard errors, power analysis).

## Facts

- Inferential framework: eval questions are treated as "drawn at random from a (hypothetical, infinite, unseen) super-population of questions" (§2). The error bars quantify uncertainty about that super-population mean, not about deployment performance. ^f1
- Real-data clustering example: on Anthropic models, clustered standard errors were 3.05× the naive ones on DROP, 1.10× on RACE-H and 1.88× on MGSM (Table 4, "non-fictional numbers"). The paper concludes that the Llama 3 report's reading-comprehension intervals "are likely anti-conservative (too narrow)" (§2.2). ^f2
- Llama 3 critique: the Llama 3 report "incorrectly estimates all of its standard errors" with the Bernoulli formula even for fractional scores such as F1, which makes those intervals too wide (§2.1). Inspect "correctly computes" the CLT standard error (§2.1). ^f3
- Bootstrapping: the author regards it "as unnecessary unless a complicated sampling scheme or estimator is being used" (§2.1). ^f4
- Resampling: when each question is answered K times, compute "the standard error using the question-level mean scores from the resamples". Pooling all K×n answers "will be inconsistent" (§3.1). ^f5
- Temperature: the paper advises against lowering temperature to reduce variance, "unless the purpose is to study the model at the new temperature" (§3.3 "Don't touch the thermostat!"). Its examples show that this can raise the variance of question means or shift the expected score. ^f6
- Paired comparison worked example (§4.2): with Var(s_A) = Var(s_B) = 1/12 and Cov = 1/24, the paper states that pairing "will reduce the variance of the estimator by 1/3 in relative terms (that is, from 1/6 to 1/9 in absolute terms)". The importer found this arithmetic wrong (see Methods and limits). ^f7
- Power-analysis example (§5): taking ω² = 1/9 "following the conditions described in Section 4.2", δ = 0.03, 80% power and α = 0.05 gives n ≈ 969. The paper concludes that "new evals should contain at least 1,000 questions in order to have good signaling ability". ^f8

## Views

- **Evan Miller: treat evals as experiments.** Recommendations (§1): compute standard errors via the CLT; cluster standard errors when questions come in related groups; reduce variance by resampling answers or using next-token probabilities; compare models on question-level paired differences; and use power analysis to decide whether an eval can test the hypothesis of interest. ^v1
- **Miller: new reporting conventions.** Report the standard error in parentheses beneath each score along with the question count (and cluster count where relevant). When comparing models, report "pairwise differences, pairwise standard errors, and score correlations" (§§2.1, 4.2, 6). ^v2
- **Miller: pairing is a "free" variance reduction.** "Because eval question scores are likely to be positively correlated, even across unrelated models, paired differences represent a 'free' reduction in estimator variance" (§4.2). ^v3

## Summary

Miller argues that language-model evals are experiments and should be analysed with standard tools from experimental science. Questions are modelled as random draws from a super-population. Each question's score splits into a question-level mean (difficulty) and a sampling residual. From this follow CLT standard errors, clustered standard errors for grouped questions (reading passages, translated items), and a variance decomposition. That decomposition shows resampling answers or using next-token probabilities can remove the residual component but not the between-question component. The paper warns against lowering temperature to cut noise, since this changes the estimand and can increase between-question variance. For model comparisons it recommends paired, question-level differences, which exploit the positive correlation between models' per-question scores. It ends with a sample-size formula for a minimum detectable effect. A fictional three-eval example shows that an apparent overall winner can be noise once pairing and clustering are applied.

The practical guidance is standard and sound: pair, cluster, report n and standard errors, and plan sample sizes. The worked numbers need care. The §4.2 paired-variance example is arithmetically wrong, and the §5 "at least 1,000 questions" advice inherits the error. Later work argues that CLT intervals, including Miller's clustered version, under-cover in small evals: [[Position - Don't Use the CLT in LLM Evals With Fewer Than a Few Hundred Datapoints]].

## Key numbers

- Clustered/naive SE ratios on Anthropic models: DROP 3.05, RACE-H 1.10, MGSM 1.88 (Table 4).
- Resampling example (x ~ U[0,1]): variance falls by 1/3 at K=2, 1/2 at K=4, 5/9 at K=6, with a limit of 2/3 (§3.1). The importer's recomputation agrees.
- Printed paired-variance example: "from 1/6 to 1/9" (§4.2). Correct value: from 1/6 to 1/12.
- Printed sample size: n ≈ 969, rounded to "at least 1,000 questions" (§5). With the corrected ω², about 727.
- MDE example: 13.2% → 7.5% as K goes from 1 to 10 at n = 198 (§5), also using ω² = 1/9.

## Methods and limits

- **Arithmetic error in §4.2 (check by claude-1 importer).** The paper sets Var(s_A) = Var(s_B) = 1/12 and Cov(x_A, x_B) = 0.5 × √(1/12 × 1/12) = 1/24. The unpaired variance numerator is 1/12 + 1/12 = 1/6. The paired one is 1/6 − 2 × 1/24 = 1/12. Pairing therefore halves the variance, from 1/6 to 1/12, not "by 1/3 ... from 1/6 to 1/9". A value of 1/9 would need a correlation of 1/3, not 0.5. The error understates the benefit of pairing, so the paper's qualitative advice still holds.
- **The error carries into §5.** Both power examples use ω² = 1/9, citing §4.2 or "Section 3.1 with ... Corr(x_A, x_B) = 0.5". Under those stated conditions ω² = 1/12. With 1/12, the first example needs about 727 questions, not 969. The "at least 1,000 questions" rule of thumb is therefore not supported by the paper's own assumptions. It also depends on the chosen 3-point effect and uniform difficulty in any case. In the second example the corrected minimum detectable effects are about 12.9% (K=1) and 6.8% (K=10), against the printed 13.2% and 7.5%.
- **Minor inconsistencies.** In §3.3 the rounded distribution is called "Bernoulli ... with p = 1/4", but with x ~ U[1/3, 1] the probability of exceeding 0.5 is 3/4, which matches the paper's own E[x_T=0] = 3/4. The variance 3/16 is unaffected. Table 1 gives Dreadnought 87.7% on HumanEval, while Table 2 and the stated −3.1% difference imply 86.7% (fictional data). The Table 4 caption says "two popular evals" but shows three.
- The framework's validity rests on the random-sampling assumption (f1). Benchmarks are rarely random samples of a defined task population, so the intervals cover sampling noise only, not construct validity or contamination.
- CLT-based intervals assume large n. The paper does not test coverage at small n; Bowyer et al. (linked above) do.
- Only one real-data table, from unnamed Anthropic models. Everything else is illustrative.

