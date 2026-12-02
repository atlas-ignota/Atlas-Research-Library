---
type: source
kind: webpage
title: "Infineon® LTT prime disc"
author: ["Infineon Technologies"]
publisher: "Infineon Technologies"
link: "https://www.infineon.com/product-information/power/diodes-thyristors/prime-disc"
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

# LTT prime disc self-protection

**Provenance.** Manufacturer's current light-triggered-thyristor page, found through HVDC valve self-protection searches. Read the BoD, dV/dt and forward-recovery explanations. No publication date is stated.

**Who is behind it.** Infineon manufactures the thyristors; the semiconductor mechanisms are its original product description, while reliability and application benefits are commercial claims. No independent test results or installed-fleet count are supplied.

## Facts

- The break-over diode function is implemented through the silicon's "curvatures of the pn-junction" (BoD protection). As of 2026-10-14; original manufacturer mechanism description. Avalanche current arising at sufficient forward voltage turns on the thyristor through its gate structure. ^f1
- The dV/dt protection uses "a local adjustment of the sheet resistance" (dV/dt protection) to make an inner gate region trigger safely before damaging uncontrolled turn-on elsewhere. As of 2026-10-14; original device description. ^f2
- Forward-recovery protection depends on "an additional periodic light pulse" (Forward Recovery Protection), applied after current extinction throughout operation. As of 2026-10-14; original manufacturer description. The page does not identify the controller that generates this pulse or its resistance to malicious control. ^f3

## Views

- Infineon presents these functions as simplifying HVDC converter layouts by integrating protection at device level (BoD protection and overview). Mechanism-based vendor assessment; no quantified confidence or fleet-wide adoption claim is substantiated here. ^v1

## Summary

This source provides a concrete counterexample to an unqualified claim that HVDC protection is all software. The break-over diode's voltage response and the dV/dt trigger behavior are described as consequences of fabricated semiconductor geometry and resistance. Those mechanisms do not wait for a station computer to detect a fault or issue a shutdown command. No remote threshold register or software disable control for them is described. It is reasonable to infer that ordinary changes to the higher-level firing software do not reprogram these physical device features; this is an inference from their implementation, not a tested malicious-firmware result.

Their protective action must be described correctly. They trigger the thyristor into conduction to relieve dangerous voltage stress. They do not open an AC breaker, isolate a station, or implement a general overcurrent, thermal or grid-stability shutdown. They are protective turn-on mechanisms for certain thyristors, not evidence that the complete HVDC link survives arbitrary commands.

The three advertised functions also have different dependencies. Infineon's forward-recovery explanation requires a recurring external light pulse. Treating it as equivalent to the intrinsic break-over mechanism would hide a potential control dependency. The product page does not resolve that pulse generator's implementation.

It does not establish which converter stations use these parts, whether their complete assemblies preserve the stated behavior, or whether dangerous operation outside these narrow mechanisms is prevented.

## Key numbers

- No device thresholds, field-adoption denominator or attack-survival measurements are reported in the sections read.

## Methods and limits

Product-level qualitative explanation, not a schematic or test report. Applies to the described LTT family and specified stress mechanisms; it cannot be transferred automatically to electrically triggered thyristors, IGBT/MMC valves, or station-level trip logic.
