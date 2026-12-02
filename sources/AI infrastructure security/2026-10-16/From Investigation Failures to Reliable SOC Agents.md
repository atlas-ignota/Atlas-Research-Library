---
type: "source"
kind: "paper"
title: "From Investigation Failures to Reliable SOC Agents: Understanding and Improving LLM-Based Alert Triage"
author: ["Tsegai, Saimon Amanuel","Kantchelian, Alex","Yao, Danfeng (Daphne)","Gao, Peng"]
issued: "2026-10-07"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.10608"
arxiv: "2610.10608"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Human security review, rare threats and warning decisions"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2610.10608v1"
---

# From Investigation Failures to Reliable SOC Agents: Understanding and Improving LLM-Based Alert Triage

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://arxiv.org/html/2610.10608v1). Scope: Independently read v1 abstract, byline, §§III-A/B, IV-A/C, VI-A, VII/VIII and ethics; selected verification, not the dot's claimed full reading. The helper splits Danfeng Yao into two entries; the four-person document byline is used.

## Who is behind it

Virginia Tech, Google and NC State authors evaluate their own AIDA; no funding statement located in inspected text.

## Facts

- On a four-day replay, five GPT-4.1 strategies were compared on "1,247 alerts": 225 attack-related and 1,022 benign (§§III-B, IV-A). Original author experiments, as of 2026-10-07. ^f1
- "Self-Refine" corrected 16 decisions but broke 79; its false positives rose from 8 to 65. CoVe corrected 25 and broke 132 (§IV-C). Original author trace analysis, as of 2026-10-07. ^f2

## Views

- Tsegai et al. argue that extra computation alone did not resolve triage failures in this benchmark (§VIII); no universal claim follows. ^v1

## Reading limits

Replay labels count unmatched alerts benign; two reconnaissance phases dominate. No live SOC outcome or human review-capacity test.
