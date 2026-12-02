---
type: source
kind: report
title: "Vinyl Chloride Monomer Explosion — Formosa Plastics Corporation, Illiopolis, Illinois"
author: ["U.S. Chemical Safety and Hazard Investigation Board"]
issued: 2007-03-06
publisher: "U.S. Chemical Safety Board"
link: "https://www.csb.gov/assets/1/20/formosa_il_report.pdf"
report-number: "2004-10-I-IL"
accessed: 2026-10-16
license: "US government work"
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

# Vinyl Chloride Monomer Explosion — Formosa Plastics Corporation, Illiopolis, Illinois

**Provenance.** Primary CSB investigation of the April 23, 2004 Illiopolis explosion. Read executive summary, interlock/bypass design, reconstruction, findings and recommendations. Publication day from CSB case record; PDF says March 2007.

**Who is behind it.** Independent US chemical-accident investigation agency. Reconstruction uses physical evidence and interviews; the decisive operator action is inferred rather than directly witnessed.

## Facts

- Bottom-valve pressure interlock prevented opening above10psi; an emergency air hose could feed the actuator directly (pp. 17–18). After the accident, "the emergency air hose used to bypass the interlock was found connected" (p. 23). Original physical finding about April 2004. ^f1
- CSB identifies the wrong-reactor release scenario as "most likely" (reconstruction, pp. 22–24). Original investigation inference; do not present the operator sequence as witnessed certainty. ^f2
- Reports five deaths and three severe injuries (p. 7: "killed five"). Original incident outcome, April 23, 2004; major plant destruction followed release/ignition. ^f3
- A February 2004 unauthorized emergency-air bypass release preceded the fatal event, and corrective redesign was incomplete (p. 28: "February 2004"). Original prior-event finding, not another cyberattack. ^f4

## Views

- CSB concludes that the easily used, poorly controlled and untraceable bypass would "disqualify the interlock as an IPL" (p. 36). Reasoning: protection-layer credit assumes availability and control over bypass. ^v1

## Summary

The interlock was physically capable of blocking opening a pressurized reactor's bottom valve. Its bypass mechanism let a person circumvent that function by applying emergency pneumatic supply directly. The report reconstructs a mistaken-reactor action as the most likely release sequence and supports it with the empty/open vessel and attached hose, while preserving uncertainty about the exact human actions.

The important failure mechanism is an alternate actuation path, not simply a sensor that failed on a legitimate demand. Physical controls can be bypassable when maintenance or emergency provisions escape supervision and indication. A recent precursor had exposed the practice, but redesign had not been completed before the fatal event. Policies did not make the bypass reliably unavailable.

CSB's analysis bears on whether an interlock qualifies as an independent protection layer. It does not establish that remote access to plant software would itself allow the pneumatic bypass, and it supplies no general field failure rate.

## Key numbers

- 10 psi pressure interlock threshold (p. 17); five killed, three severely injured (p. 7).

## Methods and limits

Single retrospective accident investigation. Differentiate physical evidence, inferred operator sequence and protection-layer assessment. No cyber cause or AI involvement reported.
