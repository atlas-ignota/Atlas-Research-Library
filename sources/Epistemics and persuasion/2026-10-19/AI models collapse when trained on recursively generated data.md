---
type: "source"
kind: "paper"
title: "AI models collapse when trained on recursively generated data"
author: ["Shumailov, Ilia","Shumaylov, Zakhar","Zhao, Yiren","Papernot, Nicolas","Anderson, Ross","Gal, Yarin"]
issued: "2024-07-24"
publisher: "Nature"
link: "https://doi.org/10.1038/s41586-024-07566-y"
doi: "10.1038/s41586-024-07566-y"
arxiv: "2305.17493"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Synthetic data recursion and model collapse"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AI models collapse when trained on recursively generated data

**Provenance.** The named primary Nature paper, read in the corrected publisher PDF/HTML and the relevant Gaussian accumulation supplement passages. DOI and arXiv metadata were checked sequentially with bib. The 2023 preprint is [The Curse of Recursion: Training on Generated Data Makes Models Forget](https://arxiv.org/abs/2305.17493); it is another version of this work, not an independent replication. Full text: AI models collapse when trained on recursively generated data - Full text.

**Who is behind it.** Researchers affiliated with Oxford OATML, Cambridge mathematics/computer science, Imperial, Toronto/Vector and Edinburgh. The first two authors led modeling and experiments; Zhao worked on language experiments. Gal reports UKRI/Turing AI Fellowship support, EP/V030302/1. The authors declare no competing interests. This is an academic mechanism paper; its universal-collapse language is broader than a direct empirical demonstration at frontier pretraining scale.

## Facts

- The corrected theoretical setup specifies "we consider βi = γi = 0" (Theoretical intuition, p. 757). The mixture's α weights newly model-generated data, β the previous generation's training data and γ the original distribution. As of corrected publication 2025; original model assumptions: these main theoretical examples use replacement rather than retention. ^f1
- Theorem 3.1 proves divergent expected squared Wasserstein distance and almost-sure covariance collapse for recursively fitted Gaussian models "with a fixed sample size" (p. 757). As of the paper; original conditional theorem, not an observed law for every training workflow. ^f2
- The language experiment fine-tunes OPT-125m on WikiText2, generates same-size continuation datasets using five-way beam search and 64-token blocks, and runs five random seeds. One condition uses five epochs with "no original data retained for subsequent runs"; the other uses ten epochs and resamples 10% of the original data each generation (Model collapse in language models, p. 758). As of the 2024 experiment; original design. Both retention and epochs change. ^f3
- The retained-original condition has "only minor degradation of performance", while the paper explicitly limits empirical runs to finitely many generations and separates that from asymptotic theory (p. 758). As of the experiment; original findings. It does not establish a current frontier-model collapse rate. ^f4
- The supplement also tests accumulated Gaussian data. Figure 4 draws a fixed-size sample from the pool; Figure 5 fits to the entire growing pool and states: "Over time the variance in estimates reduces due to linear growth of data" (Supplement §3.1, printed p. 8). As of the supplement; original experiments. Thus the work must not be summarized as containing only replacement settings. ^f5
- The [March 21, 2025 author correction](https://doi.org/10.1038/s41586-025-08905-3) replaces the initially printed αi=γi=0 with βi=γi=0 in Theoretical intuition; it says the article "is now amended in the HTML and PDF versions" (correction body). As of 2025-03-21; original correction, verified by bib; no retraction. ^f6

## Views

- Shumailov and colleagues argue that uncritical recursive use of generated text risks losing rare aspects of the original distribution. Their mechanism is compounding finite-sampling, functional-approximation and expressivity errors; they distinguish early tail loss from later broad distributional distortion (pp. 755–757). ^v1
- They recommend preserving access to original human-produced data and improving cross-provider provenance coordination. They emphasize rare events' relevance to marginalized groups and complex systems (Discussion, pp. 758–759). No efficacy or adoption evaluation of that coordination is presented. ^v2

## Summary

The paper identifies mechanisms through which models trained on outputs of predecessor models drift away from their original data distribution. Finite sampling can erase uncommon events even when distribution fitting itself is exact. The discrete and Gaussian analyses establish long-run failure under specified recursive replacement rules; other experiments introduce neural approximation and representation limits. These are conditional mathematical and experimental results, not measurements of internet-wide training contamination.

The language demonstration starts from a pretrained small OPT model and fine-tunes it on WikiText2, then uses generated continuations in later rounds. Both full replacement and a condition preserving some originals degrade, but the retained-original condition changes training epochs and degrades only slightly. The observed finite-run behavior and asymptotic collapse claims must be kept distinct. In addition, the supplement explicitly includes accumulated-pool Gaussian experiments, including a whole-pool condition whose estimate variance falls as data grow.

The paper supports treating original records and rare-event coverage as valuable resources. It does not show that any quantity of synthetic content necessarily destroys a later frontier model. [[Is Model Collapse Inevitable - Accumulation versus replacement]] studies a different data-retention rule; [[Model Collapse Does Not Mean What You Think]] clarifies that bounded average error, tail loss and total collapse are different claims. The 2025 correction matters because it fixes the very coefficients identifying which data are retained.

## Key numbers

- OPT-125m; five seeds; 64-token source/continuation blocks; five-way beam search; five epochs/no retention versus ten epochs/10% originals (Fact 3, p. 758).
- Article: Nature 631, pp. 755–759; issued online July 24, 2024; coefficient correction March 21, 2025 (bibliography; Fact 6).

## Methods and limits

- Theoretical assumptions are explicit; no result here substitutes for an audit of a deployed frontier model's training mixture, data retention or output diversity.
- Pretrained-model fine-tuning, deterministic beam selection and task-specific data differ from modern full pretraining, stochastic sampling and filtering. Retention and epoch count are confounded in the two headline language conditions.
- Supplement §3.1 was read for Figures 4–5 and the surrounding text. Other supplement proofs/experiments were preserved by conversion but not fully reviewed; no plot coordinates or flattened-table values are inferred.
- The full-text conversion includes publisher pagination and captions; PDF extraction has imperfect equation layout and two-column order. Use the linked PDFs for exact mathematical typography.
