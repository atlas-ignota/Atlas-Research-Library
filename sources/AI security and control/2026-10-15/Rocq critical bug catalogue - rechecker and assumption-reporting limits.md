---
type: source
kind: webpage
title: "Compilation of critical bugs in stable releases of Coq"
author: ["Rocq development team"]
publisher: "Rocq official repository"
link: "https://github.com/rocq-prover/rocq/blob/master/dev/doc/critical-bugs.md"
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

# Compilation of critical bugs in stable releases of Coq

## Provenance
Official living catalogue read at [raw source](https://raw.githubusercontent.com/rocq-prover/rocq/master/dev/doc/critical-bugs.md); checked the original [#12155](https://github.com/rocq-prover/rocq/issues/12155) reproduction.

## Who is behind it
Maintainers compile their own failures; useful disclosure, not an exhaustive or comparable incident-rate series.

## Facts
- Catalogue #12155/#16646 retain hidden unsafe-universe flags; "coqchk rejects the produced file" (Non fixed bugs). Original maintenance record, accessed 2026-10-15. ^f1
- Gross’s #12155 proof of False reports "Closed under the global context", but coqchk rejects it (April 22, 2020 comments). Original reproduction read, not rerun. ^f2
- Name-aliasing #7609 affected kernel and checker through 9.2.0; exploit requires "a plugin or hand crafted .vo file" (Module system). Original record, accessed 2026-10-15. ^f3
- Primitive-declaration checking remains incomplete, with an exploit "not fully worked out" (#12439). Original record, accessed 2026-10-15. ^f4

## Views
- Catalogue risk labels sometimes assume honest compiler output; those labels do not establish safety against malicious artifact suppliers (Library inference). ^v1

## Summary
Assumption reports missed disabled checks that rechecking caught. Other defects affected both checking paths.

## Key numbers
- #12155 listed from 8.6 onward; #12439 from 8.10 onward.

## Methods and limits
Version-labelled maintainer history; no local rerun. “Unfixed” is the catalogue snapshot, not every downstream branch.
