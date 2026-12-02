---
type: source
kind: paper
title: "How Powerful are LLMs in Generating Formal Program Specifications?"
author: ["Yang, Fanpeng", "Li, Xing", "Wang, Shuling", "An, Jie", "Sun, Zeyu", "Feng, Shenghua", "Wang, Wenhan", "Wang, Weiyi", "Zhan, Naijun", "Xu, Fanjiang"]
issued: 2026-08-13
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.13077"
arxiv: "2608.13077"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["Formal verification effort and specification intent","AI-assisted proof generation and specification validation","Human effort in AI-assisted formal verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# How Powerful Are LLMs in Generating Formal Program Specifications?

**Provenance.** Read [v1 HTML](https://arxiv.org/html/2608.13077v1), §§1,3.2,4.2–4.3, Appendix J; found through specification searches. The arXiv PDF is the ICML 2026 camera-ready (PMLR 306), 29 pages. On 2026-10-12 the full-text pass checked f1, f2 and v1 against the PDF; quotes, sections and Table 2 counts match. Full text: How Powerful Are LLMs in Generating Formal Program Specifications - Full text.

**Who is behind it.** ISCAS/UCAS, Peking University and Zhongguancun Lab researchers; authors evaluate their Coins framework. Preprint, not an independently replicated result.

## Facts

- Human Rocq specifications for 164 HumanEval tasks required "several person-weeks of expert effort" (§1). Original construction estimate, August 2026. ^f1
- Gemini3 Pro Preview produced 128 compiling specifications and 46 candidate specifications; GPT-5 produced 110 and 25 respectively (Table2). Candidate screening asks that "no negative example can be proven acceptable" (§3.2). Original experiment, August 2026. ^f2

## Views

- Yang and colleagues argue specification quality and proving capability must be disentangled: "Failure to discharge some test obligations is treated as inconclusive" (§3.2). Their reasoning is the asymmetry between a checked proof and failed search. ^v1

## Summary

Coins instantiates specifications on trusted positive tests and mutated negatives. The compilation-to-candidate gap is not a semantic-error frequency: valid specifications may defeat the proof search. Failure to prove negative acceptance does not prove rejection. Appendix J supplies an actual compiling but too-restrictive longest-string specification.

## Key numbers

Table2: 46/164 and 25/164 pass the candidate screen, not full semantic equivalence.

## Methods and limits

Short coding tasks with descriptions/reference code; bounded tests, model-assisted proof search and negative judging. No stakeholder elicitation, integration or maintenance-time measurement.
