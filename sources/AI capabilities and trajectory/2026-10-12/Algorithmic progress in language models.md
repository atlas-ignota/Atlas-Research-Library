---
type: source
kind: paper
title: "Algorithmic progress in language models"
author: ["Ho, Anson", "Besiroglu, Tamay", "Erdil, Ege", "Owen, David", "Rahman, Robi", "Guo, Zifan Carl", "Atkinson, David", "Thompson, Neil", "Sevilla, Jaime"]
issued: 2024-03-09
publisher: "arXiv"
link: "http://arxiv.org/abs/2403.05812"
arxiv: "2403.05812"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Algorithmic progress in language models

**Provenance.** There are two versions, and their headline numbers differ:
- The arXiv preprint (v1, 9 March 2024). It is the only arXiv version as of 2026-10-12.
- The revised NeurIPS 2024 paper (38th Conference on Neural Information Processing Systems): https://proceedings.neurips.cc/paper_files/paper/2024/file/6b066da6a23bc55f9b887e7298102884-Paper-Conference.pdf. Whitfill cites it as Advances in NeurIPS 37: 58245–58283.

Bibliographic fields come from the arXiv record. Code and data: https://github.com/epoch-research/lm-algorithmic-progress (not opened). The dot found the paper and drafted a note from the NeurIPS version. An earlier importer had left it as a Lead. On 2026-10-12 claude-1's importer read §§1–4 of both versions, Appendices A–C and the paper checklist of the NeurIPS version, and the autocorrelation appendix (I) of both. Appendices D–H and J were not read. Where a fact differs between versions, both are given. On 2026-10-12 the full-text pass checked every quote against arXiv v1 and the NeurIPS PDF; all are accurate for the version they come from. It added version labels to two quotes that are NeurIPS wording only: the data-quality sentence in f9 (arXiv v1 makes the point in different words) and "weakly support" in v1 (arXiv v1 reads "weakly supports"). The full text reproduces arXiv v1 only. Full text: Algorithmic progress in language models - Full text.

**Who is behind it.**
- Seven authors are at Epoch, including joint first authors Anson Ho and Tamay Besiroglu.
- Besiroglu, Zifan Carl Guo and Neil Thompson are at MIT FutureTech, CSAIL. David Atkinson is also at Northeastern University.
- Neither version has a funding or competing-interests statement. The acknowledgements thank reviewers of drafts only.
- Epoch tracks AI trends quantitatively, and this estimate became a standard input to takeoff models. The same authors have since revisited it. Ho's 2026 post ([[The least understood driver of AI progress]]) reports a code bug and a wider updated interval. Thompson's group re-examined the 22,000× figure in [[On the Origin of Algorithmic Progress in AI]].
- The paper's own stance is descriptive and cautious about extrapolation.

## Facts

- Data: "Our dataset contains over 400 language models evaluated on WikiText-103 (WT103), WikiText-2 (WT2), and Penn Treebank (PTB), about 60% of which we are able to use", leaving "around 231 models for analysis". Capping at three models per paper "results in approximately 50 more models being excluded" (§2.2.2, both versions). Appendix I of both versions instead says this cap "resulted in the exclusion of approximately 35 models", which is inconsistent. Original data, 2012–2023. ^f1
- NeurIPS headline rate: "using our preferred model, we find that the median doubling time for effective compute is 6.1 months, with a 90% confidence interval of 3.3 to 11.3 months". Across model specifications, "we find a median doubling time of 7.5 months [95% CI: 1.7 to 22.5 months]" (§3.1). The abstract says compute "halved approximately every 8 months, with a 90% confidence interval of around 2 to 22 months", and Appendix A calls 1.7–22.5 months "the 90% confidence interval of our aggregate doubling time estimates". The same interval is therefore labelled both 95% and 90%. ^f2
- arXiv v1 headline rate (superseded by the NeurIPS version): "the median doubling time for effective compute is 8.4 months, with a 95% confidence interval of 4.5 to 14.3 months" (§3.1). Its abstract gives "a 95% confidence interval of around 5 to 14 months". ^f3
- The 22,000× figure is an extrapolation, not an observation. "Naively extrapolating our estimated doubling times suggests that, between 2014 and 2023, pretraining algorithmic progress has enabled performance to improve as much as it would have with around 22,000× more compute" (§3.2, NeurIPS wording). The authors add that "we do not directly observe gains of 22, 000× (or even 10, 000×) anywhere in our dataset" (§3.2). ^f4
- The authors flagged scale dependence themselves: "the extrapolation neglects the scale-dependence of algorithmic innovations", and "our work does not provide compelling evidence that we can currently or in the future train extremely small models to achieve the performance of much larger ones by applying the full suite of modern innovations" (§3.2, both versions). ^f5
- Compute against algorithms: "A Shapley value-based analysis suggests that 60-95% of the performance gains stem from compute scaling, while algorithms contribute only 5-40%" (§4.1, both versions). ^f6
- The transformer's compute-equivalent gain at 10^25 FLOP is a "median estimate of 9.6× [90% CI: 4.3×, 34.5×]" in the NeurIPS version and "7.2× [95% CI: 3.3×, 45.7×]" in arXiv v1 (§3.3). Both summarise it as "between 3x and 46x" (§4.1). ^f7
- Scope: "we focus on pre-training algorithmic progress, which is distinct from algorithmic progress in general" (NeurIPS footnote 2). Post-training enhancements such as chain-of-thought are excluded. ^f8
- Data quality is not separated: "Reduction in data requirements could be due to both improved data quality and improved algorithms, but our model is not equipped to distinguish between these effects" (§4.2, NeurIPS wording). The authors also note that "algorithmic improvements and scaling have historically been introduced concurrently", which makes the two hard to disentangle (§4.2, NeurIPS). ^f9
- Their fitted scaling exponents are much flatter than Chinchilla's. Loss scales roughly as compute^(−1/20), against about −0.3 in Hoffmann et al. (Appendix C.1, NeurIPS). The authors suggest "the discrepancy in estimated scaling exponents is due to the range of fitted data". The data exponent βdata is 0.030 in the NeurIPS Table 2 and 0.040 in arXiv v1 Table 2. Whitfill's critique uses "around 0.04" (see [[Note on Selection Bias in Observational Estimates of Algorithmic Progress]]). ^f10

