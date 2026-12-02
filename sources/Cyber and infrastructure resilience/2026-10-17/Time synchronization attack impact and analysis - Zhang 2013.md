---
type: "source"
kind: "paper"
title: "Time Synchronization Attack in Smart Grid: Impact and Analysis"
author: ["Zhang, Zhenghao","Gong, Shuping","Dimitrovski, Aleksandar D.","Li, Husheng"]
issued: "2013-03"
publisher: "IEEE Transactions on Smart Grid"
link: "http://dx.doi.org/10.1109/TSG.2012.2227342"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid timing dependencies, spoofing and holdover"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
retracted: false
doi: "10.1109/tsg.2012.2227342"
arxiv: "1204.0459"
status: "unreviewed"
standing: "noncanonical"
---

# Time Synchronization Attack in Smart Grid: Impact and Analysis

**Provenance.** Read the [April 2012 arXiv preprint, Part I: Impact and Analysis](https://arxiv.org/abs/1204.0459), especially §§II–V and conclusions. Bibliography helper verifies the March 2013 journal article; all page references and numerical findings here describe the preprint, not an independently checked journal revision.

**Who is behind it.** University of Tennessee researchers and an Oak Ridge National Laboratory researcher; NSF grant ECCS-0901425 is acknowledged. This is an analytical security paper, not utility incident reporting.

## Facts

- The paper validates the proposed effects through "numerical simulations" (abstract, p.1). As of April 2012 preprint; original method statement, not laboratory receiver or commercial-relay testing. ^f1
- Simulated attacks can change fault indicators and produce a "false alarm" even with no line fault (§III-C, p.5). As of 2012; original modeled result. This is an algorithm/control-center alarm, not demonstrated breaker operation. ^f2
- One fault-location simulation produces error "as large as 180km" (§III-C, p.5; Fig.9). As of 2012; original result on a modeled 400 km line. The number is stated in prose, rather than inferred from a flattened table. ^f3

## Views

- Zhang and colleagues argue that corrupted timing can degrade transmission-fault detection/location, voltage-stability estimates and regional disturbance localization (§§III–V). Their confidence rests on derived equations and simulations; no installed protective scheme or field outcome is established. ^v1

## Summary

This paper develops a model linking biased sampling time to the phase of voltage and current measurements, then applies it to three grid algorithms. Misaligned end-of-line measurements create apparent inconsistencies even when the line is healthy, and corrupt inferred fault position when a fault exists. Voltage-stability estimates can also move because the inferred network equivalent is formed from measurements that no longer represent the same instant. A separate event-location analysis shows how a biased arrival time at one monitoring point changes triangulation.

The paper is useful for mechanisms and sensitivity, but its broad language about grid reliability should not be read as an observed protection failure rate. The line-fault analysis concerns a particular synchronized-measurement algorithm. It does not establish that every line differential relay uses GPS, that a relay ignores time-quality flags, or that an operator would act automatically on a false indicator. GPS receiver capture is part of the proposed threat model rather than a tested physical attack in this work.

## Key numbers

- A 180 km simulated fault-location error is reported for a 400 km modeled transmission line (§III-C, p.5).

## Methods and limits

Analytical models and numerical examples; no commercial hardware, antenna jamming campaign, holdover experiment or measured installed-backup inventory. Do not merge its simulated results with Shepard's physical spoofing tests.
