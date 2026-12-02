---
type: source
kind: paper
title: "Intent-aligned Formal Specification Synthesis via Traceable Refinement"
author: ["Ye, Zhe", "Yang, Aidan Z. H.", "Su, Huangyuan", "Liao, Zhenyu", "Tenka, Samuel", "Qin, Zhizhen", "Ghai, Udaya", "Song, Dawn", "Kong, Soonho"]
issued: 2026-04-12
publisher: "arXiv"
link: "https://arxiv.org/abs/2604.10392"
arxiv: "2604.10392"
accessed: 2026-10-12
tier: 1
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Intent-aligned Formal Specification Synthesis via Traceable Refinement

**Provenance.** Read [v1 HTML](https://arxiv.org/html/2604.10392v1), method/§5; found via Verina. Full text: Intent-aligned Formal Specification Synthesis via Traceable Refinement - Full text.

**Who is behind it.** Berkeley/Harvard students and AWS researchers; student work during AWS internships. Authors evaluate their own VeriSpecGen; industrial affiliation is not an industrial deployment result.

## Facts

- On Verina SpecGen, Opus4.5 improved from 59.0% to "86.6%" with traceable refinement (Table2). Original April 2026 benchmark. ^f1
- Synthesis used "up to 25 iterations", at most 60 generated tests and "using LLM generated program as the test oracle" (§5.1). Official benchmark tests were withheld from synthesis. Original setup, April 2026. ^f2

## Views

- Ye and colleagues argue requirement decomposition and localized repair improve intent alignment; ablations associate removing decomposition with the largest loss (§5.2). Confidence limited to the tested benchmark. ^v1

## Summary

The workflow breaks a supplied description into requirements, links clauses to tests, repairs implicated constraints and challenges the result adversarially. It evaluates a concrete workflow. It still validates supplied descriptions under the benchmark's bounded evaluation and uses a generated program as an internal oracle. Unstated adopter needs can remain missing.

## Key numbers

Table2 gives the main gain; Table3's direct refinement scored 72.2%, versus 86.6% for the full workflow.

## Methods and limits

Baseline pass@1 averaged over five runs; full pipeline receives iterative test feedback. No expert-hours, equal-cost comparison, integration or maintenance result.
