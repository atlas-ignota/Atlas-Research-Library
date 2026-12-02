---
type: topic
title: "Turbine protection and digital control dependencies"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Turbine protection and digital control dependencies

**Scope.** Turbine governor/control authority, overspeed trip modules and vendor-described safety-controller separation. [[Software-independent grid protection]] covers the broader survivability objective; [[Industrial safety-system compromise, bypasses and independence]] covers broader safety-system attacks; [[ICS vulnerability disclosure to deployed fix]] covers fixes.

**Read this first.** This organizes existing library reading notes; their edition, reading and attribution limits apply. This pass does not newly verify the primary publications.

## Overview

- **Vendor independence claims name particular boundaries.** ProTech-GII describes three modules; ABB names independence from a Bridge Controller. Neither is a whole-plant hostile-control qualification. [Woodward f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/ProTech-GII%20Overspeed%20Protection%20Device%20-%20Woodward%202020.md) [ABB f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Symphony%20Plus%20Product%20Catalog%20-%20ABB%202026.md)
- **Safety and ordinary automation can share a host.** Siemens permits coexistence in an Automation Server. [Siemens f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/SPPA-T3000%20System%20Overview%20-%20Siemens%202008.md)
- **Control vulnerabilities and protection defeat require separate evidence.** Wind start/stop access and Woodward governor exposure identify control surfaces, without proving all separate trips fail. [Turbine analysis f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/What%20it%20feels%20like%20for%20a%20turbine%20-%20Kaspersky%202020.md) [GE f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Urgent11%20in%20Woodward%20505D%20Steam%20Turbine%20Governors%20-%20GE%202019.md)

## Facts

- Woodward's ProTech-GII manual describes three independent modules and independent or two-out-of-three voted outputs. Module redundancy alone does not establish independence of the complete plant trip path. [ProTech-GII f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/ProTech-GII%20Overspeed%20Protection%20Device%20-%20Woodward%202020.md)
- Siemens' SPPA-T3000 overview permits standard automation and safety engineering in the same Automation Server, identifying a shared hosting possibility. [SPPA-T3000 overview f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/SPPA-T3000%20System%20Overview%20-%20Siemens%202008.md)
- ABB's Symphony Plus catalogue describes SPTPS13 electronic overspeed protection as independent of the Bridge Controller; this is a specified controller boundary rather than proof against every shared dependency. [ABB catalogue f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Symphony%20Plus%20Product%20Catalog%20-%20ABB%202026.md)
- The wind-turbine security analysis studies a system able to start, stop and control power output; those functions identify an operational control surface, without establishing complete protective defeat. [What it feels like for a turbine f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/What%20it%20feels%20like%20for%20a%20turbine%20-%20Kaspersky%202020.md)
- GE's Urgent/11 notice identifies Woodward 505D equipment in a supplied steam-turbine governor. A governor vulnerability does not by itself show defeat of a separate overspeed trip. [GE Woodward notice f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Urgent11%20in%20Woodward%20505D%20Steam%20Turbine%20Governors%20-%20GE%202019.md)

## Views

## Contradictions

## Key numbers

Numbers remain attached to their dated source and population above.

## Open questions

No dedicated existing Q-note was identified in this organizing pass.

## Gaps

The sources do not establish complete independence of sensing, configuration, supplies, actuators and safe-rundown support under coordinated compromise.

## Sources
- [ProTech-GII Overspeed Protection Device: Installation and Operation Manual](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/ProTech-GII%20Overspeed%20Protection%20Device%20-%20Woodward%202020.md) · tier 1 · report · 2020
- [SPPA-T3000 System Overview](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/SPPA-T3000%20System%20Overview%20-%20Siemens%202008.md) · tier 1 · report · 2008
- [ABB Ability™ Symphony® Plus Product Catalog](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Symphony%20Plus%20Product%20Catalog%20-%20ABB%202026.md) · tier 1 · report · 2026
- [Multiple IP vulnerabilities “Urgent/11” in 505D Woodward equipment](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Urgent11%20in%20Woodward%20505D%20Steam%20Turbine%20Governors%20-%20GE%202019.md) · tier 2 · report · 2019
- [What it feels like for a turbine](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/What%20it%20feels%20like%20for%20a%20turbine%20-%20Kaspersky%202020.md) · tier 2 · report · 2020
