---
type: "source"
kind: "report"
title: "Substation DC Voltage Alarm Set Points"
author: ["North American Electric Reliability Corporation"]
issued: "2010-04-14"
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/programs/event-analysis/lessons-learned/ll20100405_substation_dc_voltage_alarm_set_points.pdf"
report-number: "LL20100405"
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

# Substation DC Voltage Alarm Set Points

## Provenance
Original NERC anonymized field-event lesson, published April 14, 2010; found through the NERC lessons catalogue and read completely in the publisher PDF. The event date and entity are not disclosed. No identifier requiring a bibliographic lookup.

## Who is behind it
NERC publishes an entity's incident and corrective action for industry learning. Strong direct engineering account but no underlying event logs, battery duty curve, response time or independent investigation is supplied. The lesson expressly creates no new Reliability Standard requirements.

## Facts
- A charger failure at a 230/69-kV substation produced a declining DC supply. The operator received an alarm at 109 V; before intervention the voltage fell below the stated 85-V operating threshold: "All protective relays began to alarm and shut down." (p.1, Details). Original field-event account published 2010-04-14; event date unstated. ^f1
- The same event left "control circuits became nonfunctional" and erroneous SCADA data (p.1, Details). Operators shed load and removed the station from service because its protection zones were unprotected; the source does not report an uncleared fault occurring. Original account, same publication date. ^f2
- The corrective action was entity-specific: "The entity set all dc bus voltage relays to alarm at 125 V" (p.1, Corrective Actions). Original reported action as of publication; this is not a universally required alarm threshold. ^f3

## Views
- NERC recommends setting low-voltage alarms early enough for personnel to respond before DC reaches critical levels (p.1, Lesson Learned). Its rationale is the failed intervention margin in this event; no universal response time or remaining battery duration is calculated. ^v1
