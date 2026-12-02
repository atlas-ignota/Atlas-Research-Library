---
type: "source"
kind: "paper"
title: "Preserving Physical Safety Under Cyber Attacks"
author: ["Abdi, Fardin","Chen, Chien-Ying","Hasan, Monowar","Liu, Songran","Mohan, Sibin","Caccamo, Marco"]
issued: "2019-08"
publisher: "IEEE Internet of Things Journal"
doi: "10.1109/jiot.2018.2889866"
link: "http://dx.doi.org/10.1109/JIOT.2018.2889866"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
original: "https://monowarhasan.info/papers/restart_iotj19.pdf"
---

# Preserving Physical Safety Under Cyber Attacks

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://monowarhasan.info/papers/restart_iotj19.pdf); Author-hosted journal article; targeted abstract, §V and §VI-F. Selected reading; no independent reproduction.

## Who is behind it

UIUC/Northeastern/TUM authors self-evaluate; NSF and Alexander von Humboldt Professorship support. First page explicitly identifies earlier ICCPS'18 publication.

## Facts

- In the TrustZone implementation, a compromised nonsecure world stays compromised even while the plant's safety is protected. "it will remain compromised" (§V, printed p.6292 (PDF p.8), lines 716–718). original stated limitation, as of journal article; read edition as of 2019. ^f1
- Under repeated extreme helicopter attacks, the observed physical plant remained safe but made no progress toward its designated path. "did not make any progress" (§VI-F, printed p.6297 (PDF p.13), lines 1191–1206). original physical experiment, as of journal article; read edition as of 2019. ^f2

## Views

- Abdi et al. claim physical-safety guarantees conditional on their plant model and protected-execution assumptions. ^v1

## Summary

The design uses physical inertia and protected execution windows to preserve plant safety despite compromised control software. A safe helicopter can still fail its mission, and the TrustZone variant can leave the nonsecure world compromised. Safety maintenance and restored trusted service are separate outcomes.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

Physical helicopter plus simulated temperature plant; no repeated-trial recovery denominator or independent replication.
