---
type: "source"
kind: "post"
title: "Why Attack Success Rate Gives a False Picture of Backdoor Removal"
author: ["Voyer, Geoffrey"]
issued: "2026-02-24"
publisher: "LessWrong"
link: "https://www.lesswrong.com/posts/2sT9ykYacCs4L8bx2/why-attack-success-rate-gives-a-false-picture-of-backdoor"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Backdoor removal and behavioral recovery"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://www.lesswrong.com/posts/2sT9ykYacCs4L8bx2/why-attack-success-rate-gives-a-false-picture-of-backdoor"
---

# Why Attack Success Rate Gives a False Picture of Backdoor Removal

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://www.lesswrong.com/posts/2sT9ykYacCs4L8bx2/why-attack-success-rate-gives-a-false-picture-of-backdoor). Scope: Original byline/date; methods/metric definitions, Tables 2/3/7 HTML row/columns and appendix evaluation methodology; plots/artifacts untested.

## Who is behind it

Self-published BlueDot Technical AI Safety project; own reproduction/extension of Backdoor Attribution; not peer reviewed.

## Facts

- Two 7B models are tested on 256 held-out Alpaca prompts; fixed-output ASR checks a "fixed phrase" rather than all harmfulness (ASR View; Metric Trap). Original author evaluation as of 2026-02-24. ^f1
- At 32 Llama2 heads ablated, ASR is 65.23%; 241/256 outputs refuse and 3 are "Good". Clean-input good answers fall 168→161/256 (Table 2; AppendixTables3/7). Original evaluation as of 2026-02-24; HTML columns checked. ^f2

## Views

- Voyer argues that fixed-string suppression overstates useful recovery; this does not invalidate every ASR definition. ^v1

## Reading limits

One fixed-refusal LoRA setting; ablation/steering; no persistence or independent artifact audit.
