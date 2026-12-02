---
type: source
kind: webpage
title: "Vector.scanrM @[implemented_by] scanrMFast is incorrect (off-by-one); native_decide disagrees with the kernel"
author: ["gersh"]
issued: 2026-07-22
publisher: "Batteries official issue tracker"
link: "https://github.com/leanprover-community/batteries/issues/1924"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Vector.scanrM @[implemented_by] scanrMFast is incorrect (off-by-one); native_decide disagrees with the kernel

## Provenance
Original issue, proof of False and [fix PR1925](https://github.com/leanprover-community/batteries/pull/1925) read.

## Who is behind it
Contributor gersh reports/fixes the library defect; maintainers merge. No independent local reproduction or AI authorship claim established.

## Facts
- Compiled scanr used the previous accumulator, yielding [5,3,0,0] where kernel reduction gave [6,5,3,0] (Quick demonstration; Root cause). Exact diagnosis: "it should write" next instead of cur. Original report, 2026-07-22. ^f1
- Combining the differing equalities yielded False, with "no sorryAx" but native-evaluation axioms (Soundness reproduction). This is failure of the trusted compiled replacement, rather than an ordinary kernel inference. Original reproduction, 2026-07-22. ^f2
- The issue closed July 25 through PR1925, titled "fix: correct Vector.scanrM fast path". Original maintenance record, accessed 2026-10-15. ^f3

## Views
- Reporter suggests missing Vector-specific guards explain non-detection; explicitly a hypothesis (Notes). ^v1

## Summary
An actual library optimization invalidated native-decision proofs while ordinary reduction retained the reference semantics.

## Key numbers
- Reported Batteries commit 77d3cc5; Lean 4.32.0-rc1 (Version).

## Methods and limits
Script read, not rerun. Issue prints older native-axiom names; do not generalize those names to current Lean.
