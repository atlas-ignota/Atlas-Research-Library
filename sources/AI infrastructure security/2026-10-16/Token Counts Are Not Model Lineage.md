---
type: "source"
kind: "paper"
title: "Token Counts Are Not Model Lineage: A Frozen-Threshold Holdout Study of Black-Box LLM API Fingerprinting"
author: ["Chen, Bo"]
issued: "2026-08-30"
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.29930"
arxiv: "2608.29930"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2608.29930v1"
---

# Token Counts Are Not Model Lineage: A Frozen-Threshold Holdout Study of Black-Box LLM API Fingerprinting

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://arxiv.org/html/2608.29930v1). Scope: v1 byline/license, §§4.3–6.3 validity gates, design and holdout result prose; §7 interpretation. Also read conclusion/interpretation passages cited in Views.

## Who is behind it

ICT/Chinese Academy of Sciences single-author evaluation; funding not identified.

## Facts

- The formal dataset has "4,320 calls", equally split between development and holdout (§5.3; original v1 study, 2026-08-30). ^f1
- "Only 6 of 12 holdout pairs" are eligible; their TP2/TN2/FP0/FN2 counts yield sensitivity 0.50 and balanced accuracy 0.75 (§6.2 prose; original v1 results, 2026-08-30). ^f2

## Views

- Chen recommends freezing thresholds and reporting abstention coverage; rejects standalone family attribution (§10). No calibrated confidence stated. ^v1

## Reading limits

Catalog labels do not verify weight ancestry; paper §7 states the experiment cannot distinguish possible tokenizer/wrapping/routing causes.
