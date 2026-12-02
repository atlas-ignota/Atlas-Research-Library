---
type: "source"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["AI news sourcing and information-ecosystem effects"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Wikipedia Contributions in the Wake of ChatGPT"
author: ["Lyu, Liang","Siderius, James","Li, Hannah","Acemoglu, Daron","Huttenlocher, Daniel","Ozdaglar, Asuman"]
issued: "2025-05-08"
publisher: "Companion Proceedings of the ACM on Web Conference 2025"
doi: "10.1145/3701716.3715543"
arxiv: "2503.00757"
link: "https://doi.org/10.1145/3701716.3715543"
license: "CC BY 4.0"
tier: 1
bib: "verified"
---

# Wikipedia Contributions in the Wake of ChatGPT

**Provenance.** Complete four-page arXiv v1 PDF read; it carries the WWW Companion 2025 publication notice. Both DOI and arXiv metadata verified serially with bib. [Preprint](https://arxiv.org/abs/2503.00757). Found through reader/editor-impact searches.

**Who is behind it.** Researchers at MIT, Dartmouth's Tuck School and Columbia Business School, spanning economics, information systems and computing. No funding declaration found in the four-page paper. This is an independent observational study, with similarity to ChatGPT treated as a proxy for substitutability.

## Facts

- The study uses "24 months from December 2021 to November 2023" and 2,206 recently created articles from an ever-popular pool of 20,775 (§2.1, p. 2). Original dataset; the selected articles were created since January 2020. This is a popular/recent-article sample, not all Wikipedia. ^f1
- For edits the introduction explicitly says "suggestive but not statistically significant evidence" (§1, p. 2), and the conclusion calls the trend "suggestive, though inconclusive" (§4, p. 4). Original qualification of the results; stronger abstract phrasing should not override it. ^f2
- Table 1's six-month-recency, equal-weight model reports views coefficient "−29,013.340" and edits coefficient "−6.877" (p. 4), respectively p<.01 and p<.1; 6,060 observations each. Original regression results; column alignment verified against primary HTML. These are monthly outcome differences, not percentages, and the edit result does not pass p<.05. ^f3

## Views

- Lyu and colleagues interpret larger relative view declines for ChatGPT-similar articles as heterogeneous substitution. They propose studying contribution mechanisms further rather than claiming a proven aggregate editor exodus. ^v1

## Summary

The paper asks whether ChatGPT affected articles differently depending on how well its generated text resembled them. It generates Wikipedia-like text with GPT-3.5 Turbo, embeds that output and actual articles, and divides articles by median cosine similarity. It then compares changes before and after the November 2022 launch while controlling for article length, creation timing and overall trends.

Views show a negative relative difference for similar articles, with statistically significant coefficients for most article-age specifications. Edit results are weaker and generally close to zero. The displayed six-month model yields a roughly 29,000-view relative monthly difference and about seven edits, with the latter only meeting a 10% significance threshold. The body is explicit that contribution evidence is inconclusive.

The design estimates differences between similarity groups. It does not show a uniform encyclopedia-wide decline or prove that every decline reflects substitution by ChatGPT. It requires parallel counterfactual trends and assumes dissimilar articles are unaffected, or else estimates only their differential response. Similarity is an inferred proxy, not observed user exposure. The paper does not explicitly document exclusion of bot edits and nonhuman views; therefore its outcomes should not automatically be labeled human-only. The separate Signpost review raises that omission.

## Key numbers

2,206 selected articles; 24-month window; 6,060 article-month observations in Table 1; views −29,013.340 and edits −6.877 for its specific model (f1-f3).

## Methods and limits

Difference-in-differences with recency-specific regressions, 5% winsorization and model-based similarity. Parallel-trend and unaffected-control assumptions; sample-selection limits; uncertain human/bot filtering. No randomized exposure, measured donor response or long-run retention outcome.
