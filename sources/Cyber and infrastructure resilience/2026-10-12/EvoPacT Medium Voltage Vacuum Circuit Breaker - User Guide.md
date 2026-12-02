---
type: "source"
accessed: 2026-10-12
areas: ["Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "EvoPacT Medium Voltage Vacuum Circuit Breaker (VCB) User Guide"
author: ["Schneider Electric"]
issued: 2025-09-19
publisher: "Schneider Electric"
link: "https://www.se.com/us/en/download/document/JYT3013100/"
report-number: "JYT3013100; download-page Version 01"
tier: 2
bib: "page"
---

# EvoPacT Medium Voltage Vacuum Circuit Breaker (VCB) User Guide

**Provenance.** Read live online Electrical Auxiliaries and Maintenance chapters. Download page dates version 01 September 19, 2025; equivalence with live chapters not confirmed.

**Who is behind it.** Switchgear OEM describing its product; no cyber endurance experiment.

**Reproduction notice.** "No part of this document may be reproduced or transmitted" without permission (online Legal Information); no full text made.

## Facts
- "Anti-pumping function is provided through mechanical features." (Electrical Auxiliaries, schematic notes). A close order must reset before another close; wiring can defeat this function. Original live manual, accessed October 12, 2026. ^f1
- Operating-limit table gives "30,000" cycles for mechanism, charging motor and coils, conditional on normal service and maintenance; replacement at limits (Maintenance). ^f2

## Views
- Library inference: mechanical anti-pump blocks a latched order, not all deliberately renewed commands. ^v1

## Summary
A mechanism can have physical interlocks and still accept successive permissible operations. Breaker wear is therefore a candidate for review, but this source establishes neither attacker-achievable cycling rate nor damage duration.

**Library interpretation:** distinguish inadvertent pumping, purposeful cycling and failure to interrupt a fault. Examine the installed closing circuit before crediting anti-pump as a safeguard; do not use a normal-service endurance count as a sabotage threshold.

## Key numbers
- 30,000 normal-service cycles: f2.

## Methods and limits
OEM limits and schematics; installed transmission-breaker applicability unverified.
