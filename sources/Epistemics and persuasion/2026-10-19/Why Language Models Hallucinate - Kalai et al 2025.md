---
type: "source"
kind: "paper"
title: "Why Language Models Hallucinate"
author: ["Kalai, Adam Tauman","Nachum, Ofir","Vempala, Santosh S.","Zhang, Edwin"]
issued: "2025-09-04"
publisher: "arXiv"
link: "https://arxiv.org/abs/2509.04664"
arxiv: "2509.04664"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["LLM factuality benchmarks and hallucination rates"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Why Language Models Hallucinate

**Provenance.** OpenAI/Georgia Tech theoretical paper, found through the official [September 5, 2025 explanation](https://openai.com/index/why-language-models-hallucinate/). Read the September 4 CDN edition's introduction, post-training analysis and limitations; checked the arXiv v1 licence. The blog and paper are versions of the same research account; the numerical SimpleQA illustration below is in the blog, repeating the GPT-5 system card rather than a new experiment. Why Language Models Hallucinate - Kalai et al 2025 - Full text.

**Who is behind it.** Three authors are at OpenAI and Santosh Vempala is at Georgia Tech. Vempala acknowledges NSF CCF-2106444 and a Simons Investigator award (p. 1). This is a developer-linked theoretical explanation of a problem in its own products; mathematical statements and the authors' account of industry incentives should be distinguished from population-level measurements.

## Facts

- Under binary scoring, "guessing when unsure maximizes expected score" (§1.2, p. 4). Original mathematical incentive claim as of September 4, 2025, under the stipulated scoring rule; not a measured hallucination percentage. ^f1
- The September 5 blog's SimpleQA table labels the outcome "Error rate" and "wrong answer, lower is better" (section Studying for the test). It reports gpt-5-thinking-mini: 22% correct, 26% errors, 52% abstentions; OpenAI o4-mini: 24% correct, 75% errors, 1% abstentions. Each denominator is all evaluated questions, and each model's three shares totals 100%. Repeats the [GPT-5 system card](https://cdn.openai.com/gpt-5-system-card.pdf), not independent validation. Table columns checked in the official HTML. ^f2
- The authors explicitly state "Hallucinations are inevitable only for base models" (§3.1, arXiv v1 subsection heading). As of September 2025; the theoretical lower bounds concern modelling assumptions and do not assert that every deployed assistant must produce a nonzero fixed percentage of errors. ^f3

## Views

- Kalai and colleagues argue that mainstream evaluation rewards guessing and that adding an isolated hallucination test will not repair the overall incentive. They recommend modifying widely used evaluations to reward appropriate uncertainty (§§1.2, 4 and 6). This is their causal and institutional assessment, not an experimental estimate of the share of errors caused by leaderboards. ^v1
- They argue search and reasoning reduce some errors without eliminating the scoring incentive to guess when retrieval fails (§5, p. 15). Confidence is a theoretical argument, not a finding that retrieval has no benefit. ^v2

## Summary

This work provides a framework for interpreting measured rates rather than a general model-ranking table. It connects generation errors under pretraining to a supervised validity-classification problem and examines how post-training evaluations can select for guessing. The argument is compatible with error-free training examples: imperfect distribution learning can still produce errors. It does not supply a universal deployment error floor or measure all contemporary models on one common task.

The companion public explanation gives a useful within-SimpleQA example. o4-mini answers slightly more questions correctly than gpt-5-thinking-mini but gives substantially more wrong answers; the latter abstains on many more items. An accuracy-only ranking would conceal that distinction. Those rounded shares belong to a particular system-card evaluation, with all questions as denominator; they should not be substituted for incorrect answers conditional on attempted answers or for claim-level error rates.

The paper's limitations include its simplified error categories, limited treatment of hidden user context and ambiguous intent, and the distinction between single factual questions and open-ended answers with different degrees of error. Its recommendation is to alter incentives in the main evaluations, while recognising that richer uncertainty communication goes beyond an explicit “I don't know.” The main contribution to the library is therefore methodological and explanatory alongside the dated numerical illustration.

## Key numbers

- 22/26/52% versus 24/75/1% correct/error/abstained in the September blog's SimpleQA illustration: f2; no cross-benchmark comparison.

## Methods and limits

Theoretical reductions and stylised models, illustrative chatbot queries, and a review of influential evaluation scoring. The theory does not identify how much a given production error rate is due to architecture, missing facts, ambiguous prompts or grading incentives. Full proofs were not independently verified in this reading. The freely accessible blog helper returned 403, but its original HTML table was read with the browser.
