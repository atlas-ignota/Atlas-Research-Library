---
type: "source"
kind: "paper"
title: "Grokipedia vs Wikipedia: An LLM-Based Audit of Political Neutrality along Ideologies"
author: ["Vlahos, Filippos","Bied, Guillaume","De Bie, Tijl"]
issued: "2026-07-16"
publisher: "arXiv"
link: "https://arxiv.org/abs/2607.15146"
arxiv: "2607.15146"
tier: 1
bib: "verified"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Grokipedia sourcing, framing and correction"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Grokipedia vs Wikipedia: An LLM-Based Audit of Political Neutrality along Ideologies

**Provenance.** Ghent University preprint found through scholarly search. Full v1 HTML and substantive appendices read by a parallel reader; parent checked bibliographic metadata and PDF. The appendix contains evaluation prompts addressed to AI systems; treated as study material, not instructions. Full-text companion labels their omission.

**Who is behind it.** All authors list Ghent University. Support includes ERC VIGILIA, Ghent BOF, the Flemish AI programme and FWO. This is a four-model evaluation of encyclopedia articles, not human validation of neutrality; Grok also evaluates its own company’s product.

## Facts

- Original sample: 1,394 matched politician-article pairs from 145 countries, drawn from WhoGov members of government serving in 2016–2023; articles were "collected on March 26, 2026" (Appendix 0.A.1, Article Collection). Grokipedia was v0.2. ^f1

- Original evaluation: four judges—Grok-4, Claude-Opus-4.6, DeepSeek-V4-Pro and Mistral-Medium-3.5—rated articles on a five-point favorability scale: "Each article was rated once by each judge" (Appendix, LLM Querying Details). Nine V-Party ideology dimensions were attached via politicians’ parties. These are model judgments. ^f2

- Original result: pooled neutral-judgment rates averaged across the four judges were 61.03% for Grokipedia and 70.27% for Wikipedia, a "9.24 percentage points" difference (§4.1, Neutral Votes; Table 2). These percentages count judgments, not articles on which all judges agreed; table labels and values were checked in HTML. ^f3

- Original comparative result: all four judges assigned Grokipedia higher mean absolute bias (Results). The abstract reports it "particularly favours economically right-wing politicians"; Wikipedia was rated more favorable toward socially liberal politicians. These relative patterns depend on the supplied ideology proxies and judges. ^f4

## Views

- Vlahos, Bied and De Bie conclude that replacing collaborative authorship with an LLM does not eliminate political evaluation. They also analyze judge bias and strictness, recognizing that apparent neutrality can change with the evaluator. Their conclusion is conditional on the model-based measurement. ^v1

## Summary

The audit extends previous US issue studies to politicians from many countries. It links members of government to party-level expert ideology ratings, then asks four different LLMs to rate article favorability. All judges rate Grokipedia as less neutral in mean absolute terms, although their absolute strictness differs. The authors distinguish favorability toward politicians from broader ideological associations: economic and social dimensions need not point in the same direction.

The pooled neutral rates provide a transparent headline within this design, but do not resolve whether human readers or domain experts would agree. Party scores imperfectly characterize individuals. Article matching and the WhoGov period select a subset of political biographies, not all articles or all politicians. Each model supplies one rating per article, and there is no human-rating validation. The snapshot predates publication by several months; it cannot characterize the current v0.3 site. The paper does not assess article factual accuracy or user persuasion.

## Key numbers

- 1,394 paired biographies across 145 countries; March 26, 2026 collection (Appendix 0.A.1).
- Four LLM judges and nine ideology dimensions (Methods).
- Average neutral votes: 61.03% Grokipedia / 70.27% Wikipedia; 9.24-point gap (§4.1, Table 2).

## Methods and limits

Cross-national selected biography sample, party-level ideology proxies, single model ratings and no human validation. Table percentages are pooled judgments. Full text: Grokipedia vs Wikipedia - An LLM-Based Audit of Political Neutrality - Full text.
