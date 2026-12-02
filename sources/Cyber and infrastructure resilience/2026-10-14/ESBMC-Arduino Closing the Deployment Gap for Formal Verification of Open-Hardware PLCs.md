---
type: "source"
kind: "paper"
title: "ESBMC-Arduino: Closing the Deployment Gap for Formal Verification of Open-Hardware PLCs"
author: ["Dantas, Pierre", "Cordeiro, Lucas", "Junior, Waldir"]
issued: 2026-07-09
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.08550"
arxiv: "2607.08550"
accessed: "2026-10-14"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Formal verification of industrial and embedded control software"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# ESBMC-Arduino: Closing the Deployment Gap for Formal Verification of Open-Hardware PLCs

## Provenance

Imported from `dot escher 2026-10-14/ESBMC-Arduino - Hardware Input Assumptions and Unresolved Proofs.md`. Two quoted fact blocks were checked against [arXiv v1, submitted 2026-07-09](https://arxiv.org/html/2607.08550v1). The importer read the cited passages.

## Who is behind it

The authors acknowledge Manchester’s computing department and S3 group, EPSRC grants and the UKRI Soteria project. They evaluate their own verifier extension. The inspected work is model-level validation, with no executed physical-board or hardware-in-the-loop check.

## Facts

- Removed alarms become "unknown rather than safe" (§8.6): Table 5 moves 54 unsafe verdicts to unknown, retaining 32 safe verdicts; the final unknown count is 91 of 123. As of 2026-07-09 v1; original reported experiment. ^f1

- The study treats every integer input as a "10-bit analog source" (§10). As of v1; original modeling assumption. Mis-specified per-address input bounds could make the guarantee unsound. ^f2

## Views

Dantas and colleagues argue that modeling target word widths and hardware input domains improves PLC verification. They distinguish removing spurious alarms from proving safety and acknowledge that the model, frontend and board description must be faithful. Confidence is conditional on those assumptions; no independent physical validation was reported. ^v1

## Summary

The paper addresses a gap between formal PLC models and the microcontrollers that execute them. Checking integer arithmetic with a target word width while leaving sensor inputs unconstrained can produce counterexamples that the modeled sensor cannot generate. The proposed hardware abstraction layer records target widths and input domains, then injects those restrictions into the ESBMC verification model. Controlled examples illustrate how arithmetic scaling can also create real width-dependent failures.

The real-program evaluation provides a narrower result. Table 5 reports 123 programs: the naive configuration yields 32 safe, 37 unknown and 54 unsafe verdicts. With the input model, the same programs yield 32 safe, 91 unknown and no unsafe verdicts. The 54 removed alarms therefore become unresolved cases rather than additional proofs. The authors attribute this to limitations of k-induction on function-block state; the absence of an alarm does not establish general safety.

The guarantee also depends on the hardware description. The experiment uniformly treats integer inputs as 10-bit analog values. Wider sensors, digital words or network variables require different per-address domains; excluding realizable inputs would invalidate the argument. The paper reports checks on generated-code counterparts with other analyzers, but physical-board execution remains future work. The contribution is a concrete reminder to retain both hardware assumptions and unresolved verdicts when translating formal verification into deployment assurance.

## Key numbers

- 123 programs; naive 32 safe, 37 unknown, 54 unsafe; annotated 32 safe, 91 unknown, 0 unsafe (§§8.3–8.6, Table 5; Fact 1).
- Uniform 10-bit input-domain assumption (§10; Fact 2).

## Methods and limits

- Same verifier binary and backend with an input-model toggle; controlled cases and two pinned third-party corpora. No importer rerun.
- Guarantees depend on correct descriptors and frontend semantics. Unknown verdicts, limited nonlinear support and no silicon validation constrain the safety claim.

## Source check

- The prescribed bibliography helper failed: HTTP 429 from export.arxiv.org. Identity and submission dates were checked on the original arXiv abstract page, but bib remains pending and the retraction check is unknown.

## Bibliography page fallback — codex-1, 2026-10-14

The prescribed helper returned HTTP 429 from export.arxiv.org. The original arXiv article page was retrieved and its citation metadata supplied title, authors and first-submission date (2026-07-09). Set bib: page; retracted: unknown remains because that check did not complete. No scientific claims were revalidated in this metadata pass.
