---
type: "source"
kind: "paper"
title: "Do topological models provide good information about electricity infrastructure vulnerability?"
author: ["Hines, Paul","Cotilla-Sanchez, Eduardo","Blumsack, Seth"]
issued: "2010-09-01"
publisher: "Chaos: An Interdisciplinary Journal of Nonlinear Science"
link: "https://doi.org/10.1063/1.3489887"
doi: "10.1063/1.3489887"
arxiv: "1002.2268"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Do topological models provide good information about electricity infrastructure vulnerability?

**Provenance.** Read the [author preprint](https://arxiv.org/pdf/1002.2268), matched to verified DOI metadata. Found while seeking critiques of grid-vulnerability abstractions.

**Who is behind it.** University of Vermont electrical-system researchers and Penn State energy researcher; NSF-supported. Comparative simulation, not an empirical outage record.

## Facts

- Tests cover IEEE300 and40 Eastern Interconnection areas, with336–1,473 nodes per area (§IV, pp.5–6). Data geography was removed: "not linked to physical locations" (p.6). Original2010 experiment. ^f1
- Blackout size is "the total amount of load curtailed" (§II, p.4), after a DC-flow cascade with simplified relay and balancing rules. It supplies no repair/restoration duration or national site-count threshold. Original2010 method. ^f2
- The authors find poor agreement between topology and individual cascade results: "the correlation between measures for individual simulations is poor" (§IV, p.6). Original2010 comparison. ^f3

## Views

- They caution that topology alone can misallocate mitigation resources (§V, p.7); electrical behavior matters. ^v1

## Summary

Path length, connectivity loss and simulated load loss can rank vulnerabilities differently. Simplified DC cascades improve on topology but still omit full machine dynamics, nonlinear AC behavior and realistic restoration.

## Key numbers

- 40 areas plus IEEE300 (§IV); no lasting-outage threshold.

## Methods and limits

Abstraction critique, not a direct replication of Salmeron or FERC.
