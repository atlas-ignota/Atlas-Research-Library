---
type: source
kind: standard
title: "Redfish Data Model Specification"
author: ["DMTF"]
issued: 2026-04-02
publisher: "DMTF"
link: "https://redfish.dmtf.org/schemas/DSP0268_2026.1.html"
report-number: "DSP0268; version 2026.1"
accessed: 2026-10-15
license: "DMTF permits reproduction with correct attribution and identified version/date."
tier: 2
areas: ["AI infrastructure security"]
topics: ["Revoking and stopping AI agent workloads"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Redfish Data Model Specification

## Provenance
Read ComputerSystem Reset and ResetType sections in the official 2026.1 HTML specification; targeted reading rather than the whole model catalog. Found through power-control standards searches.

## Who is behind it
DMTF industry standards body. Normative API semantics, not an audit of BMC hardware, firmware or response reliability.

## Facts
- ForceOff means "Turn off the unit immediately" (§6.28.5, ResetType). On successful completion, supported PowerState reports Off. Original normative definition, April 2026. ^f1
- On ACPI systems, ForceOff performs an "ACPI Power Button Override" (§6.28.4.5). Same edition; original semantics, distinct from an ordinary button press. ^f2
- GracefulShutdown lets the "host operating system" shut down processes/connections (§6.28.5, ResetType); ForceRestart and FullPowerCycle return to On. Same edition; original normative definitions. ^f3

## Views
Library inference: select forced power-off when the supported host cannot be trusted to cooperate. Reset, cycle and graceful commands have different endpoints; none creates an irrevocable off latch. ^v1

## Summary
Redfish standardizes an independently callable power-control interface. A forced-off operation is specified to begin immediately and does not use the graceful OS workflow. That is a useful contract to test on a supported equipment class. An API response or a compromised controller's PowerState report alone does not prove power removal.

## Key numbers
- ACPI override is described as a four-second button hold (§6.28.4.5); this is a semantic analogy, not a measured API-to-stop bound.

## Methods and limits
Normative definitions only. Allowed reset types vary by implementation; confirm advertised capabilities. BMC integrity, administrator authority, actual execution, independent observation and restart inhibition require separate evidence.
