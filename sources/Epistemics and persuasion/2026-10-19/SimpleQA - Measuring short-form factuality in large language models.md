---
type: "source"
kind: "paper"
title: "Measuring short-form factuality in large language models"
author: ["Wei, Jason","Nguyen, Karina","Chung, Hyung Won","Jiao, Yunxin Joy","Papay, Spencer","Glaese, Amelia","Schulman, John","Fedus, William"]
issued: "2024-11-07"
publisher: "arXiv"
link: "https://arxiv.org/abs/2411.04368"
arxiv: "2411.04368"
accessed: "2026-10-19"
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

# Measuring short-form factuality in large language models

**Provenance.** Original OpenAI benchmark paper; found through the official October 30, 2024 [launch](https://openai.com/index/introducing-simpleqa/). Read the CDN PDF, especially pp. 1–8; Table 3 rendered and visually checked. bib verifies the November 7 arXiv edition. The helper reverses Karina Nguyen's name; the author field follows the official launch byline. Same work: [CDN paper](https://cdn.openai.com/papers/simpleqa.pdf) and arXiv v1. Contains prompts addressed to model graders; those instructions are omitted from the companion. SimpleQA - Measuring short-form factuality in large language models - Full text.

**Who is behind it.** OpenAI researchers design the test and evaluate their own models alongside Anthropic models. Questions were selected to defeat GPT-4-family outputs, so the task is deliberately difficult rather than a sample of ordinary user questions. Human annotators supplied and independently verified reference answers.

## Facts

- Dataset: "4,326 short, fact-seeking questions" (p. 2). As of the 2024 paper; original benchmark construction. Questions must have one stable answer and be answerable by December 31, 2023 (§2.1, p. 3). ^f1
- Quality audit: "the error rate of our benchmark is around 3%" (§2.2, p. 4). Original estimate from a third human answering 1,000 sampled questions, after manual adjudication; assumes no grader false positives. This is reference-set error, not model hallucination. ^f2
- Grading allows "correct," "incorrect," or "not attempted" (§2.4, p. 5). Original protocol, 2024. Overall correct uses all questions; correct-given-attempted uses only correct plus incorrect answers (p. 6). Abstentions therefore lower overall accuracy but are not counted as incorrect answers. ^f3
- Table 3, "Performance of various models on SimpleQA" (p. 7), gives the following percentages. Original 2024 evaluation; rows and columns visually verified. GPT snapshot dates are not supplied in the table; preserve the published labels. ^f4

| Model label in paper | Correct / all questions | Not attempted / all | Incorrect / all | Correct given attempted |
|---|---:|---:|---:|---:|
| GPT-4o-mini | 8.6% | 0.9% | 90.5% | 8.7% |
| GPT-4o | 38.2% | 1.0% | 60.8% | 38.0% |
| OpenAI o1-mini | 8.1% | 28.5% | 63.4% | 11.3% |
| OpenAI o1-preview | 42.7% | 9.2% | 48.1% | 47.0% |
| Claude-3-opus (2024-02-29) | 23.5% | 39.6% | 36.9% | 38.8% |
| Claude-3.5-sonnet (2024-06-20) | 28.9% | 35.0% | 36.1% | 44.5% |

## Views

- Wei and colleagues regard the benchmark as a targeted test of whether models "know what they know" (abstract, p. 1), not a complete factuality measure. They leave generalisation from short answers to lengthy factual responses explicitly unresolved (§5, p. 8). ^v1

## Summary

SimpleQA measures closed-book answers to short factual questions, with a reference answer and a classifier distinguishing success, contradiction and non-attempt. Humans created questions and a second annotator independently answered them; retained items needed agreement and distinct supporting source domains. The adversarial collection rule required at least one incorrect answer from the models used during construction. Thus high wrong-answer percentages describe a hard selected question set, not the percentage of everyday ChatGPT outputs that are false.

The paper reports both breadth of knowledge, measured as correct answers out of all questions, and precision conditional on attempting an answer. Its 2024 results illustrate why these cannot be collapsed casually: o1-preview has more correct answers than GPT-4o and fewer incorrect answers, while abstention patterns differ substantially across smaller and larger models and across developers. These are within-SimpleQA comparisons using the paper's published labels. They are not comparable to summary consistency or reference-fabrication percentages.

The authors discuss F-score as a combination of the two correct-answer metrics, but identify incentives to guess even under that score. They also describe penalising incorrect answers explicitly. A third-annotator audit found residual ambiguous or conflicting-source questions, producing an estimated reference-set error near 3%. Neither the benchmark's narrow task nor its approximate ground truth establishes general factual reliability.

## Key numbers

- 4,326 items; 1,000-item ground-truth audit; about 3% estimated dataset error: f1–f2.
- Model-specific correct, abstained and incorrect shares: f4, Table 3 p. 7. Rounding and the printed GPT-4o correct-given-attempted entry are retained as published rather than silently recalculated.

## Methods and limits

Short answers, no browsing in the launch comparison, adversarial item selection, automated grading and incomplete exact GPT snapshot identification. The article reports only two disagreements in a manually read stratified sample of 300 graded completions, and explicitly says it did not formally study grader performance (p. 5). The public benchmark may later be exposed to training; a later score needs its own model, prompt and grader version.
