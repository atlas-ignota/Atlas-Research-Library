---
type: source
kind: "paper"
title: "Finding and understanding bugs in C compilers"
author: ["Yang, Xuejun","Chen, Yang","Eide, Eric","Regehr, John"]
issued: "2011-06-04"
publisher: "Proceedings of the 32nd ACM SIGPLAN Conference on Programming Language Design and Implementation"
link: "https://doi.org/10.1145/1993498.1993532"
doi: "10.1145/1993498.1993532"
tier: 1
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

# Finding and understanding bugs in C compilers

## Provenance
Primary author PDF, §3.1, p.6, read through fetch-source; found by following the HACMS/Csmith lead. DOI metadata verified. This edition says "Not for redistribution." (p.1); no full-text copy made.

## Who is behind it
Utah compiler-testing researchers reporting their own Csmith campaign; feedback and fixes from compiler developers.

## Facts
- CompCert 1.6's signed-comparison miscompilation and "five others like it" occurred in the unverified front end (§3.1, p.6). Original experiment, early 2011: six silent wrong-code defects. ^f1
- Two PowerPC immediate-width defects produced assembly rejected by the assembler; the model omitted the 16-bit displacement restriction (§3.1, p.6: "16-bit displacement field"). Original experiment, 2011. ^f2
- The updated development version resisted "about six CPU-years" of wrong-code testing; additional crashes were unquantified (§3.1, p.6). Original experiment, early 2011. ^f3

## Views
- Yang and colleagues interpret the absence of discovered middle-end defects as evidence for verified optimizations (§3.1); qualitative, not a universal correctness claim. ^v1

## Summary
Failures motivated extending verification to integer promotions and casts. The famous positive result concerns a later version than the failures.

## Key numbers
- Six front-end defects; two assembler-rejected defects; uncounted crashes (§3.1).

## Methods and limits
Random differential testing. The million-program GCC/LLVM experiment (§3.2) is not a CompCert denominator.
