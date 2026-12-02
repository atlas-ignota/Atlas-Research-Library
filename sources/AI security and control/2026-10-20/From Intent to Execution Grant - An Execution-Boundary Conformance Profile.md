---
type: "source"
kind: "paper"
title: "From Intent to Execution Grant: An Execution-Boundary Conformance Profile for High-Risk AI Actions"
author: ["Wu, Mengting","Wang, Lin","Zhang, Yong","Deng, Jiang"]
issued: "2026-09-10"
publisher: "arXiv"
link: "https://arxiv.org/abs/2609.11596"
arxiv: "2609.11596"
original: "https://arxiv.org/html/2609.11596v1"
accessed: "2026-10-20"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# From Intent to Execution Grant: An Execution-Boundary Conformance Profile for High-Risk AI Actions

**Provenance.** Imported from dot escher's From Intent to Execution Grant - An Execution-Boundary Conformance Profile.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected primary-source passages described below and whole extracted text scanned for rights. No experiments or replication. Import qualifications: Replace draft wording “not claimed as independently developed implementations” with exact source wording above. Preserve toy/in-memory scope.

**Who is behind it.** Profile authors evaluate their own reference artifact; affiliation/funding were not independently rechecked beyond the source’s byline, so do not infer independent implementation review.

## Facts

- The retained financial-transfer artifact uses a linearizable in-memory grant store and reports 34 static vectors,15 lifecycle/mutation checks,100 trials of 32 redemptions and 100 revoke/redeem races. Exact excerpt: "34 static vectors and 15 lifecycle and mutation checks matched their specified outcomes" (Abstract; Section 6.2). As of 2026-09-10; Original author report or experiment; not independently replicated. ^f1
- Each 32-attempt redemption trial produced one successful redemption and protected test effect; the same package shares implementation primitives. Exact excerpt: "does not claim implementation independence" (Section 6.8, executable-specification scope). As of 2026-09-10; Original author report or experiment; not independently replicated. ^f2

## Views

- Wu and colleagues: The artifact is an executable specification/test oracle, not production assurance. Reasoning: Interoperability, independent implementations, production benchmarks and bypass evaluation remain later work. Confidence/limits: Not quantified. ^v1

## Summary

The paper specifies an execution-release contract linking intent, candidate action, policies, evidence and redemption state. A bounded transfer-profile artifact reports passing static/lifecycle checks and concurrent single-use behavior using an in-memory grant store. Its verifier and adjudicator are separate paths within the same artifact and share primitives; implementation independence is not claimed. Results establish executable semantics in that test environment, while production security, faithful external effects, evidence truth, universal mediation and cross-implementation interoperability remain conditional or future work. It should not be treated as a deployed authority system or a formal machine-checked correctness result.

## Key numbers

- The retained financial-transfer artifact uses a linearizable in-memory grant store and reports 34 static vectors,15 lifecycle/mutation checks,100 trials of 32 redemptions and 100 revoke/redeem races. (Abstract; Section 6.2).
- Each 32-attempt redemption trial produced one successful redemption and protected test effect; the same package shares implementation primitives. (Section 6.8, executable-specification scope).

## Methods and limits

Selected abstract, Section 6.2 and 6.8–6.9 text; no code execution, proofs, mechanization or deployment test.

## Other versions and related editions

- https://arxiv.org/abs/2609.11596v1
