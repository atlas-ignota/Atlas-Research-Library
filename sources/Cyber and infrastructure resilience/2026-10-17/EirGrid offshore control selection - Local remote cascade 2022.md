---
type: source
kind: standard
title: "Protection, Control and Metering"
author: ["EirGrid"]
issued: 2022-10-11
publisher: "EirGrid"
link: "https://cms.eirgrid.ie/sites/default/files/publications/OFS-GEN-016-R1.pdf"
report-number: "OFS-GEN-016-R1"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Protection, Control and Metering

**Provenance.** Read operator PDF pp.1,3,6–11, particularly §3.2.3,p.7; found alongside EirGrid's onshore specification. Cover dates R1 to October 11,2022. No full text: cover requires "written permission of EirGrid" for reproduction.

**Who is behind it.** EirGrid specifies offshore assets developers will transfer to it; DNV originated this revision. This is a procurement/design requirement.

## Facts

- Local selection means all "upstream controls shall be disabled"; remote passes authority upward (§3.2.3,p.7). Original specified capability, October 2022. ^f1
- Implementation can use a "programmed button on an HMI" rather than mechanical contacts (same section). Original permitted design, same date. ^f2
- Protection/emergency trips "shall not be impeded" and status reporting must continue (same section). Original requirement, same date. ^f3

## Views

- EirGrid requires cascaded authority from equipment through bay and substation to control rooms (p.7); no cyber-effectiveness estimate. ^v1

## Summary

The scope is offshore windfarm protection/control assets, not every generating-plant DCS. Local authority selection preserves safety functions and observations but need not physically sever communications.

## Key numbers

- Four control levels (p.7); no transition-time measurement.

## Methods and limits

Neither a completed installation census nor an attack exercise. Implementation details determine independence from the IED/HMI software.
