---
type: source
kind: report
title: "Overfill of vapour recovery units"
author: ["Health and Safety Executive, Chemicals, Explosives and Microbiological Hazards Division"]
issued: 2023
publisher: "HSE"
link: "https://www.hse.gov.uk/safetybulletins/vapour-recovery-overfill.htm"
report-number: "CEMHD02-2023"
accessed: 2026-10-16
license: "Open Government Licence, except third-party material"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Overfill of vapour recovery units

**Provenance.** Official safety notice read completely; issued December 2023, investigation date and site undisclosed. Found while tracing IEC61511 independence clauses.

**Who is behind it.** UK safety regulator reporting its own investigation and directing duty holders. No evidence here that a cyberattack initiated the failure.

## Facts

- HSE reports: "When the BPCS failed the overfill prevention system also failed." (Issue). Original investigation, reported December 2023; gasoline escaped the outlet stack, with fire/explosion risk rather than a reported explosion. ^f1
- No independent remotely operated shutoff valves or independent overfill function existed; over-temperature and emergency shutdown also depended on BPCS (Outline of the problem: "also relied on the BPCS"). Original finding, 2023. ^f2
- HSE quotes BS EN 61511 clauses 11.2.4, 11.2.9 and 11.2.10 (Guidance), including "separate and independent" in 11.2.4. This repeats the standard, not an independent reading of its full text; see [[IEC 61511-1 - requirements and edition record]]. ^f3

## Views

- HSE urges examination of actual architecture, physical verification against drawings and hazard analyses, and modification or independent safeguards where necessary (Action required). ^v1

## Summary

This incident supplies direct physical-process evidence of common dependence between control and its supposed protective layers. A control-system failure held inlet and outlet valves open, allowing storage-tank head pressure to drive gasoline through the recovery equipment and out of the stack. Several named safety functions shared the same dependence. The notice reports loss of containment and risk; it does not report a fire, casualty or adversarial cause.

Its reproduced standard provisions are conditional: separation is required to the extent necessary to protect SIS integrity where BPCS is not qualified under61511; dependencies among layers must be considered; sharing a device whose failure both demands and dangerously defeats a SIF requires an acceptable-risk analysis. This is more precise than a blanket claim that all safety equipment is inherently separate or physically nonprogrammable.

## Methods and limits

Single anonymized HSE investigation and guidance. No frequency denominator, compliance prevalence or cyber robustness test; quoted standard excerpts are accessible but do not substitute for full licensed clauses.
