---
type: source
kind: report
title: "Sentry-6002NEMA Battery Monitoring System: Substation Edition V2, Installation and Service Manual"
author: ["BatteryDAQ LLC"]
issued: 2023-08-10
publisher: "BatteryDAQ LLC"
link: "https://batterydaq.com/pdf/Sentry_6002NEMA_Manual.pdf"
report-number: "Substation Edition V2; last update 2023-08-10"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Sentry-6002NEMA Battery Monitoring System: Substation Edition V2

## Provenance
Manufacturer manual linked from the current [product page](https://batterydaq.com/st6002nema/), fetched from BatteryDAQ and checked against the cover's August 10, 2023 update. Read product architecture and network/firmware/dashboard sections, pp.6–7 and 43–53. No full text: the notice prohibits storage or transmission of the manual without written permission; exact phrase: "NO part of this manual shall be stored in a retrieval system" (p.2).

## Who is behind it
BatteryDAQ sells battery monitoring systems. Primary source for its stated design and user controls; claims of secured equipment, reliability and NERC compliance are vendor claims, not independently verified certification or penetration testing. This is a product manual, not an outage or malicious-control report.

## Facts
- The substation monitor includes Ethernet data-transfer equipment, an embedded web interface and "Modbus-TCP for SCADA integration" (p.7, Product Features). Original manufacturer specification, updated 2023-08-10, read 2026-10-17. Networked monitoring is explicitly part of this design. ^f1
- Its web-interface limitation is explicit: "alarm thresholds in Sentry unit cannot be changed remotely through webpage. They can only be changed with a HMI tool." (§5.1, p.44). Original specified restriction, same edition; this does not establish immunity to changed firmware or every other interface. ^f2
- DTU firmware updating "can be done remotely in the same network/ inside firewall" (§5.5, p.48). Original supported software-maintenance function, same edition; no authentication bypass or malicious update demonstrated. ^f3
- The separately sold centralized dashboard offers "Easy to silence alarm for a battery bank for a known situation." (§7, p.53). Original feature claim, same edition. This concerns dashboard alarming, not a demonstrated change to the sensing unit's protected thresholds or its electrical connection to the battery. ^f4

## Views
- BatteryDAQ presents remote data/history access and centralized alarms as maintenance benefits (pp.7, 45–53). Its secured/reliable language is marketing without an independent assessment in the manual. ^v1
- Library inference: evaluate data transfer, firmware administration, local sensing thresholds and dashboard alarm suppression separately. A network port does not prove that every sensing parameter is remotely writable; conversely, a web-threshold restriction does not make the complete monitoring path independent of software. ^v2

## Summary
The manual gives a useful counterexample to treating all networked battery monitors as remotely adjustable in the same way. Sentry-6002NEMA collects battery and connection measurements for power-plant/substation banks. Ethernet equipment exposes data and alarms to a browser and SCADA, while a separate dashboard can aggregate many banks. Software therefore participates in observation, historical records and the path by which maintenance personnel receive alarms.

The manufacturer explicitly restricts the web interface from changing the sensing unit's alarm thresholds, requiring an HMI tool instead. That is a documented interface boundary, not an independently verified security guarantee. The same manual allows remote firmware updates to the data-transfer unit from within the network. It also describes dashboard alarm silencing. Those capabilities concern different components and authorities and should not be collapsed into one statement that remote access either controls everything or controls nothing.

Nothing in the sections read shows that losing the Ethernet unit opens the battery circuit, prevents a trip coil from energizing or commands a circuit breaker. A lost or misleading monitor could instead impair detection and response to a deteriorating battery condition. That is distinct from charger regulation coupling in the HindleHealth+ architecture and from actual DC-supply collapse in the NERC field lesson.

For an independence assessment, this source supports inspecting the exact monitoring/firmware/alarm architecture and comparing each interface's documented authority with the installed configuration. It provides no fleet share, verified compromise or end-to-end protection test.

## Key numbers
- Edition V2, last updated 2023-08-10; no measured failure rate, attack success rate or fleet coverage is reported here.

## Methods and limits
Selected manual sections read, without firmware analysis or hardware testing. Product security claims are unverified. Dashboard controls, DTU firmware and sensing-unit thresholds are distinct; the HMI restriction is specifically a web-interface restriction. No credentials or executable manipulation procedure is recorded.
