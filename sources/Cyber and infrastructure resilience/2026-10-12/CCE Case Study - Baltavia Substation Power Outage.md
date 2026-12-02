---
type: "source"
accessed: 2026-10-12
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "CCE Case Study: Baltavia Substation Power Outage"
author: ["Idaho National Laboratory Cybercore Integration Center"]
issued: 2020-07-21
publisher: "Idaho National Laboratory"
link: "https://inldigitallibrary.inl.gov/content/uploads/50/2026/04/Sort_26135.pdf"
report-number: "INL-EXT-20-58092 Rev 002"
tier: 1
bib: "page"
---

# CCE Case Study: Baltavia Substation Power Outage

**Provenance.** INL's public CCE exercise; read introduction and printed pp. 6, 33, 39, 43–44. Older URL: https://inldigitallibrary.inl.gov/sites/sti/sti/Sort_26135.pdf .

**Who is behind it.** DOE-sponsored laboratory teaching consequence-based engineering, not reporting an incident or test.

## Facts
- It is explicitly a "work of fiction" (p. 3 disclaimer), with equipment features altered for teaching. Original exercise, July 2020. ^f1
- Its hypothesized depleted-DC outcome includes "damage on individual battery cells" (p. 39). Scenario assertion, not measured damage. ^f2

## Views
- INL recommends "Battery Management System Network Isolation and Hardwired I/O" (p. 43), independent monitoring, and an AC supply upstream of locally controlled switches (p. 44). Engineering recommendations; no measured confidence. ^v1

## Summary
Programmable station-power management can undermine protection, communications and breaker actuation together. This case supplies a concrete design-review rationale for station DC as a separate family. It does not prove a particular commercial battery controller is vulnerable.

**Library interpretation:** inventory power dependencies alongside protection functions. An alarm is a detection measure; the survivability claim needs continued trip energy and an available final actuator. Separate battery-cell damage from recoverable discharge and unavailable controls.

## Key numbers
- July 21, 2020 revision; no measured damage threshold or restoration distribution.

## Methods and limits
Fictional worked CCE analysis. Its resemblance to Ukraine does not make its battery-damage outcome a documented Ukrainian event.
