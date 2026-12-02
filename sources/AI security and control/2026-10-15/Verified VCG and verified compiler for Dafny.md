---
type: source
kind: "paper"
title: "Verified VCG and Verified Compiler for Dafny"
author: ["Nezamabadi, Daniel","Myreen, Magnus O.","Tan, Yong Kiam"]
issued: "2026-01-08"
publisher: "Proceedings of the 15th ACM SIGPLAN International Conference on Certified Programs and Proofs"
link: "https://doi.org/10.1145/3779031.3779092"
doi: "10.1145/3779031.3779092"
arxiv: "2512.05262"
license: "CC BY 4.0"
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

# Verified VCG and Verified Compiler for Dafny

## Provenance
Published [Chalmers-hosted PDF](https://research.chalmers.se/publication/550353/file/550353_Fulltext.pdf) read, especially §§1–2,4–7; DOI checked. Preprint arXiv2512.05262 is the same work. The repository cover and ACM download cover precede printed p.171.

## Who is behind it
Researchers at ETH Zurich, Chalmers/University of Gothenburg, and A*STAR/NTU. Authors evaluate their own HOL4 mechanization; expertise in CakeML and verified compilation.

## Facts
- The supported Dafny subset includes "mutually recursive method calls, while loops, and arrays" (§1, pp.171–172). They formalize its semantics, prove the VCG sound and compile into CakeML. Original implementation, January 2026. ^f1
- The demonstrated pipeline begins with an "(untrusted) Dafny frontend" (§5, p.182), which emits an S-expression parsed in HOL4. Original workflow, January 2026. ^f2
- They prove the combined CakeML functional result for McCarthy91 and discharge the VC for Swap; Find and SumToN's VCs were not proved (§5, pp.182–183: "manual approach does not scale well"). Original evaluation, January 2026. ^f3
- SMT connection and broader language support remain future work (§7, p.184: "implement and verify a connection to SMT"). Original scope statement, January 2026. ^f4

## Views
- Nezamabadi et al. argue foundational end-to-end verification is feasible for verification-aware languages, while feature support and automation are needed before replacing the normal Dafny toolchain (§7). No confidence probability. ^v1

## Summary
The usual Dafny workflow trusts both an encoding pipeline into Boogie/SMT and compilation into a mainstream language. This paper implements a smaller alternative within HOL4. A shared executable semantics underlies both the VCG and compiler, so proofs about supported input programs can be transported to CakeML functions without trusting the normal Dafny compiler.

The demonstration is substantially narrower than all of Dafny. The source parser remains outside the foundational chain: the theorem concerns the parsed S-expression representation. For McCarthy91, they explicitly compose VC validity, VCG soundness and compiler correctness to obtain the corresponding CakeML result. CakeML offers a separately verified route to machine code; the displayed example theorem is at CakeML semantics. This does not demonstrate certification of an arbitrary existing deployed Dafny binary.

A user could in principle use such a verified translation to distrust AI-authored annotations, but this paper is a toolchain construction, not a study of malicious AI contributors. It also leaves substantial manual proof effort at the VC stage.

## Key numbers
- Four named illustrative methods: McCarthy91, Swap, Find, SumToN; only the first two have discharged VCs (§5).
- Published pp.171–186; no comparative failure rate or production-adoption count.

## Methods and limits
HOL4 mechanization of a subset; selected examples rather than an industrial corpus. The untrusted frontend, adequacy of language/specification semantics, CakeML integration assumptions, runtime environment and final deployment matching require separate attention. Neither this paper nor an SMT certificate for the normal Dafny path automatically closes those gaps.
