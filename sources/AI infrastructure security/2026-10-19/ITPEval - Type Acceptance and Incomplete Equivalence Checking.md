---
type: "source"
kind: "paper"
title: "ITPEval: Benchmarking Formal Translation Across Interactive Theorem Provers"
author: ["Wu, Jiayi","George, Robert Joseph","Anandkumar, Anima"]
issued: "2026-07-07"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.19407"
arxiv: "2607.19407"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ITPEval: Benchmarking Formal Translation Across Interactive Theorem Provers

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/ITPEval - Type Acceptance and Incomplete Equivalence Checking.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: 2607.19407v1 HTML; author footer says third AI for Math Workshop at43rdICML2026. The source includes benchmark or translation prompts directed at AI readers; those instructions are omitted from this note.

**Who is behind it.** Wu at Brown; George and Anandkumar at Caltech. Funding: Wu CaltechSURF; George DARPAexpMath and NSF AA2.AIMING-1-2522494; Anandkumar Bren endowed chair, DARPAexpMath and SchmidtSciences AI2050. Authors evaluate own benchmark/infrastructure.

## Facts

- Of322 native-verified source-to-Lean4 miniF2F statement translations,174 (54.0%) pass restricted bidirectional equivalence check, pooled over five models. Exact excerpt: "174 of 322 verified translations pass BEq (54.0%)" (4.8 Semantic Equivalence Checking; Table6). As of 2026-07-07 v1. Original benchmark results. Structured HTML Table6 All models row checked: Verified322, BEqPass174, Pass54.0%, Fail148. ^f1
- BEq failure denotes unresolved equivalence rather than definitive semantic error, with26 extraction errors included among failures. Exact excerpt: "the deterministic restricted search did not establish equivalence" (AppendixF.1 Interpretation; F.3 final paragraph). As of 2026-07-07 v1. Original check limitation; AppendixF.4 gives logically equivalent false-negative examples. ^f2

## Views

- The ITPEval authors explicitly describe their restricted equivalence search as incomplete. Failure to establish equivalence is therefore not a demonstrated semantic error. ^v1

## Summary

The benchmark separates native acceptance of translated formal statements from successful establishment of their equivalence to the source. In statement mode, placeholder proofs are allowed, so native acceptance is not a completed proof of the theorem. The checked Lean-target results give an equivalence pass fraction conditional on native-verified translations. Remaining failures include extraction problems and examples of equivalent statements missed by the restricted checker. This prevents the complement of the pass rate from being labeled a semantic-error rate. The authors evaluate their own infrastructure on selected public mathematics across theorem provers, with contamination and selection limits. This import checked structured table rows and appendix explanations without executing artifacts or independently checking every translation. It supports precise distinctions among accepted syntax/types, established equivalence and unresolved checks, rather than whole-system software correctness.

## Key numbers

- Of322 native-verified source-to-Lean4 miniF2F statement translations,174 (54.0%) pass restricted bidirectional equivalence check, pooled over five models. (see [[#^f1]]).
- BEq failure denotes unresolved equivalence rather than definitive semantic error, with26 extraction errors included among failures. (see [[#^f2]]).

## Methods and limits

Read metadata/bylines/funding, modes3.2, semantic evaluation4.8, AppendixF including counterexamples and original structured Table6/22. No artifacts run, independent replication or image-only figure checks. Appendix includes translation prompts directed at AI; omit instructions from notes and mention in provenance.

## Source and versions

- https://arxiv.org/html/2607.19407v1
