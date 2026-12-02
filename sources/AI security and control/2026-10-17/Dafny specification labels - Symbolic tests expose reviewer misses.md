---
type: "source"
kind: "paper"
title: "Evaluating LLM-driven User-Intent Formalization for Verification-Aware Languages"
author: ["Lahiri, Shuvendu K."]
issued: "2024-06-14"
publisher: "arXiv"
doi: "10.34727/2024/isbn.978-3-85448-065-5_19"
arxiv: "2406.09757"
link: "http://arxiv.org/abs/2406.09757"
license: "CC BY 4.0"
tier: 1
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Evaluating LLM-driven User-Intent Formalization for Verification-Aware Languages

## Provenance
Found by following user-intent formalization references from Dafny work. Read the helper's arXiv v2/FMCAD 2024 PDF, especially §§I-B–II-C (pp. 2–5). Bibliography helper verified title, author and proceedings DOI. v1/v2 and the [proceedings-hosted copy](https://repositum.tuwien.at/bitstream/20.500.12708/200786/1/Lahiri%20Shuvendu%20K%20-%202024%20-%20Evaluating%20LLM-driven%20User-Intent%20Formalization%20for...pdf) are versions of this work. The earlier generated artifacts are from Misu et al., not generated anew in this evaluation.

## Who is behind it
Shuvendu Lahiri is a Microsoft Research verification researcher. He evaluates a symbolic-testing prototype against an external Dafny dataset. This is an author-run method demonstration, not a blinded trial of independent reviewers or a productivity trial.

## Facts
- The prototype had analyzed "64 of the specifications" out of 153 available at the time (§II, p. 4), using three validation tests per task and up to five output mutants per test (§II-A). Original 2024 partial-corpus evaluation; the analyzed subset excludes cases the prototype could not handle. ^f1
- Misu et al. had "perform manual review" and labeled generated contracts WRONG_SPEC, WEAK_SPEC or STRONG_SPEC (§I-B, p. 2). This source repeats the original [Dafny synthesis artifact](https://github.com/Mondego/dafny-synthesis/tree/a57ce24), rather than reporting a new human-review experiment. As of the a57ce24 snapshot used in 2024. ^f2
- Lahiri found "at least 2 more cases" beyond SharedElements where a STRONG_SPEC label concealed a weaker-than-precise contract (§II-B, p. 4). maxAbsDiff supplied an upper bound rather than the maximum; removeElements lacked the converse needed for exact set difference. Original 2024 audit findings, not a representative reviewer miss rate. ^f3
- For task 234, the dataset "copied the value 25 instead of 125" for the cube of five (§II-B, p. 4). The same section identifies test-translation problems in tasks 240/445 and says some were subsequently fixed. Original 2024 audit of the external dataset; incorrect tests must not be counted as specification errors. ^f4
- The implementation uses verification failure as evidence against a mutant even though a verification failure is usually an "unknown outcome" (§I-C/II, pp. 3–4). Original 2024 methodological qualification; Dafny's inability to prove is not a sound disproof oracle. ^f5

## Views
- Lahiri advocates testing specifications symbolically against trusted input/output examples and mutated outputs, arguing this provides more objective correctness/completeness evidence than a coarse manual label (§§I-C,II-B). He describes the results as preliminary and notes parsing, recursive unfolding and quantifier-instantiation limits (§II-C). ^v1

## Summary
This paper directly inspects the reliability of human labels attached to model-written Dafny contracts. In the source dataset, models generated specifications and code together; checking the implementation against its contract did not establish that the contract captured the natural-language request. Reviewers therefore labeled contracts by apparent strength and correctness. Lahiri then applied a different check: prove that each contract permits the reference input/output examples, and test whether it excludes altered outputs.

Most analyzed labels agreed with the proposed metric, but concrete counterexamples exposed specifications labeled strong that still admitted wrong outputs. The shared-elements example allowed a proper subset; the maximum-difference example admitted an arbitrary larger bound; the removal example failed to require every remaining element. These are evidence that review can miss one-sided conditions, not a quantified error rate for expert review in maintained projects. The same audit found copied-test mistakes, demonstrating that even the testing oracle requires validation.

Coverage is limited to 64 of 153 artifacts, selected by what the prototype could analyze. The completeness heuristic treats a failed proof of a mutant as if it excluded that mutant, while explicitly acknowledging proof incompleteness. The work supplies useful examples and a proposed metric, without reviewer time, reviewer expertise/assignment details sufficient for a controlled sensitivity study, correction-hour logs, or evidence of errors escaping a production acceptance process.

## Key numbers
- §II pp. 4–5:64/153 analyzed specifications; three tests/task and up to five output mutations/test (f1).
- §II-B p. 4: SharedElements plus at least two further over-strong manual labels (f3); not an exhaustively adjudicated denominator of missed defects.

## Methods and limits
Retrospective partial-corpus audit against tests/mutations; no assigned AI/no-AI human treatment or blinded reviewer comparison. Reference dataset [Towards AI-Assisted Synthesis of Verified Dafny Methods](https://github.com/Mondego/dafny-synthesis) is the original artifact lineage; its human review was not independently observed here. No reproduction was executed in this run.
