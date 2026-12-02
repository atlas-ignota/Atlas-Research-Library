---
type: "source"
kind: "post"
title: "Introducing the next generation of Vectara's Hallucination Leaderboard"
author: ["Awadallah, Ahmed","Mendelevitch, Ofer"]
issued: "2025-11-19"
publisher: "Vectara"
link: "https://www.vectara.com/blog/introducing-the-next-generation-of-vectaras-hallucination-leaderboard"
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

# Introducing the next generation of Vectara's Hallucination Leaderboard

**Provenance.** Primary launch and methodology post, found from the repository's version links; helper text read, especially How Does Vectara's Hallucination Leaderboard Work? and What's In The New Dataset? Contains benchmark instructions directed at models, omitted here. Separate work from [[Vectara Hallucination Leaderboard - Versioned summarisation results]].

**Who is behind it.** Vectara's Ahmed Awadallah and Ofer Mendelevitch explain the company's own benchmark and promote its HHEM and hallucination-correction APIs. Its claims of enterprise realism and rigour are vendor judgements, not independently established external validity.

## Facts

- The post is dated "NOV 19, 2025" (heading). Original launch date, not the date of every row subsequently added to the live leaderboard. ^f1
- A summary receives a hallucination flag when its HHEM score is "< 0.5" (How Does Vectara's Hallucination Leaderboard Work?). Original measurement rule as of November 2025; the rate is the share of scored summaries flagged, not the share of their individual claims that are false. ^f2
- "We calculate the hallucination rate only on articles that the LLM successfully summarizes" (same section). Original revised denominator, November 2025. Refusals are excluded from this rate and affect answer rate separately. ^f3
- The dataset grows "from 1,000 to over 7,700 unique articles" and includes texts "up to 32K tokens" (What's In The New Dataset?). Original protocol change, November 2025; the larger set changes length, domains and difficulty, not just sample size. ^f4

## Views

- Awadallah and Mendelevitch say the "updated leaderboard forms a new baseline" (Conclusion), attributing higher observed rates to longer and harder fresh documents. This is an explicit reason not to treat the new scores as directly comparable historical observations. ^v1

## Summary

The November 2025 redesign changed Vectara's summary-consistency evaluation substantially. It expanded a short-article benchmark into a larger mixed-domain collection, including long and technically demanding documents and a revised summarisation prompt. Each generated summary is checked with Vectara's commercial HHEM detector and becomes one binary scored unit using the stated threshold. Article-level rates should therefore remain distinct from claim-level factuality.

The post clarifies the treatment of refusal: a model's hallucination rate is conditional on articles it successfully summarises. The separately reported answer rate is essential because selective refusal can lower the conditional error rate. This account conflicts with the live repository FAQ's inherited statement about evaluating only a subset answered by every model. The discrepancy is recorded rather than reconciled by assumption.

The redesign's value is its dated protocol description. It explains why percentages from the earlier and later leaderboards cannot be concatenated, even for models with identical labels. Its claims that the corpus represents enterprise use and that its detector provides trustworthy rankings need separate validation. The post supplies neither a general user-query error rate nor an independent audit of HHEM. Its own sales conclusion makes the commercial interest explicit.

## Key numbers

- HHEM threshold below 0.5; more than 7,700 articles; maximum stated length 32K tokens: f2 and f4.

## Methods and limits

Non-public article corpus, automatic grading and selected model coverage. The prose explains the protocol but does not provide human adjudication of every scored summary or exact per-model denominator counts.

## Full-text restriction

Unavailable: plain "All rights reserved" and no reuse licence; the page footer states "All Rights Reserved." The Apache-2.0 repository is a different work and is preserved separately.
