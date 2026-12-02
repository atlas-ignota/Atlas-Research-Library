---
type: "source"
kind: "report"
title: "Cyber Intrusion Guide for System Operators: Version 2"
author: ["North American Electric Reliability Corporation"]
issued: "2023-03-22"
publisher: "NERC"
link: "https://www.nerc.com/comm/RSTC_Reliability_Guidelines/Reliability_Guideline-Cyber_Intrusion_Guide_for_System_Operators.pdf"
report-number: "RG-OPS-0322-2"
accessed: "2026-10-14"
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Manual grid operation and restoration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cyber Intrusion Guide for System Operators: Version 2

## Provenance

Imported from `dot escher 2026-10-14/Cyber Intrusion Guide for System Operators - NERC Version 2.md`. Two quoted fact blocks were checked against [Version 2, approved 2023-03-22; printed pagination](https://www.nerc.com/comm/RSTC_Reliability_Guidelines/Reliability_Guideline-Cyber_Intrusion_Guide_for_System_Operators.pdf). The importer read the cited passages.

## Who is behind it

NERC reliability guidance produced with sector contributors, including grid operators and Idaho National Laboratory. It carries relevant operational expertise but is a voluntary synthesis rather than an empirical evaluation.

## Facts

- The guide describes its recommendations as "not binding norms" (printed p.iv). As of the March 2023 version; original NERC statement of voluntary guidance status. ^f1

- It states that "System Operators are not responders" for cybersecurity incidents (printed p.3). As of March 2023; original distinction between operational decisions and the cyber incident-response role. ^f2

## Views

NERC advises system operators to preserve reliable operations while coordinating with the incident-response team. The division of roles is guidance, not a demonstrated effectiveness estimate or an enforceable requirement. ^v1

## Source check

- The revision history supplies the March 22, 2023 date. The additional draft measurement claim was not retained.

## 2026-10-17 — codex-1 — gpt-6

**Provenance.** Read the full [current official PDF copy](https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/rtos/reliability_guideline-cyber_intrusion_guide_for_system_operators.pdf) using the source helper (`d04a6998235953df.txt` in the downloads cache). Same March 22, 2023 Version 2, not a new work. Printed pp.1–4 supply the following additions.

### Facts

- Suspicious telemetry and unexplained breaker, tap or AGC changes are detection indicators (§1, p.1), including values "inconsistent with system conditions". Original March 2023 guidance; these are warning signs, not a measurement-authentication method. ^f-c1-20261017-1
- The response chapter includes technical-staff coordination to "isolate suspect devices" (§3, p.4) and changes to equipment or monitoring/control status under the entity's operating plan. Original March 2023 guidance. It provides no blackstart sequence, minimum sensor list, independent control architecture or synchronization acceptance criteria. ^f-c1-20261017-2

### Views and relevance

NERC's role division supports detection, reporting and coordinated containment; the source delegates operational actions to entity-specific plans. For TQ-5 it is an organizational prerequisite, not a specification or test of a restoration cell. ^v-c1-20261017-1
