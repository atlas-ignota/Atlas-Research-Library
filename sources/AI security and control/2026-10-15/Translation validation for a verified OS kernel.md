---
type: source
kind: "paper"
title: "Translation validation for a verified OS kernel"
author: ["Sewell, Thomas Arthur Leck","Myreen, Magnus O.","Klein, Gerwin"]
issued: "2013-06-16"
publisher: "Proceedings of the 34th ACM SIGPLAN Conference on Programming Language Design and Implementation"
link: "https://doi.org/10.1145/2491956.2462183"
doi: "10.1145/2491956.2462183"
tier: 2
bib: "verified"
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; serving variant not exposed)"
retracted: false
status: unreviewed
standing: noncanonical
---

# Translation validation for a verified OS kernel

## Provenance
Primary [seL4 PDF](https://sel4.systems/Research/pdfs/translation-validation-verified-os-kernel.pdf), §§1,3.3,4, read. DOI verified. P.1 restricts republication: "requires prior specific permission and/or a fee." No redistributed full text.

## Who is behind it
NICTA/Cambridge seL4 and compiler-verification researchers, evaluating their own prototype.

## Facts
- Validation connects the same formal C artifact used by the kernel proof to binary semantics (§1: "precisely the same formal artefact"). Original design, 2013. ^f1
- Inlining still trusts the derived problem space: "the checker trusts that this problem space is derivable" (§3.3.1). Original limitation, 2013. ^f2
- GCC4.5.1 -O1 yielded234 successful function-pair checks, zero failures,26 aborted/excluded; -O2 yielded145 successes,18 failures,62 aborted (§4.1, Table 1). Exact category: "Aborted". Original evaluation, 2013. ^f3

## Views
- Authors propose per-build validation to reduce trust in ordinary compilers (§1). No claim of a fully foundation-checked validator. ^v1

## Summary
Binary decompilation and SMT refinement checks transport high-level correctness toward machine code.

## Key numbers
Table 1 counts checks, not defects or deployed incident rates.

## Methods and limits
ARM-specific historical toolchain; trusted graph/inlining/SMT components. Initial loading, hardware accesses and assembly assumptions persist (§4.4). Failed checks do not demonstrate miscompilation.
