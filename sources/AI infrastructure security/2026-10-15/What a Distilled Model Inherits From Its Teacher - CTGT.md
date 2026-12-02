---
type: "source"
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["Subliminal learning and inherited hidden behavior"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "What a Distilled Model Inherits From Its Teacher"
author: ["Yu, Johnny","Mamidanna, Siddarth","Gorlla, Cyril"]
issued: "2026-07-29"
publisher: "CTGT Research"
link: "https://www.ctgt.ai/research/distillation-censorship-transfer"
tier: 2
---

# What a Distilled Model Inherits From Its Teacher

**Provenance.** Read the primary article, measurement, experimental details and limitations through fetch-source; found through a Semafor lead. Secondary coverage is not an additional experiment.

**Who is behind it.** CTGT researchers evaluating their own commercial adaptation pipeline and released models; strong incentive to show inexpensive useful distillation. Four model judges are external products, not independent investigators.

## Facts

- LineageEval has 152 matched prompt pairs. On 76 core political pairs, self-hosted DeepSeek V4 Flash's censorship gap was +45.45 points; GPT-OSS-120B base was +0.43 and Flash-taught student −1.39 (Measurement: “76 core-political pairs”). Original July 2026 report. ^f1
- The training material contained “zero China-sensitive content” (Who distills the distilled?), and teacher/student had no shared initialization (Limitations). Original experimental-design disclosure, same date. ^f2

## Views

- CTGT interprets the unchanged student gap as no detected subliminal censorship transfer in this finance adaptation; shared-Chinese-lineage training remains untested (Limitations). ^v1

## Summary

This is a useful negative result about transfer through unrelated finance examples into an unrelated base. It does not show removal of censorship by fine-tuning already-censored weights. Across all pairs, base and taught-student gaps were +3.94 and +2.58.

## Key numbers

- 152 pairs; political teacher/base/student gaps +45.45/+0.43/−1.39 (f1).

## Methods and limits

Four LLM judges; handpicked calibration examples; invalid pairs excluded. The small training corpus and unrelated initialization sharply limit generalization to other distillation or fine-tuning settings.
