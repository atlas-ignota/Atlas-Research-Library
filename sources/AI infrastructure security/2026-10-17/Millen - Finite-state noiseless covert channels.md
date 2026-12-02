---
type: "source"
kind: "paper"
title: "Finite-state noiseless covert channels"
author: ["Millen, Jonathan K."]
issued: "1989"
publisher: "Proceedings of the Computer Security Foundations Workshop II"
link: "https://doi.org/10.1109/CSFW.1989.40590"
doi: "10.1109/csfw.1989.40590"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Covert-channel capacity and assurance limits"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Finite-state noiseless covert channels

**Provenance.** DOI verified; full byline and year checked against the scan and author's publication list. [Author-hosted scan](https://jonmillen.com/pubs/fsncc89.pdf), pp.81–86, read visually in full; helper extraction is empty. Full text needs OCR.

**Who is behind it.** MITRE researcher; p.86 credits US government contract F19628-89-C-0001 and discussions with J. Todd Wittbold.

## Facts

- A one-/two-quantum example gives capacity "69.4 bits per second" at 10 ms/quantum; equal-frequency averaging gives 66.7 (p.82). Original theoretical calculations, 1989; neither is a measured product rate. ^f1
- The finite-state calculation uses the "largest root" of a determinant equation (p.84). Original method, 1989. ^f2

## Views

- Millen warns that coding can outperform equal-frequency estimates and specifies worst-case conditions without unrelated processes (pp.82–85). No confidence probability. ^v1

## Summary

Model distinguishable outputs and transition durations; count possible messages of duration t. Their logarithmic asymptotic growth gives capacity. Deterministic graphs yield recurrences and a root calculation. Selected nondeterministic cases can be transformed; the general case remained open here.

## Key numbers

69.4 versus 66.7 bits/second (p.82).

## Methods and limits

Noiseless, constant transition times; asymptotic repeatable coding requires state restoration.
