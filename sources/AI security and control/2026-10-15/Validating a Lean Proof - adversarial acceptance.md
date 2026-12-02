---
type: source
kind: webpage
title: "Validating a Lean Proof"
author: ["Lean FRO"]
publisher: "The Lean Language Reference"
link: "https://lean-lang.org/doc/reference/latest/ValidatingProofs/"
license: "Apache-2.0"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Validating a Lean Proof

## Provenance
Official living manual, read through fetch-source, including the axiom, rechecking, gold-standard and native-evaluation sections. Also checked the official [Lean 4.35.0 release notes, October 12](https://lean-lang.org/doc/reference/latest/releases/v4.35.0/) to distinguish shipped tooling from earlier plans.

## Who is behind it
Lean’s developers explain their own guarantees and limitations. Primary design documentation, with a maintainer interest in usability and trust.

## Facts
- The malicious-input category includes "un-reviewed AI-generated proofs" (introduction). Blue ticks concern the elaborated statement under current notation, instances and imports, not its intended meaning. Original documentation, accessed 2026-10-15. ^f1
- Axiom listing traverses dependencies: "set of axioms" (Printing Axioms). sorryAx exposes incomplete dependencies; per-computation native axioms expose native evaluation. Original documentation, accessed 2026-10-15. ^f2
- lean4checker replays declarations, but ".olean files are structurally correct" (Re-Checking Proofs). --fresh includes dependencies rather than trusting selected modules. Original documentation, accessed 2026-10-15. ^f3
- Comparator compares with a separately trusted challenge and validates export before isolated kernel replay. Residual assumptions include "all of the used checkers" (Remaining Issues). Original documentation, accessed 2026-10-15. ^f4
- Lean 4.35.0 ships lake check and lake comparator; --paranoid runs the bundled checker variants and requires all to pass. Builds/exports use Linux bubblewrap and separate-process replay: "only available on Linux" (release notes, Checking Projects). Original release record, as of 2026-10-12. ^f5
- Native evaluation adds compiler/library trust. Since 4.29 it introduces "one dedicated axiom"; Lean.trustCompiler was removed in 4.35 (On Lean.trustCompiler). Original documentation, accessed 2026-10-15. ^f6

## Views
- Lean’s developers recommend comparator plus external checkers for seriously malicious proofs and scrutiny of the statement’s definitions, notation and type classes (Gold Standard; Remaining Issues). No quantitative confidence given. ^v1

## Summary
The manual separates successful proof elaboration, dependency auditing, replay of stored proof terms, and checking hostile contributions. Each strengthens a different boundary. Native computation can be a deliberate larger trust base rather than a kernel bug; acceptance must explicitly decide which axioms are allowed.

In the October release, lake check checks exported projects against standard axioms. lake comparator additionally binds selected declarations to a trusted challenge. Neither proves that the challenge captures the user’s intent. Export validation and process isolation matter because arbitrary Lean metaprograms and malformed compiled artifacts are executable attack surfaces. Multiple checker labels do not guarantee independent code or runtime.

## Key numbers
- Standard axiom set: propext, Classical.choice, Quot.sound (Printing Axioms).
- Version 4.35.0, 2026-10-12: --paranoid adds leanchecker-paranoid, lean4lean, nanoda, con-leche and con-ron to the official kernel (release notes, Checking Projects).

## Methods and limits
Documentation read, commands not run. The living manual still mentions fewer comparator-supported checkers than the newer release notes. This note uses the dated release for shipped features. No complete adversarial acceptance guarantee; sandbox, export plumbing, formal semantics and shared checker bugs remain assumptions.
