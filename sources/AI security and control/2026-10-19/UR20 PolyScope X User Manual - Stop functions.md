---
type: "source"
accessed: "2026-10-19"
areas: ["AI security and control"]
topics: ["Machinery stopping and functional safety standards"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "UR20 PolyScope X User Manual — Software 10.6, document version 10.7.281"
author: ["Universal Robots A/S"]
publisher: "Universal Robots"
link: "https://www.universal-robots.com/manuals/EN/PDF/SW10_6/user-manual-UR20-PolyX-PDF_online/718-914-00_UR20%20PolyScope%20X_User_Manual_en_Global.pdf"
tier: 2
---

# UR20 PolyScope X User Manual — stop functions

**Provenance.** Official manual's safety-function tables, footnotes, glossary and notice read; numerical rows visually checked. Final leaf identifies software 10.6/document 10.7.281. No issue date established; copyright 2009–2024 is not an issue date. Current [UR12e SW10.15 stop-category page](https://www.universal-robots.com/manuals/EN/HTML/SW10_15/Content/prod-usr-man/complianceUR12e/H_g5_sections/safetyFunctionsAndinterfaces/stop_categories.htm) is another product/version reference, not evidence of unchanged certification.

**Who is behind it.** Robot manufacturer describing its own functions and integration requirements; commercial stake. This is vendor safety documentation, not field reliability evidence or a laboratory certificate read independently.

## Facts

- Safety functions/I/O are rated "PLd Category 3" with each function PFHD <1.8×10^-7 (§19, p.122). As of this version/access 2026-10-19; original manufacturer rating, a calculated/certification parameter, not observed failures/hour. ^f1
- SF1 emergency stop uses "Category 1 stop"; joint standstill precedes removal of actuator/tool-I/O power (§19, p.122). As of version; original implementation description. ^f2
- SF2 safeguard stop uses category 2/SS2; tool I/O remain unaffected. Integrated ratings add external-device PFHD to robot-function PFHD (§19, pp.122–123): "overall architecture". As of version; original integration instruction. ^f3
- Pendant validation means actuating the button and checking an emergency stop results: "press the Pendant Estop pushbutton" (§19, footnote 2, p.128). As of version; functional check, not rare-failure measurement. ^f4

## Views

- Manufacturer recommends using the stop-time/distance safety functions for application safety distances (footnote 4, p.128). No measured performance population is given here. ^v1

## Summary

The manual keeps stop category, architectural category and PL separate. Emergency stopping is controlled deceleration followed by power removal; safeguarding can retain drive power under monitored standstill. Category 3 concerns tolerance of a single fault (glossary, p.156), not a third stop behavior. The PFHD rating covers the robot's function; the integrator must account for connected protective equipment and the installation's architecture. A button test checks the connection and functional response while the claimed reliability requires wider design evidence.

## Key numbers

- PL d/Category 3, function PFHD <1.8×10^-7 (p.122). Table SF1/SF2 cells display 1.8E-07; surrounding prose uses less-than. Hourly interpretation follows the ISO 13849 PFH metric; the cell itself does not print a time unit.

## Methods and limits

Read manufacturer documentation, not its certification report. No field failure denominator. Footnote 3 gives the simplified 0/1 emergency-stop rule; [[Electrical equipment of machines - ISSA Juehling 2022]] separately explains the IEC exception.

