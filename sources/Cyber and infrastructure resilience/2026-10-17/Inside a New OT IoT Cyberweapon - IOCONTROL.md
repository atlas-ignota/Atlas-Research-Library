---
type: source
kind: post
title: "Inside a New OT/IoT Cyberweapon: IOCONTROL"
author: ["Claroty Team82"]
issued: 2024-12-10
publisher: "Claroty"
link: "https://www.claroty.com/team82/research/inside-a-new-ot-iot-cyber-weapon-iocontrol"
accessed: 2026-10-17
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial cyberattacks and manual service continuity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Inside a New OT/IoT Cyberweapon: IOCONTROL

**Provenance.** Original malware analysis found through router-attack citations. Read executive, target/device context, dynamic-analysis approach and summary. PDF report and blog crossposts are versions of this work.

**Who is behind it.** OT-security vendor with direct sample analysis but incomplete incident forensics; nation-state attribution is its assessment.

## Facts

- Analyzed sample came from a "Gasboy fuel control system"; initial deployment method is "yet unclear" (Orpak Fuel System as a Target). As of December 10, 2024; original sample analysis, not proof of a cellular-router entry point. ^f1
- Team82 names "Teltonika" among affected vendors, but its analyzed binary targets Gasboy/Orpak and supports command execution, persistence and scanning (Executive; Summary). Same date; original technical analysis and broader attributed campaign claim, without per-vendor compromise totals. ^f2

## Views

- Team82 assesses a nation-state cyberweapon targeting civilian infrastructure (Executive Summary). The sample supports malware functionality; the broader actor/victim claims are not independently tested here. ^v1
