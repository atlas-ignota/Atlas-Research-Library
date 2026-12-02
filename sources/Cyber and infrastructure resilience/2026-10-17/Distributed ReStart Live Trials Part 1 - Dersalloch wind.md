---
type: "source"
kind: "report"
title: "Power Engineering and Trials: Demonstration of Black Start from DERs (Live Trials Report), Part 1"
author: ["National Grid Electricity System Operator","SP Energy Networks","TNEI"]
issued: "2021-12"
publisher: "National Grid ESO"
link: "https://www.neso.energy/document/226951/download"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Planned islanding and microgrid resilience"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Power Engineering and Trials: Demonstration of Black Start from DERs (Live Trials Report), Part 1

## Provenance
Official project report. Read Dersalloch section pp.76–89, manual-trial scope p.12 and hydro auxiliary supply p.25. Dersalloch was separately funded, reported as complementary work.

## Who is behind it
ESO/SPEN/TNEI report operator/OEM trials, including ScottishPower Renewables and Siemens Gamesa.

## Facts
Original October 2020 wind-field-test account:
- Four turbines received the grid-forming algorithm; "external 125 kVA diesel gensets" powered their auxiliaries (p.76). ^f1
- A "14.25 s" voltage ramp energised equipment including 90 MVA and 240 MVA transformers through 275 kV, plus approximately 10 km circuit (pp.76,85). ^f2
- Auxiliary fault mitigation retained "LV back-up supply" from the local distribution network (p.77); scope is not fully specified. ^f3
- Staff used "real-time communication channels" and manual emergency trips along the network (p.77). ^f4
- Resynchronisation adjusted wind-park setpoints and used a "sync check relay" (p.83). ^f5
- The broader trial programme was "on a manual basis"; its prototype DRZ controller was not live-tested at this stage (p.12). ^f6

## Views
Partners regard wind-led restoration as feasible with technical modifications; their conclusions remain conditional on protection and auxiliary arrangements (pp.88–89). ^v1

## Summary
Real network energisation from modified wind converters, retaining diesel, local-grid auxiliaries and operating personnel.

## Key numbers
Four turbines; 14.25-second voltage ramp, not a complete restart clock.

## Methods and limits
No customer-restoration size/time, telecommunications-loss exercise or firmware-integrity demonstration. Later automation belongs to [[Distributed ReStart Live Trials Part 3 - Redhouse battery]].
