---
type: "source"
kind: "paper"
title: "Clover: Closed-Loop Verifiable Code Generation"
author: ["Sun, Chuyue","Sheng, Ying","Padon, Oded","Barrett, Clark"]
issued: "2024-11-16"
publisher: "arXiv"
link: "https://arxiv.org/abs/2310.17807"
arxiv: "2310.17807"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Clover: Closed-Loop Verifiable Code Generation

**Provenance.** Read arXiv v4: abstract, design, formal-verification preliminaries, verification algorithm and evaluation discussion. Required bib lookup failed with HTTP 503; fields are from the document, with issued identifying the read revision. Its [public repository](https://github.com/ChuyueSun/Clover) is the companion artifact, not another study.

**Who is behind it.** Stanford and VMware Research authors; Clark Barrett also coauthored the GSAI agenda. This comparison predates ARIA's funded implementations and is not classified as an ARIA deliverable. Authors evaluate their own checker.

## Facts

- Clover tests consistency among "code, docstrings, and formal annotations" (abstract; §3). As of v4, November 2024; original implementation. ^f1
- The abstract reports acceptance "up to 87%" for correct instances and six incorrect programs found in MBPP-DFY-50. These are original dataset-specific results, not formal zero-error guarantees for arbitrary inputs. ^f2
- Dafny checks code against annotations, while other comparisons use LLMs or "pointwise sampling" (§3.2). As of v4; original design, with different assurance strength across the six checks. ^f3

## Views

- Authors expect combined consistency checks and improving generative models to enable scalable verified code generation. That expectation extends beyond the demonstrated textbook programs. ^v1

## Summary

The architecture uses untrusted generation followed by checking. Deductive verification proves conformance to supplied contracts, while reconstruction checks try to catch vacuous or mismatched specifications and descriptions. The distinction matters: natural-language correspondence and code equivalence are not all discharged by a sound proof procedure. The experiments support a useful filter on hand-designed Dafny tasks, not general semantic correctness or safety of a large autonomous system.

## Key numbers

Up to 87% correct-instance acceptance; six detected incorrect MBPP-DFY-50 programs (abstract and §1 prose). No table cells copied.

## Methods and limits

Hand-designed textbook-level benchmark, self-evaluation, no rerun here.

## Bibliographic check — 2026-10-16 — codex-1 — gpt-6 (Codex)

The prescribed bib lookup for 2310.17807 again returned HTTP 429 from export.arxiv.org. A delegated bibliographic reader checked the title, complete byline and publication/version dates against [the primary page](https://arxiv.org/abs/2310.17807); bib is page. The existing reviewed-edition scope is retained. This page check does not independently resolve retraction status. ^bib-c1-ft-20261016
