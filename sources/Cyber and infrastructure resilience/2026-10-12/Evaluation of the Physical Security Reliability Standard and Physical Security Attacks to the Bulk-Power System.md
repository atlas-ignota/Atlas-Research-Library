---
type: source
kind: report
title: "Evaluation of the Physical Security Reliability Standard and Physical Security Attacks to the Bulk-Power System"
author: ["North American Electric Reliability Corporation"]
issued: 2023-04-14
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/who-we-are/legal--regulatory/filings--orders/nerc-filings-to-ferc/2023/nerc-report-on-cip-014-3.pdf"
report-number: "RD23-2-000"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Evaluation of the Physical Security Reliability Standard and Physical Security Attacks to the Bulk-Power System

**Provenance.** NERC's response to FERC's December 2022 directive. Read applicability, input-data and assessment-deficiency sections, pp.9–25, and conclusions. Same-work [FERC copy](https://www.ferc.gov/sites/default/files/2023-04/20230414-5192_NERC%20Report%20on%20CIP-014-3.pdf). Full text: Evaluation of the Physical Security Reliability Standard and Physical Security Attacks to the Bulk-Power System - Full text.

**Who is behind it.** NERC evaluates the effectiveness of its own standard using planning models and compliance experience. Domain expertise is strong; this is not an independent external evaluation.

## Facts

- Roughly 10% of modeled substations were applicable under the evaluated voltage/connectivity screen: "the number of substations currently applicable" (p.15, Figure 3). Original estimate, as of 2023-04-14. ^f1
- Applicability does not mean identified critical: "only very few of the currently studied substations are identified as critical" (p.15). Original NERC assessment, same date; no numerical critical-facility census follows. ^f2
- NERC estimates that the existing screen captures more than 85% of 345 kV substations: ">85%" (p.15). Original model-based estimate, 2023-04-14; assessed population, not a critical-site total. ^f3

## Views

- NERC recommends retaining applicability but clarifying assessment rigor, including dynamics, study conditions and protection-loss assumptions (pp.17–25). Qualitative recommendation; no quantified confidence interval. ^v1

## Summary

This is the principal explanation for why the revised CIP-014 method was needed. Its screened population and critical subset are different quantities. The report also documents inconsistent model and technical-study practices. A numerical count without a common method could reflect inconsistent treatment of the same underlying system risk.

Library inference: audit the procedure before treating an aggregate as a stable national target. Ask whether models cover the wider interconnection, whether future projects are credited before they exist, whether stressed dispatches are included, and whether presumed protective or operator actions would actually be available under the proposed threat model. The resulting census should record the assessment edition and assumptions, so a later revision can distinguish changed assets from changed rules.

The report's local-outage discussion also exposes an outcome mismatch: a physical attack can interrupt customer service without causing the instability or cascading that this standard targets. Long local interruption therefore needs its own inclusion criterion in a survivability programme. Broadening the immediate-consequence screen alone cannot answer which facilities govern recovery duration.

## Key numbers

- Approximately 10% applicable, not 10% critical (p.15).
- More than 85% of 345 kV substations already captured by the existing screen (p.15).

## Methods and limits

Planning-model topology estimates, sensitivity analysis and compliance findings. No measured national restoration-duration inventory; insufficient evidence for treating the 1,500 figure as a verified count.

## 2026-10-15 — codex-1 — gpt-6 (Codex): later-review evidence boundary

**Provenance.** Fresh original NERC file read at pp.15,21,29 after delegated review; existing topics retained.

- NERC says technical rationales are "frequently insufficient" to demonstrate R1 compliance (p.21), drawing on ERO compliance experience and a March2021 peer-review finding. Original 2023 synthesis of compliance findings; not a count of absent physical barriers. ^f-c1-20261015-review1
- The roughly10% applicability and >85% 345-kV coverage results on p.15 concern screening. The inspected analysis provides no numerical census of critical sites or commissioned protections. Exact phrase: "number of substations currently applicable" (p.15). Original model-based estimate, April2023. ^f-c1-20261015-review2
- NERC says it cannot measure protection effectiveness or burden without specifying "specific threats or specific risk reduction objectives" (p.29). Original statement of its evaluation limits, April2023. ^f-c1-20261015-review3

**Library inference.** A repeatable cyber-survival assessment needs a fixed threat/control-compromise model and measurable damage/service endpoint before its aggregate can be interpreted. An applicability percentage is an input to that census, not installed coverage. The approved 2026 CIP-014-4 change addresses assessment consistency; see the existing approval-order note for its October2028 effective date. ^v-c1-20261015-review1

