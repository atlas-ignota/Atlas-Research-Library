---
type: "source"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["Scientific publishing integrity and correction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Quantifying large language model usage in scientific papers"
author: ["Liang, Weixin","Zhang, Yaohui","Wu, Zhengxuan","Lepp, Haley","Ji, Wenlong","Zhao, Xuandong","Cao, Hancheng","Liu, Sheng","He, Siyu","Huang, Zhi","Yang, Diyi","Potts, Christopher","Manning, Christopher D.","Zou, James"]
issued: "2025-08-04"
publisher: "Nature Human Behaviour"
link: "http://dx.doi.org/10.1038/s41562-025-02273-8"
doi: "10.1038/s41562-025-02273-8"
arxiv: "2404.01268"
license: "2024 arXiv v1: CC BY-NC-ND 4.0; 2025 journal edition: exclusive Springer Nature rights"
tier: 1
---

# Quantifying large language model usage in scientific papers

**Provenance.** One work with two titles/editions: [2024 arXiv v1, Mapping the Increasing Use of LLMs in Scientific Papers](https://arxiv.org/html/2404.01268v1), also [COLM 2024](https://openreview.net/forum?id=YX7QnhxESU), and the expanded 2025 journal version. Parallel reader read the final [author-hosted journal PDF](https://nlp.stanford.edu/~manning/papers/Liang_et_al-2025-Nature_Human_Behaviour.pdf); this lane checked its dataset, main estimates and limitation passages, and the preprint's abstract/methods/results. Both identifiers verified with bib. The journal edition reserves exclusive rights; the 2024 arXiv edition explicitly grants CC BY-NC-ND 4.0 and is the archived edition: Quantifying LLM usage in scientific papers - Full text.

## Who is behind it
Stanford-led collaboration with UCSB and Emory researchers. They evaluate their own estimator. Disclosed support includes NSF, NIH, Silicon Valley Foundation, Chan-Zuckerberg Initiative and Stanford HAI; no competing interests declared in the journal edition.

## Facts
- The 2024 preprint analyzed 950,965 papers dated January 2020–February 2024 across arXiv, bioRxiv and 15 Nature journals: "a total of 950,965 papers" (v1, Introduction/§4.1). Original sampled corpus, not all scientific publications. ^f1
- By February 2024 its arXiv computer-science abstract estimate reached 17.5%: "17.5% for abstracts" (v1, Introduction; §5.1 confirms). Original estimated share of LLM-modified sentences, not the proportion of fabricated papers or wholly machine-written documents. ^f2
- The expanded journal corpus contained 1,121,912 papers, January 2020–September 2024: "a total of 1,121,912 papers" (2025 PDF p. 2). Original: 861,253 arXiv, 205,094 bioRxiv, 55,565 Nature-portfolio papers. ^f3
- September 2024 arXiv CS sentence estimates were "22.5% for abstracts and 19.6% for introductions" (2025 PDF p. 2). Original model estimates; abstract bootstrap 95% CI 21.7–23.3%. November 2022 CS abstract estimate was already 2.4%. ^f4

## Views
- Liang and colleagues stress that the journal method is "not a direct measure of LLM usage" (Discussion, PDF p. 8). It measures statistical patterns; shifts in language use and author populations can also matter. ^v1

## Summary
The 2024 preprint adapts an aggregate language-distribution estimator to scientific abstracts and introductions. It uses earlier human-written text and generated reference text to infer a mixture share across a corpus, avoiding the need to accuse or classify each individual paper. To produce plausible reference text while preserving scientific content, it extracts content outlines and generates paragraphs from them. The estimator expands the vocabulary used in the team's earlier peer-review work.

The preprint samples up to 2,000 papers per month for each source/category and fits models with temporal separation of training and validation data. Constructed mixtures provide a known target share, permitting tests under selected reference-generation and evaluation conditions. This is different from directly validating true prevalence in naturally occurring scientific writing. Corpus-level estimates also do not distinguish all ways people may use writing assistants.

The early results identify a rising statistical footprint after ChatGPT's release, with stronger estimates in computer science than in several other fields. Associations with author posting frequency, paper similarity and text length are descriptive. They do not establish why researchers adopt assistants or what those assistants do to scientific accuracy.

The 2025 expansion's new endpoint and values are separately recorded in f3/f4. Neither edition measures invented experiments, fraudulent data or confirmed paper-mill origin. It should be linked beside fabrication evidence without combining their numerators.

## Key numbers
- Preprint: 950,965 papers through February 2024; CS abstract sentence estimate 17.5% (f1/f2).
- Expanded edition: 1,121,912 through September 2024; CS abstract sentence estimate 22.5% (f3/f4).

## Methods and limits
Sentence-level mixture inference, not paper-level authorship adjudication. Synthetic validation is conditional on generated references and linguistic stability. Nonzero pre-ChatGPT estimates show that absolute prevalence requires caution. Preprint and final results have different endpoints; do not pool them as independent studies. The preprint also has inconsistent introduction estimates across sections; only its consistent abstract endpoint is used here.
