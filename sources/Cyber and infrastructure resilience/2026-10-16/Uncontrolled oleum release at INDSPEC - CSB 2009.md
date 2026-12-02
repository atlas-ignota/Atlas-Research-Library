---
type: source
kind: report
title: "Uncontrolled Oleum Release: Petrolia, Pennsylvania (Three towns evacuated)"
author: ["U.S. Chemical Safety and Hazard Investigation Board"]
issued: 2009-09-30
publisher: "U.S. Chemical Safety Board"
link: "https://www.csb.gov/assets/1/20/indspec_final.pdf"
report-number: "2009-01-I-PA"
accessed: 2026-10-16
license: "US government work"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Uncontrolled Oleum Release: Petrolia, Pennsylvania (Three towns evacuated)

**Provenance.** Primary investigation of the October 11, 2008 INDSPEC release. Read complete case study and case metadata. [CSB case record](https://www.csb.gov/indspec-chemical-corporation-oleum-release/).

**Who is behind it.** Independent federal chemical-accident investigator. Reconstructs equipment, drawings and practices; identifies an alternate power route missing from hazard-review documentation.

## Facts

- High-high level switch was independent of DCS: "this is a hard-wired interlock" (p. 8 footnote21). Original design finding, as configured at the 2008 incident. ^f1
- Its shutdown path did not interrupt the alternate emergency power supply; when using that supply "only the local start/stop switch could stop a pump" (p. 6). Original investigated design finding. ^f2
- High/high-high beacons activated but the alternate-powered pump continued, causing overflow (pp. 6–8: "remained on"). Original incident reconstruction, October 2008. ^f3
- Approximately 2,500 residents evacuated or sheltered; one responder suffered a "minor injury due to sulfuric acid inhalation" (pp. 2/7). Original reported consequences; do not describe this as literally no injuries. ^f4

## Views

- CSB recommends equally robust safeguards in every operating mode (p. 12), reasoning that alternate arrangements can silently bypass an otherwise independent shutdown. ^v1

## Summary

The plant had a hardwired, DCS-independent high-level trip, yet a transfer pump could be powered through a different supply beyond the trip's interrupting path. The operator used this arrangement and left believing pumping had stopped. Detection and warning still occurred; they did not stop the alternate-powered pump, and oleum overflowed.

The report distinguishes functions that continued to work—level measurement, high-level indication—from the final control action that had been bypassed. The DCS could display levels but lacked normal control and direct status of the pump under alternate power. Thus this is not evidence that every protection component failed; it is evidence that the complete protective function did not cover one permitted operating mode.

This case is especially relevant to physical-independence claims because the missing path was outside the control software. It does not show remote attacker ability to change pump wiring. It suggests that any later assurance claim must include all routes by which energy reaches the final element, not just the nominal trip circuit.

## Key numbers

- About2,500 people evacuated/sheltered; one minor responder injury (pp. 2/7). No fleet denominator.

## Methods and limits

Single physical accident, no cyber cause. Operator behavior and alternate wiring are case-specific; no inference about sector-wide frequency or attacker access.
