---
type: "source"
kind: "standard"
title: "PJM Manual 13: Emergency Operations — Revision 98, Attachment O: Emergency Use of Back-up Generators"
author: ["PJM Interconnection"]
issued: "2026-06-24"
publisher: "PJM"
link: "https://www.pjm.com/-/media/DotCom/documents/manuals/m13.pdf"
accessed: "2026-10-15"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# PJM Manual 13: Emergency Operations — Revision 98, Attachment O: Emergency Use of Back-up Generators

**Provenance.** Official live Manual 13 fetched October 15, identified as revision 98 effective June 24, 2026. Attachment O pp.189–194 and general crisis voice-validation passage p.83 read; the rest is archived without claiming a fresh full-manual review.

**Who is behind it.** PJM's operating procedures for its dispatchers and transmission/distribution members. It is authoritative about published procedure, not an independent audit of members' implementation.

## Facts

- Attachment O is contingent on a DOE §202(c) order "in effect" and follows specified emergency measures and exhausted generation/load-management options (p.189). As of June 24 edition retrieved October 15; original procedure. ^f1
- PJM Dispatch sends the instruction via ALL-CALL to TOs, which coordinate with EDCs/LSEs and customers to transfer to backup generation "within 15 minutes of the PJM ALL-CALL" (p.190). As of edition; original obligation, not measured completion latency. ^f2
- PJM selects deficient/impacted zones using EMS calculations and communicates requested MW; restoration is "incrementally based on MW amount" (p.192). As of edition; original procedure. ^f3
- The general sabotage/terrorism section recommends that an operator unfamiliar with a caller "call back to the entity" or use organizational validation (p.83). As of edition; original crisis-security procedure, not switch-specific assurance. ^f4

## Views

- The procedure favors coordinated zone-specific action and incremental restoration to preserve reliability (Attachment O). This is a supply-transfer measure, compatible with continuing computation on backup, rather than a requirement to stop servers. ^v1

## Summary

Attachment O gives a comparatively explicit instruction chain for using large customers' backup supplies during a grid emergency. PJM must first obtain a DOE emergency order authorizing the action. It communicates to transmission owners, which coordinate with distribution companies and load-serving entities to reach the customer. The action's response window is 15 minutes from PJM's ALL-CALL. A warning prepares the organizations and facilities; the actual action is a separate instruction.

The procedure contains both capacity and transmission-emergency variants. PJM uses its EMS to identify the zones that need relief and the MW amount to request. It prioritizes load that can transfer within the response window in the affected or capacity-short zone, and coordinates cessation of backup operation when conditions improve. Restoration proceeds in controlled MW increments to avoid creating a new reliability problem.

These details are more informative than describing a single centralized switch. Several organizations relay the instruction and a facility performs a supply transfer; the published manual does not demonstrate that PJM can actuate every customer's breaker directly. It also does not show that a transfer interrupts computation. In fact, using a functioning backup supply can preserve the customer's service while relieving the grid.

The manual separately recommends call-back or other voice validation during terrorism-related crisis response. That is a relevant safeguard against a false directive, but it is not proof that every backup-transfer command is cryptographically protected, that customer controls have passed security tests, or that adversarial switching has been exercised. Those remain implementation questions.

## Key numbers

- 15-minute backup response after PJM ALL-CALL: pp.189–193, f2.
- Revision 98, effective June 24, 2026; no demonstrated response-time sample or switch-test success rate supplied.

## Methods and limits

Attachment O and one general security passage read directly; workflow arrows/figure labels are in text extraction, while diagram geometry is not reproduced. DOE authority is time/event-specific. No public contract or equipment interface for a named participating data center was reviewed.
