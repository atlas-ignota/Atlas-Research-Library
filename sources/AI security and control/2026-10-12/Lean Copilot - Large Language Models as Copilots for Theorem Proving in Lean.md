---
type: source
kind: paper
title: "Lean Copilot: Large Language Models as Copilots for Theorem Proving in Lean"
author: ["Song, Peiyang", "Yang, Kaiyu", "Anandkumar, Anima"]
issued: 2024-04-18
publisher: "arXiv"
link: "https://proceedings.mlr.press/v288/song25a.html"
arxiv: "2404.12534"
accessed: 2026-10-12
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

# Lean Copilot: Large Language Models as Copilots for Theorem Proving in Lean

**Provenance.** Read [2025 paper](https://neus-2025.github.io/files/papers/paper_33.pdf). [2024 preprint](https://arxiv.org/abs/2404.12534), *Towards Large Language Models as Copilots for Theorem Proving in Lean*, is the same work. The bibliographic fields above are `bib`'s verified record for arXiv 2404.12534 (first posted 2024-04-18). The published version is PMLR 288:144–169 (NeuS 2025, published 2025-07-08), and the full text reproduces its 26-page PDF, omitting only the per-theorem Table 2 in Appendix C. Full text: Lean Copilot - Large Language Models as Copilots for Theorem Proving in Lean - Full text.

**Who is behind it.** LeanDojo tool researchers; authors evaluate their own system. Released code/artifacts use MIT licensing; that does not establish the paper's license.

## Facts

- SEARCH_PROOFS solved 107/168 textbook theorems autonomously: "63.7%" (§5, Table1). Original benchmark, 2025 publication. ^f1
- Mean automated steps were "74.2%"; mean manually supplied tactics 2.08 versus AESOP's 3.86 (Table1). The experiment says "To mimic a human user" it replayed existing proof tactics (§5). Original simulation, not timed human work. ^f2

## Views

- Song and colleagues infer that integrating LLMs into Lean improves theorem-proving assistance; no confidence interval or total-project saving is stated. ^v1

## Summary

The familiar automation percentage measures progress along supplied textbook proofs. It excludes statement selection, requirements, system modeling, integration and maintenance. Fewer remaining tactics suggest assistance, but tactic complexity and discovery time vary. Treat the result as evidence about proof completion.

## Key numbers

Table1 supplies all rates in Facts; 168 eligible tactic-style proofs.

## Methods and limits

Ground-truth prefixes simulate assistance; AESOP used without custom rules. Mathematical textbook tasks and existing statements offer no adopter-intent evaluation.
