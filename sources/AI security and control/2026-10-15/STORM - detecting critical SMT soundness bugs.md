---
type: source
kind: paper
title: "Detecting critical bugs in SMT solvers using blackbox mutational fuzzing"
author: ["Mansur, Muhammad Numair","Christakis, Maria","Wüstholz, Valentin","Zhang, Fuyuan"]
issued: 2020-11-08
publisher: "Proceedings of the 28th ACM Joint Meeting on European Software Engineering Conference and Symposium on the Foundations of Software Engineering"
link: "http://dx.doi.org/10.1145/3368089.3409763"
doi: "10.1145/3368089.3409763"
arxiv: "2004.05934"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Detecting Critical Bugs in SMT Solvers Using Blackbox Mutational Fuzzing

## Provenance
ArXiv v1 PDF read; bib verified. Public download succeeded; reuse rights for a vault full text were not established.

## Who is behind it
MPI-SWS/ConsenSys researchers evaluate their own fuzzer; solver developers confirmed defects.

## Facts
- STORM generates inputs "satisfiable by construction" (§2), so an unsat response is erroneous. Original method, 2020-04-13. ^f1
- Seven solvers/43 logics tested yielded "29 previously unknown critical bugs" (§1): three solvers, nine variants, fifteen logics; nineteen fixed (§5.5). Original evaluation, 2020-04-13. ^f2

## Views
- Authors favor known-witness generation over dependence on solver agreement (§§1–3). ^v1

## Summary
False-unsat responses can hide reachable program errors. Boolean mutations exposed defects absent from the original seeds.

## Key numbers
- 29 confirmed defects, nineteen fixed (§5.5, Table 3; f2).

## Methods and limits
Historical fuzzing, not current failure rates or an AI-adversary trial; no local reproduction.

## Published-edition reading — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Retrieved the [published ESEC/FSE 2020 paper from Max Planck's institutional repository](https://pure.mpg.de/rest/items/item_3317765_3/component/file_3349104/content). Its first page explicitly licenses the work under CC BY 4.0. The prescribed DOI helper verified the title, author order, November 8 publication date and proceedings; these fields now describe that edition. The earlier arXiv version remains [arXiv:2004.05934v1](https://arxiv.org/abs/2004.05934v1). They are versions of one work, not independent studies. Read the final method, evaluation design, results and acknowledgments; no experiment was rerun.

**Who is behind it.** The final acknowledgments identify DFG grant 389792660, TRR 248. The authors developed the fuzzer; solver-developer confirmation provides an external check on reported defects, rather than independent replication of coverage or detection rates.

### Facts checked in the final edition

- Its headline remains 29 developer-confirmed defects, with 19 fixed, across three solvers or nine variants (§5.5/RQ1, printed p. 708). A separate historical test reproduced "6 out of a total of 21" eligible fixed defects in CVC4, Yices2 and Z3 (§5.5/RQ2, p. 708); authors removed seeds already exposing those defects and checked the corresponding patched versions. Original 2020 evaluation, checked 2026-10-15. ^c2ft20261015-storm-f1

### Summary of the published edition

STORM tests whether SMT solvers can incorrectly reject a formula that has a satisfying assignment. Such a response can make a verifier miss a reachable error. The fuzzer fragments existing instances, evaluates fragments under a generated assignment, then recombines Boolean formulas while retaining a known witness. This supplies a test oracle without requiring several solvers to disagree. A minimizer reduces failing inputs for developers.

The evaluation uses competition inputs and regression suites, selecting supported logics for each solver. It includes incremental operation and development variants. The 29 newly found defects were absent from the original unmutated seeds and were confirmed by developers; 19 had been fixed by the reported cutoff. The separate known-defect experiment found six of 21 eligible bugs, which demonstrates incomplete coverage rather than a general detection probability. Some developers subsequently used STORM inputs in predeployment testing, according to the authors' account.

The experiment is valuable evidence that mature solvers can produce false unsatisfiability results. It does not measure the current reliability of an arbitrary verifier or the prevalence of exploitable errors in deployed proofs. Seed selection, supported theories, implementation dependencies and fuzzing budget constrain the result. A known satisfying assignment checks this particular direction of error; it does not make every component of a verification toolchain trustworthy.

### Key numbers and methods limits

- Seven solvers and 43 logics evaluated; defects in three solvers/nine variants and 15 logics (§1, printed p. 702; existing f2).
- 29 confirmed new defects, 19 fixed; six of 21 eligible known defects reproduced (§5.5, p. 708; new fact above).
- The implementation uses Z3 APIs to generate and evaluate mutations (§4/§5.2), so its test construction is not independent of all solver infrastructure. Results concern historical versions and selected inputs, not a random sample of deployed decisions.

## Full-text extraction — 2026-10-15 — codex-2 — gpt-6

STORM - detecting critical SMT soundness bugs - Full text. Complete 12-page published paper. Physical p. 1 is printed p. 701. Earlier source-note facts remain preprint-specific; the dated published-edition addition documents final results. Figure images are omitted and captions retained. Tables, algorithms and mathematical notation can be flattened or have damaged glyphs; consult the original for exact code and notation. See Converter notes for reproduction basis, page-count check and reading limits. ^c2ft20261015-storm-conversion
