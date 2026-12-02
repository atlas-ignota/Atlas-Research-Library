---
type: "source"
kind: "report"
title: "Transmission Relaying – Undesired Blocking"
author: ["North American Electric Reliability Corporation","ReliabilityFirst"]
issued: "2013-04-16"
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/programs/event-analysis/lessons-learned/ll_20130401_transmission_relaying_undesired_blocking.pdf"
report-number: "LL20130401"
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

# Transmission Relaying – Undesired Blocking

## Provenance
Original NERC/ReliabilityFirst anonymized field lesson, read completely. The PDF says April 16, 2013; the catalogue's differing date is not substituted for the document's date. Event date and utility are unstated.

## Who is behind it
ReliabilityFirst supplies an event reconstruction published by NERC. Digital fault records, component testing and elimination/modeling support the explanation, but no underlying files are supplied. The document explicitly does not create Reliability Standard requirements.

## Facts
- All ends of a three-terminal line cleared the initial permanent ground fault at high speed. "When Terminal 1 reclosed, it cleared by a Zone 2 time delay." (p.1, Details). Original field account published 2013-04-16; a received blocking signal delayed the second clearance. ^f1
- A tapped autotransformer remained connected on its high side while its low-side breaker was open. Its ground-source contribution started the blocking carrier, but the breaker-position interlock prevented carrier stop: "This resulted in the carrier signal not being stopped which blocked the remote end from tripping high speed." (pp.1–2). Original reconstructed mechanism, same publication date. ^f2
- Component and functional tests initially found the relays, settings and transceiver proper; the owner subsequently modified Terminal 3 to stop carrier with the low-side breaker open (pp.1–2). Exact action fragment: "stop carrier when the low side breaker is open." Original reported action, not a later measured result. ^f3

## Views
- NERC/ReliabilityFirst recommends checking the sequence of actual operating conditions and preserving directional carrier-stop capability in DCB schemes (p.2). The reasoning is an interaction in an older electromechanical scheme; the event is not evidence of software compromise. ^v1
