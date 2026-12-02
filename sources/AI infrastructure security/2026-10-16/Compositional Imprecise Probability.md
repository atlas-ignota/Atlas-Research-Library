---
type: "source"
kind: "paper"
title: "Compositional Imprecise Probability: A Solution from Graded Monads and Markov Categories"
author: ["Liell-Cock, Jack","Staton, Sam"]
issued: "2025-01-07"
publisher: "Proceedings of the ACM on Programming Languages"
link: "http://dx.doi.org/10.1145/3704890"
doi: "10.1145/3704890"
arxiv: "2405.09391"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Safeguarded AI programme outputs and evaluation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Compositional Imprecise Probability: A Solution from Graded Monads and Markov Categories

**Provenance.** Read the published POPL paper from Staton's Oxford page: overview, desiderata, main-result statements, discussion and acknowledgement. DOI bib lookup verified the title, authors and publication fields. arXiv:2405.09391 is its preprint, not a separate source.

**Who is behind it.** Oxford semantics researchers. Support includes Clarendon, ERC, AFOSR and "the ARIA programme on Safeguarded AI" (Acknowledgements). Programme funding is explicit; priority work and workshops also predate the final award roster.

## Facts

- The paper supplies "a new fully compositional account" of imprecise probability using named nondeterministic choices and graded monads (abstract). As of January 2025; original semantic construction. ^f1
- Its illustrative language excludes "first-class functions or recursion" (§1.1, p.54:2); improved uncertainty bounds and maximality are Theorems 5.6 and 6.2. As of January 2025; original restricted mathematical results. ^f2

## Views

- The authors argue that naming uncertain choices preserves compositional structure while giving tighter bounds than the older convex-powerset treatment (§§1.3,5). ^v1

## Summary

This supplies mathematical machinery needed to combine probability and nondeterminism in auditable models. It is published theory, not a deployed world model or a verified AI controller. Its small language and formal comparison isolate a representation problem; they do not establish that modelling full operational environments becomes tractable. The funding acknowledgement supports attributing the research to the programme, rather than attributing every later use of the theory to ARIA.

## Key numbers

No empirical scalability result reported in the read sections.

## Methods and limits

Read result statements and conceptual examples; mathematical proofs not independently rederived.
