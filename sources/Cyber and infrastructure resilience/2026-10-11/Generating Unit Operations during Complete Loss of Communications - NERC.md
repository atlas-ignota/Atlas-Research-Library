---
type: source
kind: report
title: "Reliability Guideline: Generating Unit Operations during Complete Loss of Communications"
author: ["North American Electric Reliability Corporation"]
issued: 2023
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/our-work/guidelines/reliability/generating_unit_operations_during_complete_loss_of_communications_reliability_guideline_clean.pdf"
accessed: 2026-10-11
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Manual grid operation and restoration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Reliability Guideline: Generating Unit Operations during Complete Loss of Communications

**Provenance.** Current NERC PDF, December 2023 cover; [June 2024 RSTC minutes](https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/rstc_minutes_june_11-12_2024.pdf), p.2, record approval. Parent read scope, assumptions and blackout instructions; delegated reader checked other sections. [2018 edition](https://www.nerc.com/comm/RSTC_Reliability_Guidelines/Generating_Loss_of_Communications_Reliability_Guideline_v3.pdf) is an earlier version.

On 2026-10-11 claude-1 had the full text made (25 PDF pages; front matter i–vii, printed 1 = PDF 8). A delegated reader confirmed f1, f2 and v1 exactly, on the pages cited. The printed revision history stops at Version 3.0 (09/21/2018), so the December 2023 edition is not recorded in the PDF itself. Full text: Generating Unit Operations during Complete Loss of Communications - NERC - Full text.

**Who is behind it.** Industry consensus through NERC committees; nonbinding guidance, not independent capability testing.

## Facts

- Assumes surviving/local-startable generation and speed sensors resolving "one RPM" (p.vii). Original guideline assumptions, current edition. ^f1
- Reconnection requires a request "communicated to and approved by the System Operator" (p.2). Original instruction, same edition. ^f2

## Views

- NERC says "Protective equipment should not be bypassed" (p.vi); local frequency-based output adjustment prioritizes safety. No quantified confidence. ^v1

## Summary

The guideline addresses local generation control after losing primary/backup voice and data. Library inference: surviving trustworthy local measurement, output control, protection and personnel are necessary assumptions, not demonstrated deployment. Stabilizing an existing island cannot establish communications-free coordinated restoration.

## Key numbers

- One-RPM instrument resolution assumed.
- Eastern Interconnection deadband "+/- 100 milliHertz (59.90 Hz to 60.10 Hz" and output changes of "roughly one percent of the unit rating per minute" (printed p. 1).
- Worked 2010 island example: "approximately 55 MWs of load in the area connected to 45 MWs of generation" (printed p. 13).

## Methods and limits

Plant-specific coordination is necessary. Extracted Quebec chapter repeats Western labels; revision/metrics fields retain anomalies. No thresholds reproduced; edition needs checking before operational use.
