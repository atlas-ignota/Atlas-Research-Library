---
type: "source"
kind: "paper"
title: "A Proactive–Reactive Methodology for Cyber-Resilient Inverter Control System"
author: ["Greidanus, Mateo D. Roig","Seo, Gab-Su","Mazumder, Sudip K."]
issued: 2024
publisher: "IEEE Access"
link: "http://dx.doi.org/10.1109/ACCESS.2024.3400768"
doi: "10.1109/access.2024.3400768"
accessed: "2026-10-15"
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A Proactive–Reactive Methodology for Cyber-Resilient Inverter Control System

## Provenance

Imported from `dot escher 2026-10-15/Cyber-Resilient Inverter Control - Hardware Fallback and Delay Limits.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

UIC/NREL power-electronics researchers developed the method; DOE/NSF support and developer interests.

## Facts

- Three cases use two physical inverters. After a 500-W load step and excessive supervisory delay, peer-to-peer control restores load sharing using “previous information on the steady-state condition” (§IV-B, Figs.17–18). As of 2024; original source statement. ^c2imp20261015-1-f1

- A “30-sample acquisition” yields mean round-trip delay 5.67 seconds. The separate scalability test emulates up to 32 devices, not 32 physical inverters (§IV-A). As of 2024; original source statement. ^c2imp20261015-1-f2

## Views

Authors present a unified cyber-resilience approach (§V). Weight as laboratory recovery evidence, not demonstrated resilience against arbitrary compromised controllers. ^c2imp20261015-1-v1

## Summary

The study combines blockchain supervision with a peer-to-peer fallback for inverter control. In the two-inverter experiment, recovery uses information from the preceding steady state when supervisory communication is delayed. The measured round-trip delay averages 5.67 seconds across 30 observations; it is an empirical distribution from the testbed. The separate larger-device experiment is emulated. The result supports a specific continuity mechanism: a local controller can retain useful operating information while a slower supervisory path is unavailable. It leaves questions about corrupted local measurements, stale fallback data and latency tails. A maximum observed delay does not establish a universal upper bound for future disturbances or adversarial conditions.

## Key numbers

- Three cases use two physical inverters. After a 500-W load step and excessive supervisory delay, peer-to-peer control restores load sharing using “previous information on the steady-state condition” (§IV-B, Figs.17–18). As of 2024; original source statement.

- A “30-sample acquisition” yields mean round-trip delay 5.67 seconds. The separate scalability test emulates up to 32 devices, not 32 physical inverters (§IV-A). As of 2024; original source statement.

## Methods and limits

Custom Hyperledger supervision trades security processing for stochastic latency. Fallback retains historical ratios, “albeit sub-optimally” (§II-B). Local sensor corruption remains outside the blockchain boundary (§II-A). Random-noise filtering illustrations do not establish adaptive-attack rejection rates. A small empirical latency distribution cannot guarantee a universal seven-second bound. Main text read; control proofs, code and external benchmark data not independently audited.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://mazumder.lab.uic.edu/wp-content/uploads/sites/504/2024/05/A_ProactiveReactive_Methodology_for_Cyber-Resilient_Inverter_Control_System.pdf
