---
type: source
kind: "webpage"
title: "Soundness of s2n-bignum Formal Verification"
author: ["s2n-bignum maintainers"]
publisher: "AWS s2n-bignum official repository"
link: "https://github.com/awslabs/s2n-bignum/blob/d0abf677e4735f72a700c58a5f8adddb191ae40e/SOUNDNESS.md"
tier: 2
bib: "page"
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; serving variant not exposed)"
retracted: false
status: unreviewed
standing: noncanonical
---

# Soundness of s2n-bignum Formal Verification

## Provenance
Full raw SOUNDNESS.md read at pin d0abf677e4735f72a700c58a5f8adddb191ae40e; last file-changing commit September 19, 2026 per GitHub API. The document has no displayed issue date, so none is assigned.

## Who is behind it
AWS cryptographic verification maintainers explaining their own project's trust assumptions. High authority on intended workflow; deployment guarantees and historical bug claims are self-reports.

## Facts
- Proved byte sequences are compared with actual built object files: "compiler/assembler correctness is not a direct assumption" (introduction; GapB). Original workflow statement, accessed 2026-10-15. ^f1
- Downstream projects reassembling imported assembly lack a systematic object-byte match: "there is currently no systematic check" (GapB). Rerunning proofs would check this, but is not asserted to be routine. Original limitation, accessed 2026-10-15. ^f2
- CI compares formal instruction decoding/semantics with an independent execution backend, with randomized register/memory cases (B1: "co-simulation testing"). Original implementation description, accessed 2026-10-15. ^f3
- Signature tooling compares C headers with specifications, but the mlkem-native C/assembly contract bridge is manual (D2–D3: "no end-to-end machine-checked proof"). Original integration limitation, accessed 2026-10-15. ^f4
- Since late2025, the document reports functional, constant-time and memory-safety proof coverage for AWS-LC-used routines; its explicit variable-time ML-KEM routine lacks the combined safety proof (A3–A4). Exact exception name: "mlkem_rej_uniform_VARIABLE_TIME". Original current scope statement, accessed 2026-10-15. ^f5

## Views
- The maintainers recommend simple mathematical specifications, conformance vectors, empirical timing/memory tests, and model co-simulation as complementary assurance. Some independent-checker and C-contract measures are marked future work. ^v1
- Library inference: the C1 assumption that proof engineers are nonadversarial requires reconsideration before applying the same process to malicious or reward-hacking AI contributors. This document does not evaluate that scenario. ^v2

## Summary
s2n-bignum verifies instruction bytes rather than relying on a C compiler to preserve source-level properties. Checking those bytes against build outputs removes a major compiler/assembler assumption for the verified build. Model tests independently exercise whether the instruction decoder and semantics agree with an execution backend.

The document does not claim a complete deployment theorem. Reassembly downstream can disconnect deployed objects from proved bytes, while C callers may violate aliasing, input-range and memory preconditions. Header/signature tools and function-level tests check portions of that boundary; the bridge to C contracts is still manual. The formal machine also omits speculative execution and other hardware behavior.

The date matters. Older descriptions that functional correctness alone does not prove constant-time behavior are qualified by the newer safety proofs, and functional frame conditions alone never excluded all reads or transient writes. The current document gives both the expanded safety coverage and an explicit variable-time exception.

## Key numbers
No overall failure rate or complete downstream adoption count. The late2025 date marks added safety-proof infrastructure (A3–A4), not universal coverage of every library routine.

## Methods and limits
Maintainer documentation, pinned version; proof/test pipeline not run here. Co-simulation is bounded, independent checkers are options rather than established mandatory gates, and deployment matching requires specific build evidence.
