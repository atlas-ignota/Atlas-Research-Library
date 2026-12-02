---
type: "source"
kind: "paper"
title: "Selective divergence between Grokipedia and Wikipedia articles"
author: ["Mohammadi, Saeedeh","Yasseri, Taha"]
issued: "2026-05-15"
publisher: "Proceedings of the National Academy of Sciences"
link: "https://doi.org/10.1073/pnas.2603294123"
doi: "10.1073/pnas.2603294123"
arxiv: "2510.26899"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
bib: "verified"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Grokipedia sourcing, framing and correction"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Selective divergence between Grokipedia and Wikipedia articles

**Provenance.** Peer-reviewed PNAS brief report, found through scholarly search; read the publisher’s complete JATS text via Europe PMC (PMC13187788), since PNAS retrieval returned 403. Both DOI and arXiv bibliographies verified. Other version: How Similar Are Grokipedia and Wikipedia? A Multi-Dimensional Textual and Structural Comparison, arXiv:2510.26899 (v1 30 October 2025; v5 10 April 2026). The journal and preprint are one work, not independent studies. Read current preprint abstract/version history, not every earlier edition.

**Who is behind it.** Mohammadi and Yasseri list Trinity College Dublin/Technological University Dublin’s Centre for Sociology of Humans and Machines and University College Dublin. Research Ireland grants IRCLA/2022/3217 and 18/CRT/6049 supported the research; Yasseri also acknowledges Workday Inc. The authors declare no competing interest.

## Facts

- Original measurement, November 2025: "17,790 matched article pairs" were drawn from the 20,000 most-edited English Wikipedia pages (Abstract; Materials and Methods), rather than a random encyclopedia-wide sample. ^f1

- Original similarity measurement, November 2025: the first principal component of eight similarity measures explained 94% of variation, separating 6,089 highly similar pairs and 11,701 divergent pairs, approximately 34% / 66% (Results; Table 1). Authors describe a "bimodal structure" (Results). ^f2

- Original structural measurement, November 2025: Table 1’s all-pairs columns give mean article lengths 6,280 words for Wikipedia and 7,662 for Grokipedia, and "Mean references per 1k words" of 35 and 20. Row and grouped column alignment were checked directly in publisher JATS, not inferred from flattened PDF text. ^f3

- Original news-source proxy measurement, November 2025: divergent articles shifted rightward on average, while individual articles also shifted leftward; the frequently cited news sources "remain predominantly left-leaning" (Results, Fig. 1 discussion). This measures the orientation of rated news domains, not full article truth or all cited sources. ^f4

## Views

- Mohammadi and Yasseri interpret the result as selective, topic-specific adjustment rather than uniform debiasing. They warn that automated authorship obscures where bias enters and that reference content could propagate into later models (Discussion). Those are governance assessments and prospective risks, not measured downstream effects. ^v1

## Summary

The report pairs content similarity with source-orientation differences. Grokipedia’s overall expansion in length and complexity is concentrated among extensively rewritten articles. Minimally changed pages resemble Wikipedia in length and readability. The same heterogeneity appears in sourcing: little shift for similar pages and greater variance, with an average rightward movement, among divergent pages. Religion, history, and literature/art show the strongest rightward source shifts.

The study’s definition of political bias is narrow and explicit: an average of available media-domain scores, largely based on audience behavior on social media. It does not score the factual accuracy of individual claims or assign an intrinsic ideology to each article. Non-news sources and unrated domains fall outside that proxy. Because the frame selects heavily edited articles, the observed prevalence of divergence cannot be generalized to all Grokipedia pages. The final journal edition considerably expands the early preprint; reporting based on the original 1,800-page analysis should retain its original sample and version.

## Key numbers

- 17,790 pairs, selected from 20,000 most-edited pages (Materials and Methods).
- 6,089 highly similar / 11,701 different pairs (Table 1).
- Wikipedia / Grokipedia: 6,280 / 7,662 mean words; 35 / 20 mean references per 1,000 words (Table 1).

## Methods and limits

Eight lexical, n-gram, semantic and stylistic measures; PCA; multistage LLM topic categorization into 14 domains. Read the complete main article and structured table; supporting appendix was not recovered in this run. No claim-level verification or causal evidence of company intent. Full text: Selective divergence between Grokipedia and Wikipedia articles - Full text.
