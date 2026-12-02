---
type: source
kind: report
title: "UCC21750 10-A Source/Sink Reinforced Isolated Single Channel Gate Driver for SiC/IGBT with Active Protection, Isolated Analog Sensing and High-CMTI"
author: ["Texas Instruments"]
issued: 2023
publisher: "Texas Instruments"
link: "https://www.ti.com/lit/ds/symlink/ucc21750.pdf"
report-number: "SLUSD78C"
tier: 2
bib: page
accessed: 2026-10-14
areas: ["Cyber and infrastructure resilience"]
topics: ["HVDC and inverter protection under compromised control"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# UCC21750 local DESAT trip and reset behavior

**Provenance.** TI gate-driver datasheet, February 2019/revised January 2023, found while checking whether local inverter protection must depend on MCU software. Read pinout, Sections 8.3.7–8.3.10, application description and final notice. The downloaded package adds later ordering/legal pages; those dates are not the technical revision date.

**Who is behind it.** TI manufactures the component and supplies its specifications. Solar inverters are listed as an application, but the datasheet does not identify a production utility inverter using it. It distinguishes guaranteed component specifications from application examples that customers must validate.

**Reproduction restriction.** The package's final notice states "Other reproduction and display of these resources is prohibited." No full text is made.

## Facts

- Local overcurrent/short-circuit detection uses a DESAT threshold of "typical 9-V" relative to the power device's source/emitter (Section 8.3.7, p.28). Internal leading-edge blanking is 200 ns and the typical DESAT current source is 500 µA. As of January 2023 technical revision; original component specification. It operates when the semiconductor is on, with additional timing set by an external capacitor. ^f1
- A detected fault initiates local soft turn-off with 400 mA current and pulls FLT low; it remains latched until reset through RST/EN (Sections 8.3.8–8.3.9, pp.28–29). The chip "ignores any reset signal" during its fault-mute interval (p.29). As of January 2023; original local behavior specification, not a tested whole-inverter guarantee. ^f2
- Temperature/voltage sensing sends a PWM output to the "DSP/MCU to calculate" its duty cycle (Section 8.3.10, p.29). As of January 2023; original sensing description. This sensing output is not described as an automatic analog thermal or DC-voltage shutdown. ^f3

## Views

- TI presents local DESAT detection, soft turn-off, undervoltage lockout and active clamping as means to protect the power semiconductor (Section 9.1, p.31). Component-level engineering assessment; no assurance against every adversarial gate sequence or repeated fault/reset cycle is supplied. ^v1

## Summary

The datasheet shows that real local analog shutdown components are available for inverter designers. The DESAT function detects an abnormal on-state voltage and acts inside the gate driver to turn off the semiconductor. It reports a fault to the MCU, but its stated sequence does not require the MCU to recognize that report and execute a software trip.

The reset behavior strengthens that narrow protection property. The fault is latched and reset signals are ignored during a defined mute interval. RST/EN also provides enable and disable control. The document describes no configuration bus or protection-disable register, and raising the ordinary enable input is not described as bypassing a detected DESAT fault. This is a useful contrast with a reference design that places a software override around external comparator logic.

The scope remains narrower than a complete independent inverter protection system. The external DESAT network and blanking determine detection timing; the protected semiconductor must be on; device supplies and surrounding circuit matter. After the mute interval, a controller can reset the device. The datasheet does not test whether deliberately repeated short-circuit/reset sequences accumulate damaging heat or whether other unsafe switching patterns evade this specific detector.

It also separates protection from measurement. The isolated analog/PWM channel can carry temperature or high-voltage measurements to the MCU. That channel does not establish an independent thermal or bus-overvoltage trip.

## Key numbers

- Typical DESAT threshold: 9 V (Section 8.3.7, p.28; f1).
- Internal leading-edge blanking: 200 ns; typical DESAT current source: 500 µA (same section; f1). These are not total station fault-clearance times.
- Soft turn-off current: 400 mA (Section 8.3.8, p.28; f2).

## Methods and limits

Component specification and application guidance. No firmware-attack experiment, installed fleet count or complete-inverter schematic was read. Absence of a documented disable register is not proof that every assembled design preserves an independent channel. Reset reachability and damage accumulation need testing.
