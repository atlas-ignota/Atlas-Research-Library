---
type: "source"
kind: "paper"
title: "Instant GPU Efficiency Visibility at Fleet Scale"
author: ["Pedersen, Connor","Ahn, Dong H.","Migdal, Michel","Neale, Collin","Konyuchenko, Nik"]
issued: "2026-05-20"
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.20799"
arxiv: "2605.20799"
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
original: "https://arxiv.org/html/2605.20799v1"
---

# Instant GPU Efficiency Visibility at Fleet Scale

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://arxiv.org/html/2605.20799v1). Scope: v1 byline/license, §§V-B–V-C production validation and exclusions; abstract for stance. Also read conclusion/interpretation passages cited in Views.

## Who is behind it

Five NVIDIA authors evaluate vendor counters and internal-group production jobs; commercial stake.

## Facts

- The "608 production training jobs" on H100s show Pearson r=0.53 across the full cohort (§V-B; original May 2026 report of August–September 2025 observations). ^f1
- After identifying "two distinct FLOPs miscalculations", excluding 82 jobs raises r to 0.78 (§V-C; original 2026-05-20 report). ^f2

## Views

- Pedersen et al. advocate OFU for fleet efficiency diagnostics (§VIII); no calibrated confidence stated. ^v1

## Reading limits

No adversarial telemetry or authentication test checked. Debug-flag efficiency case not audited.
