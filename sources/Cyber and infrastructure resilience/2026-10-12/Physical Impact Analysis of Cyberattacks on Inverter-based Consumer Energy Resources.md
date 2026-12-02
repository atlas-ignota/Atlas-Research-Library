---
type: "source"
accessed: 2026-10-12
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability", "Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Physical Impact Analysis of Cyberattacks on Inverter-based Consumer Energy Resources"
author: ["Engel, Sarah Maria", "Bao, Kaibin", "Attar, Arman A.", "Rudolph, Richard", "Hagenmeyer, Veit"]
issued: 2025-06-16
publisher: "Proceedings of the 16th ACM International Conference on Future and Sustainable Energy Systems"
link: "http://dx.doi.org/10.1145/3679240.3734651"
doi: "10.1145/3679240.3734651"
license: "CC BY 4.0"
tier: 1
bib: verified
csl-type: proceedings-article
oa-url: "https://dl.acm.org/doi/pdf/10.1145/3679240.3734651"
oa-version: "publishedVersion"
---

# Physical Impact Analysis of Cyberattacks on Inverter-based Consumer Energy Resources

**Provenance.** Read [KIT-hosted proceedings PDF](https://publikationen.bibliothek.kit.edu/1000183101/162203777), especially §§4.2, 5.2 and 6. Identifier awaits bib verification.

**Who is behind it.** KIT researchers; Helmholtz Energy System Design and Engineering Digital Futures support. Simulation research, not commercial-inverter certification.

## Facts
- PWM model allows "both transistors of a half-bridge to be active simultaneously" (§4.2, pp. 823–824). Original modeled internal short circuit, 2025. ^f1
- Threshold-triggered pseudo-fuses disconnect "to simulate permanent damage" (§4.2, p. 824). Damage is represented by model logic. ^f2

## Views
- Authors acknowledge "the incompleteness of simulation models" (§5.2, p. 825), including omitted real protection. Hardware validation is future work. ^v1

## Summary
Direct semiconductor damage is a candidate beyond ordinary grid trips: compromised low-level switching controls may request destructive conduction. The study supports examining that mechanism; it does not establish that a commercial gate driver obeys such requests.

**Library interpretation:** compare the model with [[Three-Phase Inverter Reference Design - Hardware Dead Time and Interlock]]. MCU compromise and physical authority over gate outputs are different assumptions. Independent gate-driver behavior must be checked in the actual assembly.

## Key numbers
- Ten-page proceedings work; no measured destroyed-device count.

## Methods and limits
Simulink experiments. Abstract/conclusion damage language exceeds the demonstrated endpoint if read as hardware destruction.
