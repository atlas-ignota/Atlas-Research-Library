---
type: source
kind: webpage
title: "800 Series Turbine Modules"
author: ["ABB"]
publisher: "ABB"
link: "https://new.abb.com/power-generation/segments/turbine-control/turbine-specialty-modules/800-series-turbine-modules"
accessed: 2026-10-17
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

# 800 Series Turbine Modules

**Provenance.** Recovered from prompt 64 report; read original vendor architecture page. Undated; no DOI. Distinct from held Symphony Plus catalogue.

**Who is behind it.** ABB markets its own turbine products. Deployment, acceptance and speed claims are vendor claims without underlying tests here.

## Facts

- Modules can use "standalone configurations with hardwired signals as the only interface" (800 Series turbine modules). As of 2026-10-17; original vendor architecture description. ^f1
- Standalones are "configured using a PC-based application called Turbine Automation Power Tools" (same paragraph). Same date; original description of configuration authority. ^f2

## Views

- ABB claims functional independence from the DCS improves reliability. Library reading: hardwired operational interfaces do not make configurable module logic immutable. ^v1

## Summary

The family includes valve positioning, turbine protection and synchronization. It can integrate into a Profibus-capable DCS or run standalone. Integrated configuration uses DCS engineering/HMI; standalone configuration uses PC software. Neither configuration description establishes an installed plant's trip-chain independence, write permissions or resistance to a hostile controller.

## Key numbers

No measured performance values retained.

## Methods and limits

Product architecture description; no independent attack, plant wiring inspection or installed-fleet denominator.
