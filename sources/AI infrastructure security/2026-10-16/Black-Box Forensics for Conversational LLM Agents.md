---
type: "source"
kind: "paper"
title: "Black-Box Forensics for Conversational LLM Agents"
author: ["White, Isadora","Jafari, Yasaman","Berg-Kirkpatrick, Taylor"]
issued: "2026-06-21"
publisher: "arXiv"
link: "https://arxiv.org/abs/2606.22698"
arxiv: "2606.22698"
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
original: "https://arxiv.org/html/2606.22698v2"
---

# Black-Box Forensics for Conversational LLM Agents

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://arxiv.org/html/2606.22698v2). Scope: v2 byline/license, registry history, §3 definition/data and Table 2, §5 results and Table 4. Also read conclusion/interpretation passages cited in Views. Read revision: 2026-10-07.

## Who is behind it

UC San Diego authors evaluate their own method; funding not identified in checked passages.

## Facts

- Closed-set attribution among six base models reaches "98% accuracy"; Table 2 specifies five-fold cross-validation (§§1,5/Table 2; original v2 report, 2026-10-07). ^f1
- The ELECTRA-large prompt-matching cross-encoder reaches "0.768 AUC" on the synthetic single-pair evaluation (§5/Table 4; original v2 report, 2026-10-07). ^f2

## Views

- White et al. propose ordinary-conversation forensics for investigative workflows (§6); no calibrated confidence stated. ^v1

## Reading limits

Airline results, unseen-model generalization, prompt shifts and pair-count arithmetic were not checked.
