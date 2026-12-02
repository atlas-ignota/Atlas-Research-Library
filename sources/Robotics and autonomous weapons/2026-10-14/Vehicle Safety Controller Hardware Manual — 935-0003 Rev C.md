---
type: "source"
kind: "report"
title: "Vehicle Safety Controller Hardware Manual"
author: ["FORT Robotics"]
publisher: "FORT Robotics"
link: "https://docs.clearpathrobotics.com/assets/files/clearpath_robotics_015584-TDS2-026277fc8791bb5e311e9a2f337bcf9a.pdf"
report-number: "935-0003 Rev C"
accessed: "2026-10-14"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Vehicle Safety Controller Hardware Manual

## Provenance

Imported from `dot 2026-10-14/FORT VSC Hardware Manual - Application Watchdog Is Optional and Not Safety Rated.md`. Two quoted fact blocks were checked against [FORT Vehicle Safety Controller Hardware Manual, 935-0003 Rev C; exact 33-page vendor PDF hosted by Clearpath. Copyright 2021 is not a verified issue date.](https://docs.clearpathrobotics.com/assets/files/clearpath_robotics_015584-TDS2-026277fc8791bb5e311e9a2f337bcf9a.pdf). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

The accessed primary edition is undated. Omit issued; neither copyright nor an unverified draft date establishes publication.

## Facts

- The remote-link loss or emergency-stop condition de-asserts Master Enable outputs; reassertion requires the unsafe condition to be "acknowledged and corrected" (§6.6, p. 15). Original vendor specification, Rev C, checked 14 October 2026; no operational stop test was run. ^f1

- With the user-computer watchdog enabled, absence of a heartbeat for 500 ms triggers an emergency-stop condition; it is "not safety rated" because it depends on the application layer (§7.3.4, p. 18). Original vendor specification, Rev C, checked 14 October 2026. ^f2

## Views

Attributed to FORT Robotics. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Manufacturer stresses correct drive-system integration so outputs prevent motion. Library note: counterexample to treating every heartbeat as a safety-rated interlock or assuming every missing command causes a stop. Verify actual configuration, link identity, actuator response and restart behavior. An emergency-stop indication alone does not prove safe posture. Do not apply this older VSC manual to Digit 5’s announced architecture or newer FORT products without component/version evidence. No field failure rate or malicious-controller resilience is established here. ^v1

## Summary

The manual distinguishes the safety-remote connection from a watchdog relying on messages sent by the user computer. Loss of the paired remote link or an emergency-stop condition de-asserts the controller’s Master Enable outputs. The specification requires acknowledgment and correction before those outputs can be reasserted, and the system returns to local mode after an emergency-stop condition.

The application heartbeat has a separate configuration and boundary. When enabled, failure to receive the user message within 500 milliseconds raises an emergency-stop condition. The manual expressly says this function is not safety rated because it relies on the application layer. It is disabled by default, so merely having the controller does not show that this particular supervision path is active.

These statements support checking the exact enabled mechanism in an acceptance test. A controller’s safety-oriented name or separate processor does not establish that arbitrary application failure is independently detected and enforced. Configuration, message generation, wiring of enable outputs and restart authorization all matter. The document describes intended behavior and supplies no independent physical stopping-distance measurement or adversarial validation.

This is a concrete control-boundary example: communication loss, application hang, emergency-stop signaling and actual cessation of hazardous motion are related but distinct endpoints. The publicly hosted PDF also repeatedly marks itself confidential and forbids distribution. Its library note should quote only the necessary short excerpts and identify that notice; a full-text copy is unavailable under the document’s restriction.

## Key numbers

- Application-heartbeat timeout: 500 ms.

## Methods and limits

- Vendor design specification; no hardware configuration or stop test.
- Optional non-safety-rated application layer is distinct from the paired remote link.

## Source check

- The PDF repeatedly states "Company Confidential. Do not distribute." Set full-text: unavailable; do not reproduce the manual.
- FORT specifies its own controller; the hosting location does not remove the document’s express restriction.
- The paired safety-remote connection and optional application heartbeat are distinct mechanisms.

## Reproduction notice

"Company Confidential. Do not distribute." No library full text was made.
