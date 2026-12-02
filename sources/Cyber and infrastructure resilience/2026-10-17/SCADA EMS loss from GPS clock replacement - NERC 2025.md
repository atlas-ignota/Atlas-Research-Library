---
type: "source"
kind: "report"
title: "Loss of SCADA/EMS Monitoring and Control – GPS Clock Failure"
author: ["North American Electric Reliability Corporation"]
issued: "2025-03-12"
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/programs/event-analysis/ll20250301_loss_of_scada_ems_monitoring_control_gps_clock_failure.pdf"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid timing dependencies, spoofing and holdover"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
report-number: "LL20250301"
status: "unreviewed"
standing: "noncanonical"
---

# Loss of SCADA/EMS Monitoring and Control – GPS Clock Failure

**Provenance.** Read all three pages of NERC's published lesson, found through its event-analysis index. The event date and entity are unnamed; March 12, 2025 is publication, not a verified incident date.

**Who is behind it.** The electricity reliability organization disseminating an anonymized entity's operational lesson. Useful sector incident evidence, but no underlying logs or operator identity and no independent engineering replication.

## Facts

- Two installed GPS clocks were intended to be redundant, but one was already failed and unreplaced; when the second failed, "initial system functions remained unaffected" despite NTP alarms (p.1). As of the unnamed event; original published incident account. ^f1
- On day 4, staff forced servers to a replacement clock, causing loss of SCADA/EMS monitoring, control and neighboring ICCP connections (pp.1–2). The replacement reported a date "in 2004" after missing the April 2019 GPS week rollover (p.2). Original incident account; not jamming or spoofing. ^f2
- Recovery disconnected the GPS source, used SCADA/EMS servers as "an alternate time source", synchronized/restarted processes and verified control in the field (p.2). As of the event account; implemented recovery. ^f3
- The new four-location GPS/oscillator design was "to be implemented" (p.2), whereas server/network-switch trusted clocks were already configured. Original corrective-action distinction; no oscillator endurance is given. ^f4

## Views

- NERC recommends verifying date as well as time after changes, dependency tests and loss-of-SCADA training. Page 3 expressly says this lesson establishes no new Reliability Standard requirement. ^v1

## Summary

The initial loss of GPS clock service did not itself disable SCADA/EMS. The major disruption came later, when a replacement source with a stale date was forced into use. An intended redundant pair had already become a single point of failure because a prior failed clock had not been replaced.

Operators requested neighboring utilities to watch their transmission system and prepared field personnel for manual monitoring/control. Recovery relied on internally consistent server time, followed by process restarts and field checks. This is evidence that gross date errors and administrative recovery actions can matter even where microsecond precision is not required.

The corrective-action text distinguishes installed changes from a proposed future design. It therefore cannot support an inventory claim that four GPS/holdover clocks were operating. No customer outage, load loss or elapsed recovery duration is reported.

## Key numbers

- Four-day troubleshooting sequence; the replacement clock was 1,024 weeks behind (p.2). This is not a four-day complete SCADA outage.
- Four clock locations are a planned design, not a completed installation count (p.2).

## Methods and limits

Anonymized lesson, no incident timestamp or outage duration. Loss of precision, loss of reference and forced acceptance of a wrong calendar date are separate phases.
