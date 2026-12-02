---
type: source
kind: paper
title: "SUGAR-R: Robust Online Restoration Platform for SCADA-Absent Grid"
author: ["Pandey, Amritanshu", "Agrawal, Aayushya", "Jereminov, Marko", "Pileggi, Larry"]
issued: 2019-10-08
publisher: "arXiv"
link: "http://arxiv.org/abs/1910.03557"
doi: "10.48550/arXiv.1910.03557"
arxiv: "1910.03557"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Manual grid operation and restoration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
bib-checked: 2026-10-13
csl-type: preprint
---

# SUGAR-R: Robust Online Restoration Platform for SCADA-Absent Grid

**Provenance.** Eight-page preprint read, v2 June 4, 2020; v1 October 8, 2019. Same manuscript also circulates as Robust Online Simulation Framework for Grid Restoration Under Loss of SCADA.

**Who is behind it.** CMU electrical engineers; DARPA RADICS award FA8750-17-1-0059. Bibliography/retraction verification pending.

## Facts

- Local observations arrive through "secondary channels" (§I, p.1); acquisition is outside scope (p.2). Original proposed architecture, v2 2020. ^f1
- Ten-stage 39-bus simulation predicts +3.98 Hz at stage one without correction; optimized results respect ±1.2 Hz and 0.9–1.1 pu bounds: "SIMULATED RESULTS" (Tables 3–4, p.7). Original simulation, v2 2020. ^f2

## Views

- Authors advocate localized modeling and corrective setpoints before energization, followed by inter-island synchronization (§§IV–VI); simulation-supported proposal. ^v1

## Summary

The framework bypasses central SCADA, checks each crank-path step and corrects generation. It assumes usable local measurements rather than proving their integrity.

## Key numbers

- Above bounds and excursion: Tables 3–4; two 39-bus islands resynchronized (p.8).

## Methods and limits

Steady-state simulation. Table 4 corrects stages 1,2,5,9; adjacent prose incorrectly says 7. No hostile-sensor or field-restoration test.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
