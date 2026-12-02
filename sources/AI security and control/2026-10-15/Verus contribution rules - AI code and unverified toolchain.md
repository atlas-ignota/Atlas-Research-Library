---
type: source
kind: "webpage"
title: "Tips and Expectations for Contributing to Verus"
author: ["Verus contributors"]
publisher: "Verus official repository"
link: "https://github.com/verus-lang/verus/blob/main/CONTRIBUTING.md"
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

# Tips and Expectations for Contributing to Verus

## Provenance
Official CONTRIBUTING.md read in full from GitHub and raw UTF-8 download on October 15, 2026. Found by tracing practical AI-proof contribution rules beyond checker replay.

## Who is behind it
Verus maintainers set contribution expectations for their own verifier and standard library. Authoritative as policy, without a measured compliance or defect-detection rate.

## Facts
- The project says Verus is "not itself verified" and uses "testing and human review" (Expectations when making a contribution). New contributors should expect core-contributor review. Original current policy, accessed 2026-10-15. ^f1
- AI code is allowed, but "all code produced via agentic AI must be disclosed"; humans retain responsibility, and PR descriptions/discussion must be human-written (AI policy). Original current policy, accessed 2026-10-15. ^f2
- Rust-to-VIR tests can log VIR, AIR and SMTLIB; a nightly coverage script instruments the actual verifier subprocess (Running tests; Measuring test coverage). Exact suite name: "rust_verify_test". Original documentation, accessed 2026-10-15. ^f3
- Trusted external-library specifications must be compared with Rust documentation and implementation corner cases (Guidelines for vstd). The page acknowledges "assume_specification" is unchecked. Original documentation, accessed 2026-10-15. ^f4
- The publishing guidance recommends the "safe API checker" for code exposing unsafe primitives to ordinary Rust callers (Best practices). Unverified callers need not meet proof preconditions. Original documentation, accessed 2026-10-15. ^f5

## Views
- Verus maintainers recommend small readable trusted specifications, inspection of implementation details, executable-only vstd builds and explicit disclosure of proof limitations. These are engineering safeguards; no numeric assurance claim. ^v1

## Summary
Verus accepts AI assistance under ordinary maintainer accountability. Its documented response to the unverified verifier is testing, code review and intermediate-representation inspection, rather than an independently checked certificate connecting arbitrary Rust source to every SMT obligation.

The policy addresses adjacent semantic boundaries too. Trusted standard-library specifications are assumptions, so reviewers must compare them with documentation and actual implementations. Verified abstractions exported to ordinary Rust require additional care: their clients may bypass the preconditions that Verus would enforce inside verified code. The safe-API checker is intended to detect that exposure. A standalone executable-only build checks a further correspondence issue introduced by ghost-code erasure.

These practices are more concrete than a generic promise to check AI proofs. They remain documented expectations rather than proof of enforcement on every patch. Neither logged SMT nor test coverage establishes correctness of the entire encoding. The already-held [[Verus spec_fn parameter type erasure - false proof issue 3010]] provides an observed failure in that boundary.

## Key numbers
No false-acceptance rate, coverage percentage or enforced AI-patch census is provided.

## Methods and limits
Read maintained instructions; tests and verifier were not executed. No claim that every AI-generated proof or downstream executable receives all recommended checks.
