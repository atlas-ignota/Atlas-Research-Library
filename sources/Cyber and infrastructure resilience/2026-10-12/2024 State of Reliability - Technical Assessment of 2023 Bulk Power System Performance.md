---
type: source
kind: report
title: "2024 State of Reliability: Technical Assessment of 2023 Bulk Power System Performance"
author: ["North American Electric Reliability Corporation"]
issued: 2024-06
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/pa/RAPA/PA/Performance%20Analysis%20DL/NERC_SOR_2024_Technical_Assessment.pdf"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Near-miss and incident sharing among infrastructure operators"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 2024 State of Reliability

**Provenance.** NERC's original annual technical assessment, read cover, assessment scope and Utah PV case (printed pp.8–9), with parallel-reader corroboration. Other companion publication: [2024 SOR Overview](https://www.nerc.com/pa/RAPA/PA/Performance%20Analysis%20DL/NERC_SOR_2024_Overview.pdf), identified but not read. On 2026-10-12 the full-text pass checked f1–f3, v1 and the Key numbers against the PDF (pp. 8–9, where PDF and printed page numbers coincide); all quotes, figures and pages match, and the only correction was to give f1's section its exact heading, "Utah Solar Photovoltaic (PV) Performance Improvement". Full text: 2024 State of Reliability - Technical Assessment of 2023 Bulk Power System Performance - Full text.

**Who is behind it.** NERC and its technical participants analyze industry and operator data. NERC has technical access and reliability responsibility, but also an interest in demonstrating that its mitigation efforts work. This case is an institutional observational account, not an independent controlled study.

## Facts

- April 10, 2023: 15 solar sites lost "approximately 929 MW"; a joint NERC/WECC/balancing-authority team recommended improved inverter settings (Utah Solar Photovoltaic (PV) Performance Improvement, p.8). Original investigation account as of June 2024. ^f1
- September 29, 2023: "roughly 537 MW" ceased output, about 90% from previously involved facilities; all but 5.3 MW returned within seven minutes (same section, p.9). Original follow-up record. ^f2
- Changes at some larger facilities prevented tripping and produced "significantly improved recovery times of two to three minutes" (p.9). Original mechanism-and-outcome account as of June 2024; not a controlled estimate. ^f3

## Views

- NERC judges the settings changes improved performance while further recovery optimization remained necessary (p.9). It links investigation, manufacturer cooperation and changed behavior; no confidence interval or counterfactual is given. ^v1

## Summary

This is the strongest concrete positive outcome trace found in this lane. The report connects an investigated disturbance to a recommendation, generator-owner and manufacturer action, and different equipment behavior during a later disturbance. That is substantially more informative than a count of bulletins sent or survey respondents who found a service useful.

It is also a bounded result. The April and September events involved different fault types, clearing durations and circuits. The amount of generation exposed was not experimentally held constant. The later reduction in aggregate lost output therefore cannot be converted into a causal percentage benefit from sharing. The reported improvement in trip behavior and recovery at changed facilities provides a more specific mechanism, but still relies on NERC's account.

The case suggests looking for an engineering lesson that can be tested during routine disturbances or realistic simulations, rather than waiting for a catastrophe. Applicability, vendor action and observation of later performance are useful endpoints. This is a proposed evaluation approach, not something the report tested for cyber incidents.

The example establishes that a coordinated investigation-and-learning loop can produce fixes and observable improvement. It does not establish how often this happens, which additional operators learned through public dissemination, or whether a new cyber sharing institution would add value beyond NERC and incumbent ISACs. A local multi-operator correction loop and broad cross-industry dissemination should be measured separately.

## Key numbers

- April: 929 MW across 15 sites; most automatic recovery in 1–11 minutes, remainder manually within 120 minutes (p.8; f1).
- September: 537 MW; approximately 90% from previously involved facilities; all but 5.3 MW restored within seven minutes (p.9; f2).
- Changed larger sites: recovery in 2–3 minutes; updated planning models provided for all but two sites (p.9; f3).

## Methods and limits

Operator SCADA and joint investigative follow-up, summarized in the annual report. Relevant sections read, not the whole 77-page PDF. No randomized allocation, unchanged control group, exposure-adjusted causal estimate, or public recipient-level dissemination denominator.