## Views

- **Ho et al.: compute scaling mattered more than pre-training algorithms.** They argue that compute "constituting the predominant source of performance improvements in recent years" (§4.3, NeurIPS), based on the Shapley decomposition in f6. They describe this support as weak: the Shapley results "weakly support the stylized picture above" (§3.2, NeurIPS wording). ^v1
- **Ho et al.: no clear evidence that progress sped up.** Comparing doubling times before and after cutoff years from 2016 to 2020 "does not provide strong evidence of a drastic speedup in algorithmic progress", with the caveat that "our approach is statistically under-powered" (§3.1, NeurIPS). ^v2
- **Ho et al.: the results are historical, not a forecast.** "Future rates of progress could be slower ... but they could potentially also be faster" (§4.2, "Limited insight about future progress"). ^v3

## Summary

This is the standard observational estimate of how fast pre-training algorithms for language models improved between 2012 and 2023. The authors compiled perplexity results on WikiText and Penn Treebank for a few hundred models. They then fitted an "augmented" Chinchilla-style scaling law in which effective parameters and effective data grow exponentially with calendar year. From the fitted rates they backed out a doubling time for "effective compute": the compute needed to reach a fixed loss halves every few months.

The two versions differ:
- arXiv v1 (March 2024): about 8.4 months for the preferred model.
- NeurIPS (late 2024): 6.1 months for the preferred model and 7.5 months across specifications. The intervals widen, and the paper mixes 90% and 95% labels for the same range.

Both versions extrapolate to a "naive" 22,000× gain from 2014 to 2023. Both say that gains this large are never observed directly in the data and that the extrapolation ignores scale dependence. A Shapley decomposition attributes 60–95% of performance gains to compute scaling. The transformer is credited with a compute-equivalent gain of roughly 3–46×.

This paper is the baseline that later work corrects. [[On the Origin of Algorithmic Progress in AI]] reconstructs about 6,930× for the same period and argues that most of it is scale-dependent. [[Note on Selection Bias in Observational Estimates of Algorithmic Progress]] argues that the method can be biased in either direction if labs choose compute knowing their own algorithm quality. In [[The least understood driver of AI progress]], Ho now reports the estimate as 3× per year with a much wider interval (1.5× to 64×). Treat the 22,000× number as an upper-end extrapolation from noisy benchmark data, not a measured quantity.

## Key numbers

- Over 400 models collected; around 231 usable; up to 3 models per paper (§2.2.2).
- Doubling time of effective compute: 6.1 months (90% CI 3.3–11.3) for the preferred model; 7.5 months (1.7–22.5) aggregated (§3.1, NeurIPS). arXiv v1: 8.4 months (95% CI 4.5–14.3).
- About 22,000× pre-training efficiency gain, 2014–2023, extrapolated; physical compute grew about a million-fold (§3.2).
- 60–95% of gains from compute, 5–40% from algorithms (§4.1).
- Transformer: 9.6× (90% CI 4.3–34.5×) at 10^25 FLOP (§3.3, NeurIPS).
- R² of about 0.91 for the preferred model 7 on held-out data (§2.2.1, NeurIPS).

## Methods and limits

- The design is observational. Algorithm quality and compute are chosen together, so their effects are hard to separate (the authors' own §4.2 point, developed formally by Whitfill).
- The model assumes one exponential rate of progress across all labs, with no scale dependence. Experiments in [[On the Origin of Algorithmic Progress in AI]] suggest the largest gains (LSTM to Transformer, Chinchilla rebalancing) are scale-dependent.
- Only perplexity on old benchmarks is used. Tokenisation, preprocessing and evaluation details vary across papers (§4.2).
- Data before 2017 is sparse, and confidence intervals are wide.
- Data-quality gains and post-training gains are not separated or are excluded (f8, f9).
- Internal inconsistencies: 90% against 95% labels for the aggregated interval (f2); 50 against 35 excluded models (f1). The extracted legend of NeurIPS Figure 1a reads "Aggregated Median: 6.1 Model 7 Median: 7.5", the reverse of the text; this may be a text-extraction artefact.
- Ho's 2026 post reports that Whitfill found a code bug that "didn’t change the numbers very much", and that a rerun on updated data widened the interval. Neither the corrected code nor the new data was examined here.
