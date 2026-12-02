---
type: "source"
accessed: 2026-10-12
areas: ["Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Motor-drive unit TAPMOTION ED: Operating Instructions"
author: ["Maschinenfabrik Reinhausen GmbH"]
issued: 2020
publisher: "Maschinenfabrik Reinhausen GmbH"
link: "https://www.reinhausen.com/fileadmin/downloadcenter/products/drives/tapmotion_ed/ba/bal_1800138_08_001_en.pdf"
report-number: "1800138/08 EN"
tier: 2
bib: "page"
---

# Motor-drive unit TAPMOTION ED: Operating Instructions

**Provenance.** OEM manual; read §§3.2, 3.5, 6.2.2 and 9.3. Found while checking tap-changer runaway claims.

**Who is behind it.** Major tap-changer manufacturer documenting its own drive, not independent destructive testing.

**Reproduction notice.** Dissemination/reproduction "strictly prohibited unless expressly permitted" (p. 2); no full text made.

## Facts
- Operation is "always completed regardless of any other control pulses" (§3.2, p. 16); subsequent operation waits for controls to reset. Original 2020 specification. ^f1
- Includes "End stop device (mechanical and electric)" (§3.5, p. 21); commissioning tests verify blocking (§6.2.2, pp. 40–41). ^f2
- Selected drive parts require replacement every "1 million" operations (§9.3, p. 51). Maintenance interval, not destruction threshold. ^f3

## Views
- Library inference: overtravel and overlapping command sequences are constrained in this design; accumulated cycling remains unassessed. ^v1

## Summary
This manual narrows the generalized tap-changer threat. Remote commands do not have unrestricted authority over travel or operation completion. The specification provides no cyber endurance test or proof of safe operation throughout prolonged power denial.

**Library interpretation:** separate travel limits, completion of a step, electrical stress and cumulative wear. Qualify drive and diverter separately; avoid deriving a rapid-destruction timeline from maintenance counts.

## Key numbers
- One million operations: selected drive components, f3; not complete LTC lifetime.

## Methods and limits
OEM specification and commissioning procedure; exact installation and bypass wiring remain unknown.
