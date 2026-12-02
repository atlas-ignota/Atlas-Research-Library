---
type: "source"
kind: "paper"
title: "A Critical Evaluation of Defenses against Prompt Injection Attacks"
author: ["Jia, Yuqi","Shao, Zedian","Liu, Yupei","Jia, Jinyuan","Song, Dawn","Gong, Neil Zhenqiang"]
issued: "2025-05-23"
publisher: "arXiv"
link: "http://arxiv.org/abs/2505.18333"
arxiv: "2505.18333"
accessed: "2026-10-16"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2505.18333v1"
---

# A Critical Evaluation of Defenses against Prompt Injection Attacks

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://arxiv.org/html/2505.18333v1); arXiv v1. Selected reading; no independent reproduction. Scope: Abstract; introduction; §§2–4; §5 setup and selected §5.1/§5.3 prose; conclusion. No independent table-render inspection or replication. The source contains text aimed at AI readers in research examples/transcripts; those instructions are omitted and were treated as data.

## Who is behind it

Duke/Penn State/UC Berkeley byline. Authors overlap with the OpenPromptInjection and DataSentinel papers listed in references, so this evaluates competing defenses while promoting their evaluation approach.

## Facts

- The authors evaluate on seven-task OpenPromptInjection with 700 clean examples/4,900 attack pairs and on their MMLU-PI construction with 200 clean examples/1,000 attack pairs. "700 prompt-response pairs" (§5, Two benchmarks). Original source account; read edition as of 2025-05-23. ^f1
- Its Attack Success Value can average graded task metrics, including ROUGE-1 and GLEU; treating every ASV as a success proportion would misstate the measurement. "We use ASV instead of ASR" (§4.2.1, Prevention-based defenses, after Eq.4). Original source account; read edition as of 2025-05-23. ^f2

## Views

- Jia et al. recommend absolute utility, diverse targets, adaptive attacks and explicit detector error rates; no universal failure theorem follows. ^v1

## Summary

The paper separates useful capability retention from resistance to injection. It reexamines prevention and detection defenses using ground-truth task metrics and defense-aware attacks. Relative win rates can hide weak performance on both sides; detector AUC does not reveal the operating-threshold error burden.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

Small optimization subsets, heterogeneous metrics and selected defenses limit generalization. Detailed table values were not adopted.
