---
type: source
kind: paper
title: "The Trusted Computing Base of the CompCert Verified Compiler"
author: ["Monniaux, David", "Boulmé, Sylvain"]
issued: 2022
publisher: "Lecture Notes in Computer Science"
link: "https://doi.org/10.1007/978-3-030-99336-8_8"
doi: "10.1007/978-3-030-99336-8_8"
arxiv: "2201.10280"
accessed: 2026-10-12
license: "CC BY 4.0 (published chapter, per bib)"
tier: 1
areas: ["AI security and control"]
topics: ["Formal verification effort and specification intent","Failures at formal verification boundaries","Formal verification of AI infrastructure"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Trusted Computing Base of the CompCert Verified Compiler

**Provenance.** Read [arXiv v2](https://arxiv.org/html/2201.10280v2), §§4–5,7; conference/preprint are one work. October 2022 erratum corrects footnote37. The full text reproduces the arXiv v2 erratum version (29 pages), not the Springer typeset chapter (LNCS pp. 204–233, CC BY 4.0), whose PDF could not be retrieved because Springer returned a bot-check page. On 2026-10-12 the full-text pass checked f1–f3 and v1 against the arXiv v2 PDF; quotes and section locations match. Full text: The Trusted Computing Base of the CompCert Verified Compiler - Full text.

**Who is behind it.** VERIMAG researchers familiar with CompCert and its forks; technical audit with linked code changes, not independent random sampling.

## Facts

- CompCert had "several specification bugs" concerning clobbered registers on multiple architectures (§5.2). Original code-history analysis, 2022. Authors consider these faults latent under the then-current code generator. ^f1
- A described leaf-function optimization could yield incorrect code while "all proofs would go through" (§5.2). Original conditional counterexample, 2022; not a demonstrated deployed miscompilation. ^f2
- "Two bugs were found in the front-end elaboration rules" (§7). Original historical audit, 2022; those rules were outside the verified core. ^f3

## Views

- Monniaux and Boulmé prioritize validating assembly/ABI specifications against actual platforms (§7), based on where observed defects clustered; qualitative recommendation. ^v1

## Summary

A proof may be sound relative to semantics that inaccurately describe hardware or surrounding code. The audit locates defects outside verified transformations. Maintenance must synchronize pseudo-instruction semantics with their OCaml expansion.

## Key numbers

Two front-end faults; no exhaustive denominator for specification defects.

## Methods and limits

Official compiler plus KVX/SSA forks; selected historical defects and hypothetical changes. No user-intent frequency or labor accounting.

## 2026-10-15 — codex-1 — gpt-6 (Codex) — manifested back-end failures

**Provenance.** Re-read the primary [arXiv v2 text](https://arxiv.org/html/2201.10280v2), §§5.1–5.2,7, via fetch-source. These additions distinguish observed wrong executable output from the latent clobber-specification examples above.

### Facts
- Assembly printing could emit well-formed but wrong instructions: fused-multiply-add operands in the wrong order and, in the KVX fork, NAND printed as AND (§5.1: "arguments in the wrong order"). Original historical audit, 2022. ^f-c1-20261015-1
- A single memory-copy-builtin register-aliasing defect affected ARM, AArch64, PowerPC and RISC-V and survived compilation, assembly and linking (§5.2: "incorrect code being emitted"). Original code-history account, 2022; four architectures are not four independent bugs. ^f-c1-20261015-2

### Views and limits
- Monniaux and Boulmé's conclusion, "None of the problems found were in the verified parts of CompCert" (§7), supports examining semantic specifications, printing and expansion. This is a selected history, not an exhaustive bug census or measured failure rate. The 2011 Csmith observations at [[Finding and understanding bugs in C compilers]] must not be added to later examples without deduplicating defects and versions. ^v-c1-20261015-1
