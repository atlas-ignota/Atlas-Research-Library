---
type: "source"
author: ["Miles, Andrew G.","Bainy, Rômulo G.","Bean, Kendall","Johnson, Brian K.","Roberson, Dakota","Nuqui, Reynaldo"]
publisher: "2023 Resilience Week (RWS)"
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Forced Power Systems Oscillations Due to Cyberattacks: Threats, Detection and Partial Mitigation"
issued: "2023-11-27"
doi: "10.1109/rws58133.2023.10284613"
link: "http://dx.doi.org/10.1109/RWS58133.2023.10284613"
license: "https://doi.org/10.15223/policy-029"
tier: 2
---

# Forced Power Systems Oscillations Due to Cyberattacks: Threats, Detection and Partial Mitigation

**Provenance.** Read [OSTI's original PDF](https://www.osti.gov/servlets/purl/2223091); bib verified. Each page carries “Authorized licensed use limited to: Hitachi Energy.” No full text made.

**Who is behind it.** University of Alaska, University of Idaho and Hitachi Energy researchers; DOE agreement DE-OE0000897.

## Facts

- In one RTDS experiment, “the governor was targeted, and its reference signals were spoofed.” (§IV-C, PDF p.5). As of 2023; original real-time simulation, not a vendor governor exploit. ^f1

## Views

- The authors find SVC damping less effective for mechanically driven governor oscillations than excitation-induced oscillations, because reactive compensation couples less directly to the disturbance (§IV). No fleet-wide failure probability. ^v1

## Summary

A modified IEEE12 network contains four modeled hydro generators and a wind equivalent. Separate excitation/governor attacks target the same single generator and induce wider oscillations. Access to measurements/reference signals is assumed. Detection and damping partially reduce the effects. The paper does not demonstrate turbine damage, many-controller compromise or bypass of independently configured overspeed trips.

## Key numbers

- Four hydro generators in the model; one generator targeted per studied attack.

## Methods and limits

RTDS modeling; plant-platform exploits and final safety-chain behavior untested.
