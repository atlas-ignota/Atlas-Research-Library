---
type: "source"
kind: "paper"
title: "Spoofing GPS Receiver Clock Offset of Phasor Measurement Units"
author: ["Jiang, Xichen","Zhang, Jiangmeng","Harding, Brian J.","Makela, Jonathan J.","Dominguez-Garcia, Alejandro D."]
issued: "2013-08"
publisher: "IEEE Transactions on Power Systems"
link: "http://dx.doi.org/10.1109/tpwrs.2013.2240706"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared infrastructure suppliers and fallback capacity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
retracted: false
doi: "10.1109/tpwrs.2013.2240706"
status: unreviewed
standing: noncanonical
---

# Spoofing GPS Receiver Clock Offset of Phasor Measurement Units

**Provenance.** Read the [author-hosted manuscript](https://aledan.ece.illinois.edu/files/2017/04/TPWRS_2013_b.pdf), particularly abstract, attack formulation, stability examples, countermeasures and conclusions. Bibliography helper verifies the journal version; page numbers here are the manuscript's 1–10. The [June 2012 technical-report version](https://smartgrid.illinois.edu/publications/spoofing-gps-receiver-clock-offset-phasor-measurement-units.html) is a version lead, not an independently read experiment.

**Who is behind it.** University of Illinois electrical-engineering researchers, funded in part through TCIPG under DOE award DE-OE0000097. Original analytical research, not an operator incident report.

## Facts

- The contribution is an "optimization problem" for receiver clock error, constrained to keep computed satellite/receiver positions near prior values (abstract and §III, pp.1–6). As of the manuscript underlying the August 2013 article; original model. ^f1
- Four- and seven-visible-satellite cases are tested through "multiple simulations" (conclusions, p.9). Original method; not physical capture of a commercial PMU. ^f2
- A voltage-stability example produces a "false sense of stability" under actual modeled stress (§IV, p.8); another produces a false instability alarm. Original simulation of an estimator, not observed breaker misoperation. ^f3
- Physical implementation is described as "Subsequent experimental work" (p.9). Original statement of future work, preventing the paper's feasibility language from being mislabeled as a laboratory demonstration. ^f4

## Views

- Jiang and colleagues recommend testing receiver-side defenses, including checking ephemeris information and monitoring differences between the independent oscillator and computed GPS time (§V, pp.8–9). They acknowledge that the modeled attack would be detectable by some defenses. ^v1

## Summary

The paper treats data-level manipulation of satellite navigation messages as distinct from simply delaying radio signals. It solves for changes that bias the receiver clock estimate while limiting conspicuous changes in inferred position, then evaluates the resulting phase-error model in voltage-stability calculations.

The value is a concrete analysis of both false alarms and missed detection. The limitations are equally important: the GPS and PMU phase response are modeled, the receiver's actual oscillator discipline is not validated on commercial equipment, and physical demonstration remains future work. Later receiver-aware experiments should therefore be read alongside it before transferring an optimized timing error to an operational protection consequence.

## Key numbers

- Four- and seven-satellite simulation cases (abstract and conclusions). No installed-backup count or measured holdover endurance.

## Methods and limits

Constrained optimization and numerical examples. No over-the-air trial or closed-loop protective-relay test; current commercial detection behavior is outside this historical paper's evidence.
