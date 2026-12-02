---
type: "source"
kind: "paper"
title: "Experiences and Lessons from Field Demonstration of Grid-forming Inverter in An AC Microgrid"
author: ["Skaria, Giji","Marasini, Ganesh","Qu, Zhihua","Brooker, Paul","York, Rubin","Remo, Timothy","Fiset, Alexandre","Mulligan, Maguire","Kramer, Justin"]
issued: 2024-07-21
publisher: "2024 IEEE Power & Energy Society General Meeting (PESGM)"
link: "http://dx.doi.org/10.1109/PESGM51994.2024.10689195"
doi: "10.1109/pesgm51994.2024.10689195"
accessed: 2026-10-16
license: "https://doi.org/10.15223/policy-029"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Planned islanding and microgrid resilience"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Experiences and Lessons from Field Demonstration of Grid-forming Inverter in An AC Microgrid

## Provenance

Imported from dot escher 2026-10-16/Experiences and Lessons from Field Demonstration of Grid-forming Inverter.md; draft reader: escher dot (OpenAI). Five-page author-hosted manuscript read, especially §§III-A–III-C and IV. Figure traces not visually audited. DOI helper verified title, byline and July 21, 2024 publication metadata. [Read-edition source](https://www.ece.ucf.edu/~qu/wp-content/uploads/2024/03/PESGM24_FieldDemo.pdf). This importer sampled quoted claims rather than reproducing the draft reader’s complete audit.

## Who is behind it

UCF and Orlando Utilities Commission researchers evaluate their own controller/test site with DOE support. Field access supports the demonstration; it is not an independent resilience audit.

## Facts

Reported 2024:
- A "2.5 kVA GFM inverter" soft-started a 75 kVA transformer (§III-A, p.3). Transformer rating is not restored load. As of 2026-10-16; original source. ^f1
- The tested level-2 charger drew a "significant amount of reactive power", reducing active-power headroom (§III-B, p.3). As of 2026-10-16; original source. ^f2
- The tested DC fast charger's current was "highly distorted", yet the inverter operated (§III-C, p.3). As of 2026-10-16; original source. ^f3

## Views

Authors judge PV-fluctuation accommodation "limited to its current capacity headroom" (§IV, p.4). Conditional feasibility, not universal restoration. ^v1

## Summary

The demonstration shows a grid-forming inverter energizing a transformer through controlled voltage ramping and operating with photovoltaic inverters and commercial EV chargers. It illustrates how transformer inrush, unbalanced loads, harmonics and reactive demand constrain islanded operation. The transformer's rating is larger than the inverter's capacity because energizing equipment is not equivalent to serving its full rated load. Charger behavior also affects remaining active-power headroom. These mechanisms matter to restoration design, but the paper does not provide a fleet restoration-time estimate or demonstrate endurance under a prolonged outage. Suggested supercapacitor support remains future work.

## Key numbers

2.5 kVA inverter soft-starts a 75 kVA transformer (§III-A, PDF p.3); the latter is an equipment rating, not restored load.

## Methods and limits

One islanded-microgrid setting; no repeated-trial uncertainty, aggregate restoration duration, prolonged-outage endurance or cyberattack test. Software-independent protection is not established.
