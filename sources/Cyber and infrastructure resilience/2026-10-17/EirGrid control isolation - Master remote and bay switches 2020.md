---
type: source
kind: standard
title: "110/220/400 kV Control, Protection and Metering"
author: ["EirGrid"]
issued: 2020-12-22
publisher: "EirGrid"
link: "https://www.eirgrid.ie/sites/default/files/publications/Control-Protection-and-Metering-Functional-Specification.pdf"
report-number: "XDS-GFS-06-001-R2"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 110/220/400 kV Control, Protection and Metering

**Provenance.** Operator specification found through local/remote-switch searches. Read §§1.2, 4–5 and 8; visually checked cover and pp.19,34. Original cms.eirgrid.ie URL redirects to eirgrid.ie. No full text: p.1 prohibits reproduction without permission, beginning "No part of this work may be modified or reproduced or copied".

**Who is behind it.** Ireland's transmission operator specifies connection designs; requirements do not establish fleet compliance.

## Facts

- The RTU master switch interrupts both poles of the "command supply", leaving its command terminals unpowered (§5.1.1,p.19). As of December 2020; original specified capability. ^f1
- The SCS physical selector instead blocks upstream commands "via software" (same page). Original specified capability, same date. ^f2
- At RTU bay level, local operation remains possible; protection tripping and "reclosing are not disabled" (§5.3.1.1,p.34). Original design requirement, same date. ^f3
- Bay indications and alarms "remain available"; the master switch likewise preserves remote indications, alarms and measurements (pp.19,34). Original requirement, same date. ^f4

## Views

- EirGrid frames bay isolation as personnel protection during maintenance/testing, rather than a tested cyber response (p.34). ^v1

## Summary

Command blocking can preserve telemetry. A physical handle does not establish independence from compromised software.

## Key numbers

- Two-pole RTU interruption; no isolation latency or price supplied.

## Methods and limits

Design specification, neither exercise nor incident. No demonstrated resistance to malicious firmware or alternative protection-command paths.
