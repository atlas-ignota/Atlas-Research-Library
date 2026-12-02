---
type: "source"
kind: "paper"
title: "Vulnerability of Synchrophasor-Based WAMPAC Applications’ to Time Synchronization Spoofing"
author: ["Almas, M. S.","Vanfretti, L.","Singh, Ravi S.","Jonsdottir, Gudrun M."]
issued: "2018-09"
publisher: "IEEE Transactions on Smart Grid"
link: "http://dx.doi.org/10.1109/TSG.2017.2665461"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid timing dependencies, spoofing and holdover"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
retracted: false
doi: "10.1109/tsg.2017.2665461"
status: "unreviewed"
standing: "noncanonical"
---

# Vulnerability of Synchrophasor-Based WAMPAC Applications’ to Time Synchronization Spoofing

**Provenance.** Read the [author-hosted journal PDF](https://sites.ecse.rpi.edu/~vanfrl/documents/publications/journal/J038_GPS_Spoofing_Impact_on_PMUApps.pdf), especially methods and §§IV–VII. First online publication was February 2017; the helper gives the September 2018 journal issue.

**Who is behind it.** KTH power-system researchers, with Vanfretti also affiliated with Norwegian TSO Statnett. Nordic Energy Research's STRONg2rid project and Statnett partly funded the work. Original experiments; researcher-designed applications rather than a representative utility deployment.

**Full-text restriction.** Page 4601 states: "republication/redistribution requires IEEE permission." No full text made.

## Facts

- A passive anti-islanding scheme begins false tripping beyond 448.48 μs of timing error: "false tripping instantly" (§V-B, p.4607). As of the reported experiments, published 2017/2018; original hardware-in-the-loop result for this scheme and settings. ^f1
- Beyond 1,500 μs error, the tested wide-area damping controller produces "negative damping" (§VI, p.4608). As of the experiments; original result on a simulated two-area system with hardware PMUs/controller, not an actual unstable utility grid. ^f2
- Four vendor PMUs exceeded the 1% total-vector-error phase criterion "within 24 minutes" after timing-input disconnection (§VII-A, p.4609). As of the experiments; original loss-of-reference test, not a fleet holdover guarantee. ^f3

## Views

- Almas and colleagues argue that time attacks can corrupt operator displays, falsely activate protection and destabilize feedback control; acceptable timing error must be established for each application (§VII-C). ^v1

## Summary

A real-time simulator supplies electrical signals to commercial PMUs, while a controllable IRIG-B generator changes their time input. The experiments therefore test the effect of false time delivered to the PMU; they do not demonstrate over-the-air capture of a deployed GPS receiver.

Three downstream applications have distinct outcomes. Phase-angle monitoring reports incorrect power transfer. A passive anti-islanding scheme mistakes a healthy condition for islanding and disconnects generation. A damping controller increasingly loses effectiveness and ultimately reinforces oscillation. These are measured outcomes of the chosen applications and settings, not generic thresholds for every PMU or relay.

The paper also removes the timing input from four vendor PMUs. Their internal oscillators continue producing measurements, but phase accuracy degrades; all pass the selected error limit within 24 minutes. Continuing output therefore does not establish valid control input. The study also shows that an abrupt replacement time signal can produce a different transient response from a smoother attack.

## Key numbers

- Anti-islanding false trip: beyond 448.48 μs (p.4607); negative damping: beyond 1,500 μs (p.4608); four tested vendor PMUs exceed the phase-only 1% TVE criterion within 24 minutes (p.4609).

## Methods and limits

IRIG-B manipulation and simulated power systems with real PMUs/controller. Thresholds depend on frequency, selected signal, settings and algorithm. No statistically representative equipment sample or installed atomic-clock inventory.
