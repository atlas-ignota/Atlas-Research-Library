---
type: "source"
author: ["Tan, Rui","Nguyen, Hoang Hai","Foo, Eddy. Y. S.","Yau, David K. Y.","Kalbarczyk, Zbigniew","Iyer, Ravishankar K.","Gooi, Hoay Beng"]
publisher: "IEEE Transactions on Information Forensics and Security"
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
title: "Modeling and Mitigating Impact of False Data Injection Attacks on Automatic Generation Control"
issued: "2017-07"
doi: "10.1109/tifs.2017.2676721"
link: "http://dx.doi.org/10.1109/TIFS.2017.2676721"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
tier: 2
---

# Modeling and Mitigating Impact of False Data Injection Attacks on Automatic Generation Control

**Provenance.** Read the [author manuscript](https://personal.ntu.edu.sg/tanrui/pub/AGC-TIFS.pdf), especially methods, simulation endpoints and physical test. Bib verifies the journal work; page references are manuscript pages.

**Who is behind it.** NTU, Illinois and SUTD/ADSC researchers; Singapore NRF/EMA, A*STAR, DOE and NSF support.

## Facts

- “We stop a simulation once the frequency deviation exceeds the safety region” (Fig.10 caption, p.8). The region is ±0.5 Hz; modeled protective cascades do not follow. As of 2017; original simulation method. ^f1
- The physical system is “equipped with a single generator only” (§VIII, p.14). It has a motor-driven 13.5 kVA generator on a 16-bus, 400 V testbed. Original experiment. ^f2

## Views

- The authors argue AGC feedback can amplify carefully selected false measurements and propose detection/mitigation. No measured fleet-compromise likelihood. ^v1

## Summary

Three-area, 37-bus simulations study shared generation-control manipulation. Physical validation changes measurements inside LabVIEW rather than exploiting a deployed network vulnerability. Experiments stop before damage. These methods establish control effects under assumed access, not simultaneous compromise of many turbines or defeat of their last-line protections.

## Key numbers

- 37 simulated buses; one physical 13.5 kVA generator.

## Methods and limits

Simulation and bounded small-scale experiment; physical turbine represented by a motor.
