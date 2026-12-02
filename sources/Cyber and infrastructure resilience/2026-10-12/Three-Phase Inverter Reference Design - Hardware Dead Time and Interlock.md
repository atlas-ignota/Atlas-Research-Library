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
kind: "report"
title: "Three-Phase Inverter Reference Design Using Gate Driver With Built-in Dead Time Insertion"
author: ["Alexander, Nelson","Kumar, N. Navaneeth","Texas Instruments"]
issued: 2017
publisher: "Texas Instruments"
link: "https://www.ti.com/lit/ug/tidudj9/tidudj9.pdf"
report-number: "TIDUDJ9; TIDA-01540; December 2017"
tier: 2
bib: "page"
---

# Three-Phase Inverter Reference Design Using Gate Driver With Built-in Dead Time Insertion

**Provenance.** Official reference-design report; read hardware circuit, interlock test and notice. Found while checking modeled inverter shoot-through.

**Who is behind it.** TI power-electronics engineers documenting their own gate-driver product and bench test.

**Reproduction notice.** Copying is authorized "only in connection with the development of applications" containing identified TI products (p. 28); no library full text made.

## Facts
- Hardware-overlap test keeps "both IGBTs are kept off" (§3.2.2.1.2, p. 23): 2 µs input overlap and 1.3 µs inserted dead time. Original 2017 bench evidence. ^f1
- Circuit uses a "130-kΩ resistor" (§2.2.1.2, p. 9) to fix dead time; alternative pin wiring permits overlap. Original circuit specification. ^f2

## Views
- Library inference: in this wiring, MCU software cannot authorize simultaneous half-bridge conduction. This is a specific blocked sequence. ^v1

## Summary
The gate driver interposes physical authority between programmable PWM generation and power switches. This provides a concrete counterexample to treating every simulated malicious PWM waveform as achievable at the semiconductor.

**Library interpretation:** qualification should examine the assembled interlock, its supply and bypass/control paths. A part number alone does not establish independence; alternative wiring changes its guarantee.

## Key numbers
- 2 µs overlap; 1.3 µs dead time; 130 kΩ: f1–f2.

## Methods and limits
Oscilloscope-backed vendor test of a 10 kW motor-drive reference; no utility-inverter fleet claim.
