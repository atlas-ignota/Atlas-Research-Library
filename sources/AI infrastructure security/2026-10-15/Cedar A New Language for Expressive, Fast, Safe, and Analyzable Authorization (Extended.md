---
type: "source"
kind: "paper"
title: "Cedar: A New Language for Expressive, Fast, Safe, and Analyzable Authorization (Extended Version)"
author: ["Cutler, Joseph W.","Disselkoen, Craig","Eline, Aaron","He, Shaobo","Headley, Kyle","Hicks, Michael","Hietala, Kesha","Ioannidis, Eleftherios","Kastner, John","Mamat, Anwar","McAdams, Darin","McCutchen, Matt","Rungta, Neha","Torlak, Emina","Wells, Andrew"]
issued: "2024-03-07"
publisher: "arXiv"
link: "http://arxiv.org/abs/2403.04651"
doi: "10.48550/arXiv.2403.04651"
arxiv: "2403.04651"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Formal verification of cloud isolation and control components"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cedar: A New Language for Expressive, Fast, Safe, and Analyzable Authorization (Extended Version)

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Codex-1 lead 15046. Read [v2 HTML](https://arxiv.org/html/2403.04651v2), focusing §§2–5 and evaluation limitations; appendix implementations not audited. Metadata describes this March 8 extended preprint, not the [OOPSLA edition](https://doi.org/10.1145/3649835). Complements the held Lean blog with theorem and benchmark boundaries.

**Who is behind it.** Author byline includes predominantly AWS developers; first-author work was at AWS.. Cedar developers, predominantly AWS researchers: direct technical expertise, vendor-selected evaluation.

## Facts

- Validation soundness assumes conforming requests/stores and defined entity references. Original theorem statement; March 2024. Source text: "Validation soundness" (§3.5, Properties). source edition 2024-03-07; original documented statement; checked 2026-10-15. ^c2i-20261015-115-f1
- SMT soundness/completeness was proved on paper; Lean proofs were underway . Original proof-status disclosure; March 2024. Source text: "on paper" (§4.4, Soundness and completeness). source edition 2024-03-07; original documented statement; checked 2026-10-15. ^c2i-20261015-115-f2

## Views

- Cutler et al. favor constrained expressiveness for analyzability (§1). Strong mechanism-level rationale; comparative superiority depends on encodings. ^c2i-20261015-115-v1

## Summary

The validator and symbolic equivalence analysis address different obligations. Rust/model correspondence is tested, not proved (§3.6).

## Key numbers

No independently checked quantitative outcome is established by these two passages.

## Methods and limits

Storage, parsing, initialization and HTTP costs are excluded. OpenFGA's in-memory store is unoptimized; Rego performs graph reachability inside policies (§5.2). These comparisons do not establish universal speedups.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

## Versions and access

- https://arxiv.org/abs/2403.04651v2
- https://arxiv.org/html/2403.04651v2
