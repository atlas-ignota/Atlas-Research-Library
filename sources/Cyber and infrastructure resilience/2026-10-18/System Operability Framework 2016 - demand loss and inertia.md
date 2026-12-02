---
type: "source"
kind: "report"
title: "System Operability Framework - November 2016"
author: ["National Grid"]
issued: "2016-11"
publisher: "National Grid"
link: "https://www.neso.energy/document/63476/download"
tier: 2
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# System Operability Framework - November 2016

**Provenance.** Read printed p.89 and associated demand-loss context; visually checked Figure 3.21 in the 192-page operator PDF. Found through the REV/operator trail. No full text: the p.189 notice reserves rights and prohibits reproduction "without the written permission of National Grid" except under copyright law.

**Who is behind it.** GB system operator's original operability framework. An authoritative historical assessment of that grid's requirements; it is not a 2026 readiness assessment.

## Facts

- For "a loss of demand of 1000MW", the report models frequency rising 50.1 to 50.5 Hz in four seconds at 200 GVA·s inertia, versus two seconds at 100 GVA·s (p.89). Figure 3.21 specifies 20 GW transmission demand: 1,000 / 20,000 MW = 5% (analyst calculation). Original illustrative model, November 2016, without frequency response; this is containment time, not demonstrated safe absorption. ^f1
- The chart is explicitly "Unmitigated frequency containment time" (Figure 3.21, p.89). Response provision is therefore a separate condition from the plotted inertial trajectory. Original operator model, 2016. ^f2

## Views

- National Grid argues falling inertia reduces the time available for effective frequency response. The example shows why a load-step assessment needs inertia and response speed, not merely a national percentage. ^v1

## Summary

This source supplies a direct operator-owned numerical anchor for demand loss. A five-percent load removal has very different containment times under two inertia assumptions. Its unmitigated curves must not be described as actual system response with services deployed, or as a present cyberattack threshold. It complements the newer REV discussion and the library's Sandia simulations, which use different grids and assumptions.

## Key numbers

1,000 MW demand loss / 20,000 MW transmission demand; 200 versus 100 GVA·s; four versus two seconds: f1-f2.

## Methods and limits

Historical illustrative frequency model and operator planning analysis. No compromised consumer-device fleet, contemporary reserve procurement or universal safe envelope.
