---
type: "source"
kind: "report"
title: "DC Supply and AC Transients"
author: ["North American Electric Reliability Corporation","Northeast Power Coordinating Council"]
issued: "2012-03-06"
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/programs/event-analysis/lessons-learned/ll20120301_dc_supply_and_ac_transients.pdf"
report-number: "LL20120301"
tier: 3
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# DC Supply and AC Transients

## Provenance
Original anonymized NERC/NPCC field lesson, March 6, 2012; read completely from the official PDF after following the station-DC event catalogue. Event dates and utility are undisclosed.

## Who is behind it
NERC publishes NPCC's account of an entity investigation. The account includes the entity's causal finding and the relay manufacturer's mitigation advice, without oscillography or a reproducible test package. It is a field-event lesson, not a binding standard or a cyber experiment.

## Facts
- Several 345-kV circuits tripped unintentionally. During capacitor-bank energization, "a combination of abnormal DC supply and coupling of transients caused the relay inputs to assert leading to the loss of circuits." (p.1, Details). Original account published 2012-03-06; the station's nominal 125-V DC supply fluctuated and an intermittent battery ground was also found. ^f1
- "The entity replaced a faulty battery charger and the DC ground detection units." (p.1, Corrective Actions). The report also says one-cycle delays were added in transfer-trip and breaker-failure paths, based on operational data from three events. Original reported corrective actions as of publication, not verified later effectiveness. ^f2

## Views
- NPCC/NERC advises that AC transients combined with a DC station ground can produce unintended trips (p.1, Lessons Learned). The mechanism demonstrates false operation, rather than loss of trip capability; no malicious software action is alleged. ^v1
