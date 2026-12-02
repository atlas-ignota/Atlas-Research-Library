---
type: source
kind: standard
title: "EOP-008-2 — Loss of Control Center Functionality"
author: ["North American Electric Reliability Corporation"]
issued: 2017
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/pa/Stand/Reliability%20Standards/EOP-008-2.pdf"
report-number: "EOP-008-2"
accessed: 2026-10-11
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Manual grid operation and restoration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# EOP-008-2 — Loss of Control Center Functionality

**Provenance.** Read official NERC requirements and history; PDF prints adoption 2017-07-09 and FERC approval 2018-01-18.

**Who is behind it.** NERC standard, not a survey or attack demonstration.

## Facts

- Backup plans specify communications, situational-awareness tools, data exchange, "Power source(s)" and "Physical and cyber security" (R1.2, p.1). Original requirement, 2017. ^f1
- Primary and backup functionality "do not depend on each other" (R6, p.3). Original functional-independence requirement, same date. ^f2
- Annual tests demonstrate "two continuous hours" of backup operation (R7, p.3). Original requirement, same date. ^f3

## Views

- NERC requires continuity of control-center functions; no claim that backup installations survive every coordinated attack. ^v1

## Summary

RCs need staffed backup facilities; BAs/TOPs need compliant monitoring and control. Library inference: functional independence is an existing foundation, but shared vulnerabilities still require explicit adversarial evaluation. A successful failover test does not measure manual blackstart with both systems lost.

## Key numbers

- Full backup implementation within two hours (R1.5); annual review/testing.

## Methods and limits

Normative minimum with tertiary-backup exceptions, not nationwide endurance evidence.
