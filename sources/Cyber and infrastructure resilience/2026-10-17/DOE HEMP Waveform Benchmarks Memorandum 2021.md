---
type: "source"
kind: "report"
title: "Physical Characteristics of HEMP Waveform Benchmarks for Use in Assessing Susceptibilities of the Power Grid, Electrical Infrastructures, and Other Critical Infrastructure to HEMP Insults"
author: ["Brouillette, Dan"]
issued: "2021-01-11"
publisher: "U.S. Department of Energy"
link: "https://www.energy.gov/sites/default/files/2021/01/f82/FINAL%20HEMP%20MEMO_1.12.21_508.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid EMP risk studies and hardening implementation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# DOE HEMP waveform benchmarks (2021)

**Provenance.** Original signed memorandum to NSC records, read by the parallel reader; frontmatter/prose checked directly. Date January 11, 2021, despite January 12 in filename.

**Who is behind it.** Secretary Dan Brouillette conveys interagency reference stresses, distinguishing DOE threat assessment from DoD testing recommendations. Not an equipment-survival study.

## Facts

- Guidance "is intended to fulfill Section 6 (b) (iii) of Presidential Executive Order 13865" (p. 1). As of January 11, 2021; original output statement. ^f1
- "These waveforms are not hardening standards" and do not specify infrastructure risk (p. 1). As of January 2021; scope limit. ^f2
- Prose specifies "50 kV/m" E1, "100 V/m" E2, "80 V/km" E3a blast and "50 V/km" E3b heave (p. 2). As of January 2021; assessment/testing benchmarks, not observed damage thresholds. Values taken from prose, not OCR equations. ^f3
- Peak testing stresses exceed DOE's then-assessed threat by "a factor of 2" for uncertainty/excursions; DoD recommends full benchmarks for susceptibility work (p. 2). Original explanation, not a probability distribution. ^f4
- E1 uses "the previously published IEC-61000-2-9 El waveform" (p. 3, OCR renders E1 as El). Appendix B names IEC/military protocols and local conductivity/latitude considerations for E3 coupling (p. 8). Original guidance, not blanket equivalence of standards. ^f5

## Views

- DOE recommends increasing hardware stress from low levels until susceptibility thresholds are understood, then combining tests/risk assessment before deciding what to protect and to what level (pp. 1–2, 8). ^v1

## Summary

A concrete public technical output under EO 13865, the memorandum separates reference testing stresses from protection requirements and risk. E1/E2 field units differ from E3's long-line electric-field units; the four peaks are different phenomena.

Its 50 V/km heave benchmark differs from the Commission's 85 V/km recommendation and earlier LANL environments. Comparison requires duration, spatial distribution, latitude and conductivity. EPRI's February 2022 reassessment uses this temporal waveform supplemented by a Commission spatial pattern, which the memorandum does not provide. There is no national hardening price or deployment count.

## Key numbers

January 11, 2021; E1 50 kV/m, E2 100 V/m, E3a 80 V/km, E3b 50 V/km (p. 2); factor-two DOE margin (p. 2).

## Methods and limits

Benchmarks for later tests/models. OCR confuses E1/El and equations; engineering formulas must be read from the PDF.
