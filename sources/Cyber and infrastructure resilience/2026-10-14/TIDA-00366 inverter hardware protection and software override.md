---
type: source
kind: report
title: "Reference Design for Reinforced Isolation Three-Phase Inverter With Current, Voltage, and Temp Protection"
author: ["Texas Instruments"]
issued: 2019
publisher: "Texas Instruments"
link: "https://www.ti.com/lit/ug/tidubx1c/tidubx1c.pdf"
report-number: "TIDA-00366; TIDUBX1C"
tier: 1
bib: page
accessed: 2026-10-14
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# TIDA-00366 inverter hardware protection and software override

**Provenance.** Texas Instruments reference-design guide, found through searches for inverter hardware trips and their gate-enable logic. The older tidubx1b URL redirects to TIDUBX1C, April 2016/revised April 2019. Read the design description, comparator and gate logic (Sections 4.7–4.9), enable verification and end notice.

**Who is behind it.** TI supplies the MCU, comparators and gate drivers; the guide explains and tests its own reference hardware. Solar inverters are listed as an application, but the demonstrated design primarily drives a motor. This is not evidence of installation inside a particular utility inverter.

**Reproduction restriction.** The final notice, physical PDF p.68, states "Other reproduction and display of these resources is prohibited." It permits use for development with the described TI products. No full text is made.

## Facts

- Hardware ground-fault detection uses resistor-set comparator thresholds and sends the fault signal both to the MCU and the gate-driver enable logic (Section 4.8.3, p.23): "ENABLE logic gate input". As of the April 2019 revision; original circuit description and schematic, not a remote-attack test. ^f1
- The enable truth table permits gate drive regardless of the fault inputs when MCUCntrl is high (Section 4.9, Table 5/Figure 19, p.24). The software-controlled startup path raises the enable signal: "making the MCUCntrl signal high". As of April 2019; original schematic and truth table. ^f2
- The startup verification explicitly says "All faults are ignored" while MCUCntrl remains high (Section 6.3, Table 11, p.46). As of April 2019; original reference-design verification. This concerns the documented enable path; it is not a statement that every possible inverter protection is defeated. ^f3

- The design is rated up to "10 kW", with listed drive applications at 200–690 V AC and DC-input specification 400–1200 V (description and Section 2, pp.1,3). As of April 2019; original reference-design specifications, not an installed utility product rating. ^f4

## Views

- TI presents the comparator/logic arrangement and startup sequence as a way to provide protection while initializing the bootstrap-powered gate drivers (Sections 4.9 and 6.3). Its reasoning is functional startup behavior; it does not claim resilience to hostile MCU code or discuss an immutable limit on the override duration. ^v1

## Summary

This design is a precise example of a hardware protection path that remains dependent on software. External comparators detect overload and ground fault. Their outputs reach logic that can disable the IGBT gate drivers without waiting for the MCU to run a fault-handler routine. Viewed only that far, the implementation would appear to offer a hardware trip.

The next gate changes the conclusion. The guide gives the MCU a separate MCUCntrl signal entering an OR gate in the enable path. The truth table shows that asserting that signal forces enable high independently of the other inputs. The reason is startup: before PWM operation, the measured-current signals are not in their normal states, and the low-side IGBTs must be operated to charge the bootstrap supplies. Software temporarily overrides the fault-derived disable.

The guide's verification section confirms the intended masking period. Holding that override high with malicious MCU software is a plausible bypass of the documented comparator-enable path. That extension is an inference from the circuit and truth table; no cyber exploit, prolonged destructive run or hostile-firmware survival test is reported. The source does not establish bypass of protections in other components or the surrounding circuit.

The design should therefore be used as a warning about inference from terminology, not as an installed-grid vulnerability count. A hardwired comparator and fixed resistor threshold can coexist with a software-controlled bypass downstream. An audit must inspect the complete enable/reset circuit, including startup overrides and how their duration is limited, before describing a channel as software independent.

## Key numbers

- Up to 10 kW, 200–690 V AC drive applications, with a 400–1200 V DC-input specification (description and Section 2, pp.1,3). Reference-design ratings, not a utility fleet denominator.
- Table 5 state 0: MCUCntrl=1, other inputs don't-care, ENABLE=1 (p.24; f2).
- Table 11 identifies the startup masking interval but gives no immutable maximum duration (p.46; f3).

## Methods and limits

Manufacturer schematic, truth table and oscilloscope verification. No production utility-inverter adoption evidence. Section 4.9's prose and the truth table use inconsistent TRIP polarity descriptions; this note relies on the unambiguous MCUCntrl override and Table 11, rather than reconstructing TRIP polarity. Fixed thresholds do not guarantee an independent final disable path.
