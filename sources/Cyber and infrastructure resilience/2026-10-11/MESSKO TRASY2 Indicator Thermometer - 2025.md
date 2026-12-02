---
type: source
kind: report
title: "MESSKO TRASY2: Indicator Thermometer for Distribution and Power Transformers"
author: ["Maschinenfabrik Reinhausen"]
issued: 2025
publisher: "Maschinenfabrik Reinhausen"
link: "https://www.reinhausen.com/fileadmin/downloadcenter/products/indicators/temperature_monitoring/thermometer/messko_trasy2/flyer/flyer_trasy2_en.pdf"
report-number: "IN11967724/00 EN; F00426600; 05/25"
accessed: 2026-10-11
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# MESSKO TRASY2: Indicator Thermometer for Distribution and Power Transformers

**Provenance.** Four-page manufacturer flyer, edition May 2025. Read the sensing description, options and contact ratings, found through passive transformer thermal-protection searches.

**Who is behind it.** MR/MESSKO sells transformer instruments. Primary product specifications; durability and reliability descriptions are vendor claims.

## Facts
- Pointer thermometers are "systems that function without power with freely adjustable micro-switches" (p. 2). Original manufacturer specification, May 2025, using a fluid-filled sensor and mechanical indication. ^f1
- The contact specification gives "1 … 6 adjustable microswitches" (p. 3), with DC switching ratings. Original specification, same edition; these are contact ratings rather than proof of a complete unpowered trip. ^f2

## Views
- MR describes the system as durable and reliable; no independent lifetime or cyber test is supplied. ^v1

## Summary
The flyer establishes that passive local temperature sensing and adjustable contact outputs remain in a manufacturer's product offering. Optional thermal-image and remote-transmission modules are separate parts of the system. The winding-temperature image employs additional equipment rather than directly measuring every winding hot spot.

**Library interpretation:** this is a concrete procurement lead for a physical thermal threshold. It does not establish that the installed contact acts directly on a breaker, that trip energy is independent, or that it responds quickly enough to every proposed transformer-damage pathway. Oil-temperature, winding-image and pressure devices should be evaluated for the particular hazard.

An installation that uses these contacts only as digital-controller inputs may have different assurance properties from one with a controlling hardwired trip. A specification should identify the accessory modules, physical adjustment, bypass arrangement, contact duty, power dependencies and final trip route. Optional telemetry need not determine the trip decision, but the complete circuit must show that separation.

No stock, production capacity, price or current installed quantity was obtained. The useful result is documented availability of a passive sensing/contact component, leaving supplier qualification and site-level protection evidence as separate tasks. Manufacturer permission to change delivered specifications also argues for checking the exact ordered version.

## Key numbers
- May 2025 edition; 1–6 adjustable microswitches.
- No installed cost or fleet count.

## Methods and limits
Product flyer, not a supplier quotation or complete protective scheme. Thermal-image and optional transmission architecture need exact configuration review; unpowered sensing does not imply unpowered breaker actuation.
