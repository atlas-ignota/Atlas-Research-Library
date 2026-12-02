---
type: "source"
kind: "report"
title: "OpenAI o3 and o4-mini System Card"
author: ["OpenAI"]
issued: "2025-04-16"
publisher: "OpenAI"
link: "https://openai.com/index/o3-o4-mini-system-card/"
accessed: "2026-10-19"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["LLM factuality benchmarks and hallucination rates"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# OpenAI o3 and o4-mini System Card

**Provenance.** Primary developer system card found through the official April 16, 2025 landing page. Read §3.3 and visually checked Table 4 on printed p. 4 of the [CDN PDF](https://cdn.openai.com/pdf/2221c875-02dc-4789-800b-e7758f3722c1/o3-and-o4-mini-system-card.pdf). The [migrated HTML](https://deploymentsafety.openai.com/o3) incorrectly labels its publication March 1, 2024; metadata follows the original release page rather than that inconsistent migration field. Other safety sections were not substantively reviewed here.

**Who is behind it.** OpenAI evaluates its own models. These are internal benchmark results rather than a random sample of production conversations or an independent accuracy audit.

## Facts

- The card uses "SimpleQA" and "PersonQA" (§3.3, p. 4): short fact-seeking questions and publicly available facts about people respectively. Original April 2025 evaluation; the prose describes measuring accuracy on attempted answers but does not fully specify the denominator of each displayed rate. ^f1
- Under Table 4's "hallucination rate (lower is better)" label, SimpleQA values are o3 0.51, o4-mini 0.79, o1 0.44; PersonQA values are 0.33, 0.48 and 0.16 respectively (p. 4). Original reported proportions, visually checked in their own rows and columns; these correspond to 51/79/44% and 33/48/16%. ^f2
- Table 4 separately reports "accuracy (higher is better)": SimpleQA o3 0.49, o4-mini 0.20, o1 0.47; PersonQA 0.59, 0.36, 0.47 (p. 4). Original April 2025 figures. Do not assume hallucination is one minus accuracy: several displayed pairs do not sum to one. The card does not report a complete correct/incorrect/abstain decomposition. ^f3

## Views

- OpenAI says o3 "tends to make more claims overall", increasing both correct and hallucinated claims, and calls for more research into the cause (§3.3, p. 4). This is its interpretation of the o1/o3 difference, not a demonstrated causal mechanism. ^v1

## Summary

The launch card is a useful dated record that newer reasoning models did not uniformly improve every reported hallucination measure. It reports results for o1, o3 and o4-mini on two factuality evaluations. In both, the hallucination rows increase from o1 to o3 and are highest for o4-mini, while accuracy can also rise. This describes the specific card evaluation, not the overall factual reliability of those deployed products.

The source is less clear about denominators than the original SimpleQA paper. It describes measuring accuracy for attempted answers but presents accuracy and hallucination values that do not consistently exhaust one whole. The right record is therefore the two rows as published, with the uncertainty visible, rather than an invented reconstruction of abstentions. The separately documented original SimpleQA protocol and later GPT-5 blog illustration provide fuller decompositions for their own experiments; they should not be used to fill this card's missing cells automatically.

OpenAI attributes part of o3's behaviour to making more claims and notes that the difference is more pronounced on PersonQA. The explanation is tentative. It suggests why answer length and coverage should accompany error rates but does not isolate their contribution experimentally. This reading was confined to the hallucination evaluation and publication metadata, leaving the rest of the system card outside the scope of the note.

## Key numbers

- Table 4, p. 4: f2–f3. Values preserved as published proportions and clearly labelled percentage equivalents.

## Methods and limits

No full denominator formula, item-level sample size, confidence intervals or abstention table in the read subsection. Exact deployed model snapshots and browsing configuration are not specified there. Do not compare these values with Vectara, AA-Omniscience or citation fabrication, or silently substitute later evaluations of the same model label.
