---
type: source
kind: report
title: "A System Overview for Near-Term, Low-Trust AI Compute Verification"
author: ["Cankaya, Naci"]
issued: 2026-06-23
publisher: "MIRI Technical Governance Team"
link: "https://techgov.intelligence.org/research/a-system-overview-for-near-term-low-trust-ai-compute-verification"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI pause and restraint proposals"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# A System Overview for Near-Term, Low-Trust AI Compute Verification

**Provenance.** Original 36-page working draft, found from Cody's October 7 pause-verification answer. A delegated reader read the complete PDF and appendices; the writing worker checked the opening, architecture, semantic screening, resource accounting and sampling appendix in the fetched original. Publication date comes from MIRI's landing page. Companion April/June traffic-fingerprinting paper is a separate work, [[Fingerprinting All AI Cluster IO Without Mutually Trusted Processors]]. No source redistribution licence was established; full text wanted.

**Who is behind it.** Naci Cankaya, MIRI Technical Governance Team. A builder advocating a reference architecture for reciprocal restraints, inviting correction; neither an independent security audit nor a deployment report. No funding disclosure located.

## Facts

- The system remains a design requiring work "before it is ready for red-teaming in the lab" (p.1). June 23, 2026; original status statement. ^f1
- Its organizing rule is "capture everything, challenge and audit random samples after" (§3.1, p.10). Boundary taps commit traffic; sampled plaintext is later examined inside a confidential auditing environment. Same date; original architecture. ^f2
- The stated acceptable overhead is "below 10%, ideally below 1%" (§2c, p.9). Same date; author target, not a measurement. ^f3
- Resource accounting is "ongoing work" whose publication is awaited (§5.3.2, p.33). Same date; original status statement, not an implemented method bounding hidden parallel compute. ^f4

## Views

- Cankaya proposes separately trusted prover/verifier hardware, redundant replay and inspectable analog interfaces to reduce dependence on mutually trusted chips. Physical guarding, constrained communication, wiping and accounting support the replay claim (§§2b–4). ^v1
- Semantic judgments about blacklisted uses need inspector software; the architecture leaves the criteria unspecified. Robustness to prompt injection, precision and backdoors remain research questions (§5.2.3, pp.29–30). ^v2

## Summary

This reference design connects traffic commitments, delayed random challenges, confidential replay and controlled disclosure. It aims to verify approved model inference and eventually other workload rules on existing hardware. Plaintext remains onsite; the external verifier receives commitments and agreed findings.

Correct replay does not show that spare accelerators or idle cycles performed no undeclared training. That requires credible hardware inventory, communication containment, memory and resource accounting. Setup security is outside the illustrated execution trace, which assumes correct installation and continuing physical monitoring.

The design supports arbitrary retrospective screening, but does not demonstrate a classifier identifying AI research interactions. Its cited Inspector Agents demo diagnoses training/inference and model size from telemetry. Zero-knowledge proofs are an optional future substitute for the secure replay environment.

## Key numbers

- <10%, ideally <1%: acceptance target (§2c; f3).
- 3,000 independent, perfectly diagnostic checks: approximately 95% chance of finding a 0.1% flawed share (Appendix A1, p.35). This is sampling arithmetic, conditional on valid capture and diagnosis.

## Methods and limits

Architectural synthesis and conditional calculations; no integrated adversarial trial. Prover and verifier may each include a government and domestic companies. Fast fabric taps, memory-domain identification, active wardens, resource accounting and semantic screening remain unresolved. Sampling a fraction of recorded claims cannot detect activity omitted from the sampling population.
