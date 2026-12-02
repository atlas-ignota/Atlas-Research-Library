---
type: "source"
kind: "paper"
title: "Thought Anchors: Which LLM Reasoning Steps Matter?"
author: ["Bogdan, Paul C.","Macar, Uzay","Nanda, Neel","Conmy, Arthur"]
issued: "2025-06-23"
publisher: "arXiv"
link: "https://arxiv.org/abs/2506.19143"
arxiv: "2506.19143"
original: "https://arxiv.org/html/2506.19143v4"
version: "Read v4 dated 2025-10-27; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Agent trace integrity and monitorability"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Thought Anchors: Which LLM Reasoning Steps Matter?

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Thought Anchors - Which LLM Reasoning Steps Matter.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://arxiv.org/html/2506.19143v4); this is a source reading, without experimental replication.

## Who is behind it

MATS researchers evaluate their own attribution methods; not independent replication.

## Facts

- The main R1-Distill-Qwen-14B analysis selects 20 MATH questions with 25–75% success and one correct/incorrect trace each. Exact excerpt: "20 challenging but doable questions" (§2.1). As of 2025-10-27. original sample design ^f1
- Attention-suppression and resampling sentence-link matrices correlate positively for 90% of traces, mean r=.20. Exact excerpt: "positively correlated for 90% of reasoning traces" (Appendix N.1). As of 2025-10-27. original cross-method comparison ^f2

## Views

- Authors argue convergence of sentence-resampling, attention and suppression measures supports sentence-level analysis, while explicitly calling the work preliminary. ^v1

## Summary

Thought Anchors studies the causal relevance of written reasoning sentences using black-box counterfactual resampling, attention patterns and attention suppression. The main dataset contains one correct and incorrect trace for each of 20 MATH questions selected for 25–75% R1-Distill-Qwen-14B success; only pre-convergence sentences enter analysis (§2.1). Planning and uncertainty-management sentences emerge as influential under resampling, while forced-answer tests emphasize computation. Two sentence-link methods show positive correlation for 90% of traces, mean r=.20 (Appendix N.1). A separate Qwen3-30B-A3B study analyzes correct traces for 2,492 selected MMLU questions (§6). Position confounding, alternative sufficient causes and out-of-distribution suppression limit causal interpretation; this is not a monitor-effectiveness experiment.

## Methods and limits

§2.1, §3–§4 excerpts, §6–§8, Appendix E opening and N.1. No images/code/replication.

Selected problem difficulty and successful traces; GPT-4o sentence labeling; attention-position confounding; resampling cost; alternative sufficient causes; semantic and out-of-distribution assumptions.

## Import checks and corrections

- No material factual correction found; preserve separate samples/models and preliminary status.

## Source and versions

- https://arxiv.org/html/2506.19143v4
