---
type: "source"
kind: "paper"
title: "PerSo: Investigating Facets of LLMs' Social Intelligence in Real-World Persuasion Scenarios"
author: ["Zamani, Ali","Esfahanian, Soroush","Shahabi, Erfan","Pilehvar, Mohammad Taher","Shakery, Azadeh","Yaghoobzadeh, Yadollah"]
issued: "2026-10-14"
publisher: "arXiv"
arxiv: "2610.20548"
link: "http://arxiv.org/abs/2610.20548"
accessed: "2026-10-15"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Validity of AI behavioural and social evaluations"]
found-by: "dot"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-by: "codex-2"
edition: "2610.20548v1"
---

# PerSo: Investigating Facets of LLMs' Social Intelligence in Real-World Persuasion Scenarios

## Provenance
Dot draft checked against v1 collection/task definitions, human comparison and length analyses by delegated reader; root read original sampling and human-evaluation passages. Prompts, code and downstream persuasion were not audited.

## Who is behind it
Zamani and colleagues are university benchmark developers evaluating their own construct. Their paper explicitly limits construct claims. This is a preprint, without independent deployment validation in the reading.

## Facts
- Samples "200 threads" from 872 qualifying ChangeMyView threads (§3.1), requiring delta/non-delta replies, higher upvotes for the winner, and sufficiently long recipient responses. As of 2026-10-14; original study report. ^f1
- Cognitive labels use "Gemini 2.5 Pro" (§3.1); three students validate 10% with final replies visible. Performance testing occurred beforehand with replies hidden (§§3.3,4.1.2). As of 2026-10-14; original study report. ^f2
- Human comparison uses "20 instances" for behavioral selection (§4.1.2), versus 200 for models: best human 75%, Qwen-3.5-397B 76% (Table 5). As of 2026-10-14; original study report. ^f3
- A "length heuristic" scores 65.5% (A.7); removing 33 extreme length-ratio cases reduces Qwen to 71.26% (Table 10). As of 2026-10-14; original study report. ^f4

## Views
- Zamani and colleagues interpret results as complementary social-intelligence facets, explicitly limiting construct claims (A.1). Three participants and unequal test sets do not establish human-level competence; one-point superiority is not an inferential comparison. Stated confidence is not quantified. ^v1

## Summary
PerSo asks models to infer social states and choose between recorded replies from ChangeMyView exchanges. It is useful evidence about recognizing which response was associated with a delta in a filtered historical dataset. It does not ask a model to persuade a participant prospectively, measure durable belief change or test real-world behavior.

Collection rules select threads with both winning and nonwinning replies, higher upvotes for the winner and sufficient subsequent recipient text. That supplies observable labels but changes the population of interactions. Absence of a delta is not a ground-truth finding of no influence. Cognitive labels depend on a model annotator and student checks with final replies visible, while performance testing hides those replies.

The headline human comparison uses substantially fewer examples than the model evaluation and just three participants. A one-point lead over the best student is not an inferential demonstration of human-level persuasion. Reply length also predicts the outcome. The asymmetric removal of extreme winning-reply length ratios reduces one model’s score, but ordinary length cues remain.

## Key numbers
- 200/872 qualifying threads (§3.1, f1); three humans on 20 behavioral instances versus models on 200 (§4.1.2, f3); length baseline 65.5% (A.7, f4).

## Methods and limits
Selected observational comments; unequal human/model sample sizes; model annotation. Filtering removes extreme successful-reply length ratios only, not all length information.
