---
type: "source"
accessed: 2026-10-13
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Cyber-Physical Attack Leveraging Subsynchronous Resonance"
author: ["Li, Bosong", "Zhang, Baosen", "Kirschen, Daniel S."]
issued: 2022-07-08
publisher: "arXiv"
link: "http://arxiv.org/abs/2207.04149"
arxiv: "2207.04149"
tier: 1
bib: verified
csl-type: preprint
---

# Cyber-Physical Attack Leveraging Subsynchronous Resonance

**Coordinated-device reading, 2026-10-13 (codex-1).** Reopened the [arXiv original](https://arxiv.org/pdf/2207.04149), §§IV–VI. The 1 MW example is an assumed controllable BESS injection into a linearized two-area model; it does not establish the number of compromised household batteries required or their ability to reproduce that injection. The modeled internal oscillation is distinct from a bulk-frequency blackout threshold. No measured shaft-destruction time or months-long outage result is supplied. Compare [[Cybersecurity for Electric Vehicle Charging Infrastructure - SAND2022-9315]] for less severe large-system switching/modulation outcomes under different scenarios. No duplicate source note was made.

**Provenance.** Read six-page [conference manuscript](https://uwaterloo.ca/waterloo-institute-sustainable-energy/sites/default/files/uploads/documents/cyberphysicalattackleveragingsubsynchronousresonance.pdf) and arXiv metadata. Same work, not separate versions to count twice. Bibliographic verification awaits bib.

**Who is behind it.** University of Washington power-system researchers; NSF CRISP support stated.

## Facts
- Numerical example uses four generators, five-mass shafts and BESS modulation of "magnitude of 1 MW" (§IV, p. 4). Original simulation, 2022. ^f1
- Internal stresses can coexist with "terminal measurements stay nearly unchanged" (§III, p. 3). Model result, not field measurement. ^f2

## Views
- Authors propose eventual fatigue/fracture and assume "access to a complete knowledge of system structure and data" (§IV.B, p. 5). No destruction probability or time-to-failure given. ^v1

## Summary
Converter modulation can excite internal shaft resonance without gross overspeed or out-of-phase closing. This adds a distinct physical family to the mandate. It also questions protection based solely on generator-terminal quantities.

**Library interpretation:** require a candidate screening study to connect reachable controls, shaft stresses and actual protection. A large modeled oscillation alone does not establish replacement-scale damage.

## Key numbers
- Four generators, five masses, 1 MW example: f1.

## Methods and limits
Linearized two-area modeling and time-domain simulation; no destructive test, validated fatigue endpoint or demonstrated immutable trip.
