---
type: source
kind: report
title: "Operating Manual: SUNNY CENTRAL 500CP-US/CA / 500CP-US/CA 600V / 630CP-US/CA / 720CP-US/CA / 750CP-US/CA / 800CP-US/CA / 850CP-US/CA / 900CP-US/CA"
author: ["SMA America, LLC"]
publisher: "SMA America, LLC"
link: "https://files.sma.de/downloads/SCCP-US-BE-US_en-52.pdf"
report-number: "SCCP-US-BE-US_en-52; 98-118200.03; version 5.2"
tier: 1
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

# Sunny Central CP-US/CA protective settings and shutdown inputs

**Provenance.** Official SMA utility inverter manual, found through searches for hardwired inverter protection and remote shutdown. Read Sections 3.4–3.5, 6.2–6.3, error 6115 and protection parameter tables on pp.101–104. Version 5.2, copyright 2014; no separate publication date is printed, so issued is omitted.

**Who is behind it.** SMA is the equipment manufacturer. This is original operational documentation for specified commercial central-inverter models, rather than independent security testing. It uses installer permissions and utility authorization as operational safeguards; those are not evidence of immutable circuitry.

**Reproduction restriction.** The legal notice prohibits reproduction/storage/transmission without "the prior written permission" of SMA (p.2). No full text is made.

## Facts

- Parameter changes use a user interface accessible locally or remotely: "remotely via a computer" (Section 6.2, p.51). As of version 5.2, read 2026-10-14; original manufacturer procedure requiring installer login. This does not prove unauthenticated access. ^f1
- The wire-break-safe remote shutdown takes approximately six seconds and requires ExlStrStpEna to be On (Sections 3.4 and 6.3, pp.31,51). An enabling parameter is necessary "To use this function" (p.51). As of version 5.2; original implementation description. Configuration is performed in Stop state; the source does not establish changing it while operating. ^f2
- The separate external fast-stop input uses a 24 V relay arrangement, disconnects the grid in less than 100 ms, and is deactivated when its terminals "are bridged" (Section 3.5, p.31). As of version 5.2; original wiring option. This is a physical bypass, not a documented remote software bypass of this fast-stop relay. ^f3
- Grid voltage/frequency limits and delays are changeable protection parameters; VCtlMax spans 100–150% and VCtlMaxTm spans 0–1,000,000 ms (p.101). The EnaAid parameter has On/Off values and "Enables islanding detection" (p.104). As of version 5.2; original tables. Utility authorization and installer-password conditions are stated. ^f4
- Error 6115 reports that "Hardware limiting values" on D/A converters cannot be set (Section 11.4.4, p.83). As of version 5.2; original diagnostic description. It indicates an electronically set hardware-limit interface, but does not reveal threshold ranges, which protections it serves, or a disable command. ^f5

## Views

- SMA restricts changes to marked grid limits to personnel acting at a utility's written direction (pp.101,104), and distinguishes controlled remote shutdown from fast stop (p.31). Operational guidance, with no claimed hostile-firmware assurance. ^v1

## Summary

This manual supplies evidence from commercial utility equipment rather than a laboratory reference design. It documents at least three distinct layers that should not be collapsed into one claim about hardwired shutdown.

First, grid monitoring is configurable. Voltage/frequency trip thresholds and delays are parameters, and islanding detection has an enable switch. Installer credentials and utility authorization govern ordinary changes. Those restrictions can prevent legitimate users from casually changing protection, but do not establish a physical channel that privileged firmware cannot alter.

Second, the remote shutdown input is electrically wire-break safe, yet it depends on an enabling parameter. Losing its signal shuts down the inverter only when the feature is enabled. The documented configuration procedure uses Stop state. This provides a concrete example of software/configuration conditioning a physical external shutdown input, while leaving runtime reconfiguration and adversarial reachability unresolved.

Third, external fast stop is a separate relay input with a physical bridging option. Its documentation does not identify the same enabling parameter as the remote shutdown. It cannot be called remotely bypassable merely by association with the other feature. The manual also warns that fast stop does not rapidly discharge stored capacitor energy.

Finally, the diagnostic table shows hardware limiting values set on D/A converters. That matters because a comparator implemented in hardware may have an electronically supplied threshold. The short error description alone does not establish how far thresholds can move or whether firmware can suppress them entirely.

The evidence supports configurable protection and configuration-dependent shutdown in these models. It leaves the fast internal semiconductor trip circuitry and complete malicious-firmware behavior unresolved.

## Key numbers

- Remote shutdown: approximately six seconds (Section 3.4, p.31; f2).
- External fast stop: grid disconnection in less than 100 ms (Section 3.5, p.31; f3); this is not capacitor discharge time.
- Overvoltage level-3 VCtlMax range: 100–150%; VCtlMaxTm range: 0–1,000,000 ms (p.101; f4). Parameter capability, not evidence all other limits disappear.

## Methods and limits

Manufacturer manual and parameter/error tables, not a schematic audit. Historical edition; do not transfer its configuration to newer SMA products without checking their manuals. A password-protected setting differs from an immutable trip; a physical terminal bridge differs from a remotely accessible inhibit. The D/A diagnostic does not by itself prove a malicious threshold can exceed every safe bound.
