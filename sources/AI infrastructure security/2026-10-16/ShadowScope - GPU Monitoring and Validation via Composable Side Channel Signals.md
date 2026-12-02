---
type: "source"
kind: "paper"
title: "ShadowScope: GPU Monitoring and Validation via Composable Side Channel Signals"
author: ["Almusaddar, Ghadeer","Zhang, Yicheng","Ganjisaffar, Saber","Williams, Barry","Liu, Yu David","Ponomarev, Dmitry","Abu-Ghazaleh, Nael"]
issued: "2025-08-30"
publisher: "arXiv"
link: "https://arxiv.org/abs/2509.00300"
arxiv: "2509.00300"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2509.00300v2"
---

# ShadowScope: GPU Monitoring and Validation via Composable Side Channel Signals

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://arxiv.org/html/2509.00300v2). Scope: v2 byline/license, registry history, §3.1 collection trust/context and §4.3 dataset setup. Also read conclusion/interpretation passages cited in Views. Read revision: 2025-09-03.

## Who is behind it

Binghamton/UC Riverside researchers evaluate their own monitoring prototype; funding unverified.

## Facts

- PMU commands/data are assumed "protected from tampering"; the collector uses the victim CUDA context (§3.1; original v2 assumptions, 2025-09-03). ^f1
- Each benchmark has golden, normal and attack datasets of "100 traces" each, with golden traces used as references (§4.3; original v2 setup, 2025-09-03). ^f2

## Views

- Almusaddar et al. advocate golden side-channel models for kernel validation (§7); no calibrated confidence stated. ^v1

## Reading limits

Detection-rate tables, interference similarity and ShadowScope+ simulation were not checked.
