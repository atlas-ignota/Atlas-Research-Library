---
type: "source"
kind: "paper"
title: "Conceptual modeling of coincident failures in multiversion software"
author: ["Littlewood, Bev","Miller, Douglas R."]
issued: 1989
publisher: "IEEE Transactions on Software Engineering"
link: "http://dx.doi.org/10.1109/32.58771"
doi: "10.1109/32.58771"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Diverse AI monitors and common-cause failure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Conceptual modeling of coincident failures in multiversion software

## Provenance
Read only the [NASA NTRS abstract/record](https://ntrs.nasa.gov/citations/19900036555), found through targeted model search, and the 2012 Popov–Stankovic–Strigini paper's discussion. Bib verified the journal work. Publisher access required JavaScript verification; no full paper was obtained. This is an abstract-level note, not a methods audit.

## Who is behind it
Bev Littlewood (City University London) and Douglas R. Miller (George Mason University), software-reliability researchers. The NASA record lists grants NAG1-771 and NAG1-179. Original theoretical paper, no new empirical failure frequency established by the inspected abstract.

## Facts
- The abstract extends the earlier model to “diverse methodologies” (NTRS abstract). As of December 1989; original model claim, reported in its abstract. ^f1

## Views
- Littlewood and Miller say imposed differences in development decisions can reduce simultaneous failures and can theoretically outperform independent failure behavior. They report an optimal diversity allocation for certain one-out-of-n systems, but no simple practical general optimum for two-out-of-three systems. Exact theorem conditions were not read. ^v1

## Summary
The model permits different development methodologies instead of drawing every version from the same population. This creates a theoretical route to useful complementarity despite Eckhardt–Lee's dependence mechanism. It supports seeking different failure behavior, while leaving quantitative credit dependent on model conditions and evidence.

## Key numbers
- No empirical rates or universal reliability multipliers in the inspected abstract.

## Methods and limits
- Abstract only; do not infer that arbitrary vendor, architecture or prompt differences satisfy the formal diversity conditions. Full text and theorem audit remain missing.
