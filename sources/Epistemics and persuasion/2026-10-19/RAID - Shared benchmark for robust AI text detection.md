---
type: source
kind: paper
title: "RAID: A Shared Benchmark for Robust Evaluation of Machine-Generated Text Detectors"
author:
  - Dugan, Liam
  - Hwang, Alyssa
  - Trhlík, Filip
  - Zhu, Andrew
  - Ludan, Josh Magnus
  - Xu, Hainiu
  - Ippolito, Daphne
  - Callison-Burch, Chris
issued: 2024
publisher: "Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
link: http://dx.doi.org/10.18653/v1/2024.acl-long.674
doi: 10.18653/v1/2024.acl-long.674
arxiv: "2405.07940"
license: https://creativecommons.org/licenses/by/4.0/
tier: 1
bib: verified
accessed: 2026-10-19
areas:
  - Epistemics and persuasion
topics: ["AI text detector evaluation and deployment"]
found-by: codex-1
written-by: gpt-6
retracted: false
status: unreviewed
standing: noncanonical
---

# RAID: A Shared Benchmark for Robust Evaluation of Machine-Generated Text Detectors

**Provenance.** ACL 2024 benchmark paper, found by targeted RAID search; read the main paper, evaluation methods, generator/detector appendix and relevant tables. DOI metadata verified with the library bib helper; other edition: https://arxiv.org/abs/2405.07940. PDF order places Ludan before Zhu; bib and the ACL bibliographic record place Zhu before Ludan. Frontmatter retains bib order. Full text: RAID - Shared benchmark for robust AI text detection - Full text.

**Who is behind it.** NLP researchers at Pennsylvania, UCL, King's College London and Carnegie Mellon. Supported in part by ODNI/IARPA's HIATUS program, contract 2022-22072200005 (p. 12471); the authors disclaim government endorsement. An outside evaluation of existing commercial detectors and open methods, rather than a detector vendor's own accuracy claim. The benchmark authors also maintain its leaderboard and have an interest in shared evaluation.

## Facts

- The base corpus has 509,014 model generations and 14,971 human documents, expanded to 6,287,820 texts with attacks: "509,014 generations and 14,971 humanwritten documents" (section 4.1, p. 12466). As of the 2024 paper; original benchmark. This expansion repeats source passages across conditions rather than sampling six million independent authors/documents. ^f1
- Coverage is "11 models, 8 domains, 11 adversarial attacks and 4 decoding strategies" (abstract, p. 12463). As of 2024; original design. Domains: news, Wikipedia, research abstracts, recipes, Reddit, poetry, book plots and movie reviews. Generator families include GPT-2 XL, text-davinci-002, gpt-3.5-turbo-0613, gpt-4-0613, Cohere command/chat, Mistral-7B base/instruct, MPT-30B base/chat and Llama-2-70B-chat (appendix E.2, pp. 12480–12481). ^f2
- Length was not fixed: prompts avoid "a particular length or generation style" (section 3.3, p. 12465). Human mean is 378.5 tokens; base model generations average 323.4 tokens, with generator means ranging from 185.6 (GPT-3) to 404.4 (LLaMA) (Table 3, p. 12466; row/column alignment checked in rendered PDF). As of the benchmark; original measurements, not word counts or sentence-level tests. ^f3
- Primary results calibrate thresholds so "the resulting false positive rate of the detector is 5%" (section 5.2, p. 12467). On the 14,971 human texts, the separate naive threshold 0.5 gives GPTZero FPR 0.00% and Originality FPR 0.25% (Table 4, same page, rendered rows checked). As of this evaluation; original measurements. These naive-score results and calibrated 5% FPR results use different operating points. ^f4
- At the calibrated 5% human FPR, Table 6 reports GPTZero scores of "66.5" without attack and "66.2" with homoglyphs; Originality scores are "85.0" and "9.3" respectively (p. 12470, rendered rows checked). The paper's score is the share of generated text detected, so complementary FNRs are 33.5%/33.8% for GPTZero and 15.0%/90.7% for Originality, calculated as 100 minus the reported percentage. Population: RAID's pooled generators/domains/decoding conditions; not present-day APIs. ^f5
- The commercial snapshot is dated: GPTZero was queried "on January 24th 2024 using the v2 API" and Originality "from January 24th to 25th through the v1 API" (appendix F.1, p. 12484). As of those January 2024 calls; original protocol. API endpoint versions do not establish current detector-model versions. Turnitin and Pangram are not among the twelve evaluated detectors. ^f6

## Views

- Dugan and colleagues argue that shared benchmarks must vary generator, domain, decoding and attacks; otherwise claimed detector accuracy conceals distribution dependence. They observe degradation from ordinary sampling and repetition penalties, with some attacks improving particular detectors (sections 6–7). No confidence interval is given for this general recommendation. ^v1
- The authors oppose punitive/disciplinary use given false accusations and inadequate calibration (Ethics Statement, p. 12471), while recognizing promising performance by Binoculars at low FPR, Originality in constrained settings and GPTZero against some attacks (p. 12470). This is their judgment, not an empirical impossibility theorem. ^v2

## Summary

RAID turns several previously isolated detector robustness concerns into a common evaluation resource. Human texts are paired with generations from eleven models, using greedy or random sampling and, where supported, a repetition penalty. Eleven transformations then test adversarial sensitivity. The crucial comparison holds the human false-positive rate approximately fixed rather than accepting different tools' advertised accuracy or arbitrary score cutoffs.

The findings are conditional rather than a single ranking. Commercial detectors can have low false-positive rates at naive thresholds, yet miss many outputs under changed generation settings. Table 6 illustrates this sharply: at 5% human FPR, Originality detects 85.0% of the pooled unmodified generations but only 9.3% after homoglyph substitution; GPTZero changes little under that particular attack. Other attacks can increase detection, especially when they make outputs resemble a detector's training distribution. Six million expanded texts therefore provide robustness probes, not six million independent observations or a prevalence sample of the web.

## Key numbers

- 14,971 human documents; 509,014 base generations; 6,287,820 texts after expansion (f1).
- Mean lengths 378.5 human / 323.4 generated tokens (f3).
- Calibrated 5% human FPR; selected attack-specific recall/FNR pairs in f5.

## Methods and limits

- The main benchmark is English; RAID-extra adds German/Czech news and Python code. Human documents mostly come from pre-2022 datasets.
- Historical model and API snapshots cannot validate later GPTZero/Originality releases. Authors explicitly expect benchmark obsolescence and eventual specialization/overfitting (Limitations, p. 12471).
- The paper calls generated-text recall an accuracy score. Rates here preserve that denominator. Attack-expanded passages share source documents; ordinary confidence calculations treating all as independent would be misleading.
- Table 6's extracted text shifts row labels in one layout conversion; the note uses rendered PDF rows. Full-text extraction retains a warning for other flattened tables.
