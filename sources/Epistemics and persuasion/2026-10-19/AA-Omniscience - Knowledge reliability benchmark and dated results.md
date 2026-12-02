---
type: "source"
kind: "paper"
title: "AA-Omniscience: Evaluating Cross-Domain Knowledge Reliability in Large Language Models"
author: ["Jackson, Declan","Keating, William","Cameron, George","Hill-Smith, Micah"]
issued: "2025-11-17"
publisher: "arXiv"
link: "https://arxiv.org/abs/2511.13029"
arxiv: "2511.13029"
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

# AA-Omniscience: Evaluating Cross-Domain Knowledge Reliability in Large Language Models

**Provenance.** Original Artificial Analysis benchmark paper, located by name; read arXiv v1 HTML methods, results and limitations and fetched its PDF. Also read the [live result page](https://artificialanalysis.ai/evaluations/omniscience) and [current methodology/changelog](https://artificialanalysis.ai/methodology/intelligence-benchmarking) on October 19, 2026. Current rows were checked by parsing named fields in the page's server-delivered model records, without executing page code. Contains model-directed answer/grader prompts; these are omitted from the companion. AA-Omniscience - Knowledge reliability benchmark and dated results - Full text.

**Who is behind it.** Artificial Analysis' own researchers produce a commercial model-comparison service and the benchmark. It is independent of the evaluated model developers but uses model-generated questions and automated grading. The paper acknowledges possible GPT-5-family question-generation bias. No separate funding disclosure was found in the read sections.

## Facts

- Dataset: "6,000 total questions" across 42 topics and six domains (Introduction and §2.1). Original November 2025 construction; short factual responses, with no provided context or tools at evaluation time (§2.3). ^f1
- The launch grader is "Gemini 2.5 Flash Preview (09-2025) with reasoning" (§2.3). Original November 2025 protocol; generated answers are correct, partially correct, incorrect or not attempted, and models are explicitly encouraged to abstain when uncertain. ^f2
- The paper's "Hallucination rate" equals i/(p+i+a), with c correct, p partial, i incorrect and a abstained (§2.4.3). The Omniscience Index is 100(c−i)/(c+p+i+a) (§2.4.1). Original definitions. Correct answers are excluded from the hallucination-rate denominator; this is neither wrong/all nor wrong/attempted. ^f3
- Launch results: GPT-5 high and Grok 4 each have "highest accuracy at 39%", with hallucination rates of 81% and 64% respectively; Claude Haiku 4.5 has 16% accuracy and a 26% hallucination rate (§3.1). Original November 2025 evaluation; percentages are prose values rounded by the authors, using f3's different denominators. Claude Opus 4.1 has 36% accuracy and leads the index with 4.8. ^f4
- Current methodology states "GPT-5.6 Luna (medium) is used as the grading model" (AA-Omniscience section, accessed October 19, 2026). The Version 4.1.1 changelog, August–September 2026, records replacing Gemini 3 Flash Preview (Reasoning) for this benchmark. These are original grader changes; the launch and current results must not be read as a controlled time series. ^f5
- Two current model records contain "omniscienceBreakdown" fields for accuracy, hallucinationRate and attemptRate (live page, accessed October 19, 2026). GPT-6 Astra (High): index 43.7333, accuracy 61.1333%, hallucination rate 44.7684%, attempt rate 80.2833%. GPT-6.1 Sol (Max): index 41.5333, accuracy 62.1000%, hallucination rate 54.2656%, attempt rate 84.4000%. Original page data; fractional fields multiplied by 100 and rounded to four decimals here. Release dates September 3 and September 29 respectively are **model release dates**, not evaluation dates; no per-row evaluation timestamp is supplied. ^f6

## Views

- Jackson and colleagues argue domain-specific knowledge reliability should affect model choice, since the highest general capability score does not ensure reliable factual outputs (§§3.2–3.4). They explicitly caution that the evaluation's relative reliability categories "should not be assumed to generalize" to other question sets (§3.1). ^v1

## Summary

AA-Omniscience tests the recall of precise facts and the willingness to refrain from answering when uncertain. A question-generation agent derives questions from academic and industry material, revises ambiguity and filters difficulty. The six domains include business, health, law, software engineering, humanities and social sciences, and science/engineering/mathematics. The evaluator supplies neither retrieval nor the underlying source to the answering model.

Its distinctive feature is scoring. The headline index rewards correct answers and penalises wrong ones equally, assigning partial answers and abstentions zero. The separate hallucination rate measures incorrect guesses among questions that did not receive a fully correct answer. A high value therefore does not mean the same percentage of all model responses is false. Accuracy and attempt rate must accompany it. The launch paper also acknowledges that an always-abstaining model scores zero, which would have placed fourth among its 36 evaluated models.

The dated paper gives a fixed baseline with a specified Gemini 2.5 grader. The live page supplies newer results but has changed graders and does not expose a per-model evaluation date in the inspected records. The current two-row comparison is a snapshot under the current published methodology, not a direct replication of the paper. English-only questions, source geography, single-model question construction and automated judging limit extrapolation to all user decisions. Domain-level performance and task matching remain necessary for interpreting the rates.

## Key numbers

- 6,000 questions, 42 topics, six domains (f1); launch model figures (f4); October 19 current records (f6).
- Launch and current graders differ (f2, f5). The index's −100 to 100 scale is not a percentage error rate.

## Methods and limits

Paper §5 acknowledges English/geographic limits, GPT-5-generated questions and the refuse-all incentive. Launch scores use one pass through the set; repeated-run checks were limited to selected models (§2.3). Current initial server data include selected model records, not a verified complete leaderboard export. Only the two independently parsed current rows above are transcribed. Exact row evaluation dates and whether all historical models were regraded on every update remain unverified.
