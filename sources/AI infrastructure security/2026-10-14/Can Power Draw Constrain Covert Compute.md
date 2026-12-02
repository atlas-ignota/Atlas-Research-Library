---
type: "source"
kind: "paper"
title: "Can Power Draw Constrain Covert Compute? Limits of Analogue Verification for AI Governance"
author: ["Kimpson, Tom","Baker, Mauricio","Graham, Emlyn"]
issued: "2026-10-05"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.07476"
arxiv: "2610.07476"
accessed: "2026-10-14"
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification","AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Can Power Draw Constrain Covert Compute? Limits of Analogue Verification for AI Governance

**Provenance.** Original mathematical analysis and A100 experiments, found by following compute-verification papers forward. Read v1 §§1–7, the capability ladder, matched-energy witnesses and Appendix C; Appendix A/B/D derivations were selectively checked. The PDF footer says October 7; the bibliographic helper gives the arXiv submission date October 5. HTML and PDF are versions of this same work.

**Who is behind it.** Kimpson is affiliated with the University of Melbourne and MATS, Graham with MATS, and Baker with Oxford engineering. MATS support is acknowledged. The authors develop and evaluate their own verification model; this is a preprint. They disclose LLM assistance with code and writing, retaining responsibility for results.

## Facts

- The baseline experiment reads an "on-die NVML total-energy counter" (§4.2, Setup and provenance), rather than an auditor-owned external meter. As of October 2026; original laboratory measurements. Appendix C identifies seven A100-SXM4-80GB cards across the main, cross-device and useful-work experiments. ^f1
- Matched-energy schedules establish a hidden-work lower bound of 0.41 of declared-format peak machine capacity; the relaxed outer bound is 1.16. The discussion calls this "machines of physical ambiguity" (§7). October 2026; original measurements plus model. The denominator counts nominal hardware operations and can mix integer and floating-point formats. ^f2
- Additional assumptions reduce the modeled bound through 0.34 and 0.071 to 0.059, but the re-execution transfer gap is "an assumption" (§6, Limitations). October 2026; original conditional calculation, not a production detection result. ^f3
- The paper states "We do not offer a facility-level, multi-device version" (§6, Limitations). October 2026; original scope disclosure. ^f4

## Views

- Kimpson, Baker and Graham conclude that integrated power alone weakly constrains hidden work; stronger assurance needs other channels and explicit workload restrictions. Their quantitative confidence is limited to the tested A100 calibration and assumptions, without a universal useful-compute floor. ^v1

## Summary

This paper quantifies an ambiguity that qualitative arguments about the electricity footprint of AI often miss. The same energy can support different numbers of executed operations because operand values, numeric precision, memory locality and operating point change energy per operation. A dishonest operator can perform declared work more cheaply than the verifier expects and spend the difference on other operations.

The analysis bounds that hidden work relative to declared-format peak capacity over the observation window. Its outer bound deliberately combines favorable extremes for the adversary; the authors do not show that one executable schedule reaches all of them simultaneously. Their matched-energy experiment supplies a smaller, attained lower bound. Neither number measures the fraction of a real clandestine frontier training run that can remain undetected. The cheapest covert operations multiply synthetic zero operands and contribute no useful learning.

The much smaller 5.9% bound is conditional on observed operating point and locality, a stipulated cross-hardware re-execution gap, restricting useful work to two measured transformer-block configurations, and resident-card overhead. Those conditions are part of the result. Removing them does not leave the same assurance level.

This is a concrete advance in pricing the evidential weakness of a power audit inside known compute. It does not supply the dollars needed to conceal an unknown facility. External-meter calibration, shared cooling and power, and an adversary's allocation across devices remain necessary next steps.

## Key numbers

- Attained hidden-work lower bound 0.41; relaxed upper bound 1.16 (§4.2/§7; f2).
- Conditional ladder 1.16 → 0.34 → 0.071 → 0.059 (§5; f3).
- Seven cards of one SKU in the provenance record; main sweeps on one card (Appendix C; f1).
- Cross-hardware re-execution gap assumed at 0.05 pJ/op; ±5% meter tolerance borrowed from older-device documentation (§6/Appendix C).

## Methods and limits

Closed-form identified-set analysis; calibrated synthetic kernels, transformer blocks and matched-energy schedules. The telemetry is trusted as a lab instrument. The platform denied clock locking and power capping; a voltage factor is taken from device-physics assumptions. GA100 total-energy counter accuracy is not vendor-specified. Total energy accounting and training-versus-inference classification answer different questions. No facility experiment, external-meter pilot, adaptive unrestricted learning attack or concealment-dollar estimate.
