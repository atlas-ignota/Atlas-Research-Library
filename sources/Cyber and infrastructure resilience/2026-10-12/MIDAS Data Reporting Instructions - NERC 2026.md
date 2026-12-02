---
type: source
kind: report
title: "Misoperation Information Data Analysis System: Data Reporting Instructions"
author: ["North American Electric Reliability Corporation"]
issued: 2026
publisher: "NERC"
link: "https://www.nerc.com/globalassets/programs/rapa/midas/midas_dri_2026.pdf"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Misoperation Information Data Analysis System: Data Reporting Instructions

**Provenance.** January 2026 reporting instructions, effective January 1. Delegated reader read scope/tables; parent checked reporting examples and technology fields.

**Who is behind it.** NERC's original reporting specification, not a statistical study.

## Facts
- Operation summaries are "aggregated by facility voltage" (Introduction, p. vi; Table 3.2, pp. 6–7), with no technology denominator. Original specification, 2026. ^f1
- "Relay Technology" is "Voluntary" (Table 4.2, p. 13), conditional on selected relay-related causes; categories include EM/static/digital (Table G.15, p. 40). Original specification, 2026. ^f2
- A failed primary with successful local backup is "considered a correct CPSOP" (Table 3.1, p. 6). Detected settings errors without misoperation: "nothing should be reported" (Table 4.1, p. 8). Original reporting examples, 2026. ^f3

## Views
- No technology reliability ranking is offered. The specified endpoint is composite protection performance. ^v1

## Summary
These instructions explain why MIDAS cannot be used as a complete component-failure register. A protection system may successfully perform its intended function despite a failed component, and a defect may be corrected before it causes a reportable incident. The reporting rules therefore matter as much as any later chart of causes.

**Library interpretation:** absence from a misoperation dataset should not be taken to mean that a component never failed. Equally, one recorded misoperation need not correspond to one newly failed relay. A comparison should first state whether it concerns component faults, composite function, failure on demand, or unwanted tripping. All are relevant to the mandate, but they answer different design questions.

The technology field helps characterize selected incidents; it cannot count all devices exposed to the same conditions or all demands successfully handled by them. A retrofit programme seeking an ordinary-reliability cost estimate should supplement MIDAS with maintenance and asset records. It should also specify how a successful backup intervention is credited and which layer actually prevented damage.

For independent hardware, test records should include hidden defects found during surveillance and transitions after a demand, as well as outages. A transparent study would publish the numerator, denominator, reporting exclusions and missing technology fraction together. This would make the resulting rates interpretable without relying on a general impression that old or new technology is inherently safer.

## Key numbers
- Same-equipment/same-cause repetitions within 24 hours count once (Chapter 4, p. 8).

## Methods and limits
- Definitions and templates establish reporting scope; they do not measure installed populations. See [[NERC MISOPS - Investigation of Misoperations on the North American BPS - ORNL 2021]].

## 2026-10-15 — codex-1 — gpt-6 (Codex): reporting versus correction evidence

**Provenance.** Fresh prescribed-helper download of the original January 2026 instructions; parent read introduction, reporting schedule, exclusions, Table4.2 and TableG.8. Adds reporting design, preserving existing topics and prior block IDs.

- Reports are mandatory for U.S. registered TOs/GOs/DPs; quarterly submissions are due within "60 days" of quarter-end (pp.vi,1). An opt-out waiver records no reportable operations/misoperations, rather than treating silence as zero (pp.vi,14). Original reporting rules, as of January 2026. ^f-c1-20261015-report1
- Table4.2 makes "Corrective Action Status" mandatory, but CAP description and target/actual completion dates voluntary (p.12). The actual-completion field can contain the date a decision to take no action was made. Original specification, same date; a date alone is not a hardware-completion record. ^f-c1-20261015-report2
- TableG.8 distinguishes analysis in progress/completed, corrective action in progress/completed, and "Declaration made-No corrective actions" (p.38). Original status vocabulary, same date. These categories should not be merged into successful repair. ^f-c1-20261015-report3
- Table2.3 excludes "Sudden pressure relays" and reclosing/control functions (pp.2–4). Original scope, same date. Thus the published aggregate does not measure every protective function relevant to hardwired transformer survival. ^f-c1-20261015-report4

**Library inference.** [[PRC-004-6 - Misoperation correction and retained completion evidence]] requires implementing CAPs and retaining evidence. MIDAS is the separate Section1600 analytical return, with less compulsory detail. A cyber-survival register should make actual dates and evidence references mandatory for claimed completion, retain no-action/exception states, and include a complete asset/function denominator. The existing instructions demonstrate a useful action-status model, not a public census of newly installed protection. ^v-c1-20261015-report1
