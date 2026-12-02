---
type: source
kind: paper
title: "Optimal Electric Grid Black Start Restoration Subject to Threats"
author: ["Stamber, Kevin L.","Arguello, Bryan","Garrett, Richard","Beyeler, Walter E.","Doyle, Casey","Schoenwald, David"]
issued: 2022
publisher: "MODSIM World"
link: "https://modsimworld.org/papers/2022/MODSIM_2022_paper_45.pdf"
report-number: "SAND2022-0917 C; MODSIM 2022 Paper 0045"
accessed: 2026-10-13
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Manual grid operation and restoration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Optimal Electric Grid Black Start Restoration Subject to Threats

**Provenance.** Sandia conference paper; all eleven pages read after OSTI failed. [OSTI 2001696](https://www.osti.gov/biblio/2001696) is its repository record. Related extended report [DOI 10.2172/1891379](https://doi.org/10.2172/1891379), with an added author, was not retrieved; do not conflate editions.

**Who is behind it.** Sandia optimization, dynamics and cognitive-modeling researchers; DOE/NNSA contract DE-NA0003525 (p.9).

## Facts

- The model addresses the assumption that operators have "full observability and control of the grid" (p.1). Original research framing, 2022. ^f1
- Simulated reconnection produces "system transients" before the next load connection (p.8). Original RTS-96 illustration, 2022; not a cyberattack experiment. ^f2

## Views

- Authors argue that integrating power-flow feasibility, dynamic behavior and operator decisions will improve plans under uncertain observations (pp.7–9); prospective, no quantified confidence. ^v1

## Summary

A restoration optimizer feeds a cognitive operator model interacting with simulated physics. Stability checks and corrective actions bridge planned switching and actual response.

## Key numbers

- Figure 6: generator connection at simulation time 10; load connection at 140 (p.8); units unspecified in surrounding prose.

## Methods and limits

RTS-96 example; no live operators, injected malicious measurements, measured cyber defense or completed field deployment.
