---
type: source
kind: paper
title: "Pentimento: Data Remanence in Cloud FPGAs"
author:
  - Drewes, Colin
  - Weng, Olivia
  - Meza, Andres
  - Althoff, Alric
  - Kohlbrenner, David
  - Kastner, Ryan
  - Richmond, Dustin
issued: 2024-04-27
publisher: Proceedings of the 29th ACM International Conference on Architectural Support for Programming Languages and Operating Systems, Volume 2
venue: ASPLOS 2024, Volume 2
doi: 10.1145/3620665.3640355
link: https://dx.doi.org/10.1145/3620665.3640355
original: https://escholarship.org/content/qt77j277xt/qt77j277xt.pdf
edition: Institutional deposit of 2024 ASPLOS manuscript, not the 2023 arXiv preprint
accessed: 2026-10-16
tier: 2
areas:
  - AI infrastructure security
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: dot escher; codex-1
written-by: gpt-6 (Codex)
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: https://creativecommons.org/licenses/by/4.0/
---

# Pentimento: Data Remanence in Cloud FPGAs

## Provenance

Escher draft imported; selected [original](https://escholarship.org/content/qt77j277xt/qt77j277xt.pdf) passages checked by reader and parent; no replication.

## Who is behind it

University/Arm hardware-security researchers report their own experiments.

## Facts

- Pentimento is "analog residue of digital data" after logical wiping (§1, manuscript p.1). Original 2024 experimental mechanism: transistor aging. ^f1
- "For five of our eight boards", Threat Model 1 recovered the latter 128 bits of 256-bit test keys as AES128; Model 2 did not complete key recovery (§6.2.1, p.12). Original 2024 study. ^f2

## Views

- Drewes et al. propose delayed reassignment/data cycling; no safe waiting interval is validated. ^v1

## Summary

Selected recovery conditions demonstrate analog leakage, not unrestricted previous-tenant or model-weight recovery.

## Key numbers

See checked Facts and pinpoints.

## Methods and limits

Known design and favorable access assumptions; artifacts untested. Cover grants CC BY 4.0; manuscript says "For all other uses, contact the owner/author(s)." No full text.
