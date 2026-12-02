---
type: "source"
kind: "paper"
title: "Regaining Dominance in CIDER and Lazarus"
author: ["Al Atiiq, Syafiq","Gehrmann, Christian"]
issued: 2024
publisher: "IEEE Access"
doi: "10.1109/access.2024.3454555"
link: "http://dx.doi.org/10.1109/ACCESS.2024.3454555"
accessed: "2026-10-16"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://www.researchgate.net/publication/383772054_Regaining_Dominance_in_CIDER_and_Lazarus"
---

# Regaining Dominance in CIDER and Lazarus

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://www.researchgate.net/publication/383772054_Regaining_Dominance_in_CIDER_and_Lazarus); Accepted author manuscript transcribed on ResearchGate; final publisher text not compared. Selected reading; no independent reproduction.

## Who is behind it

Lund University authors assess their extension; Swedish Foundation for Strategic Research framework grant.

## Facts

- The fallback state preserves minimal functionality; uptime numbers that count MIN_APP should not be described as normal full-service availability. "MIN_APP is not a fully operational state" (§VIII-A2, manuscript p.10, HTML lines 1784–1801). original evaluation definition, as of accepted manuscript; read edition as of 2024. ^f1
- Limited secure memory led the proof of concept to place LZ_VERIFY outside the secure part; the authors state real deployment requires secure placement. "we were forced to implement LZ_VERIFY" (§VII, manuscript p.9, HTML lines 1627–1643; 'part' follows across line break). original prototype limitation, as of accepted manuscript; read edition as of 2024. ^f2

## Views

- Al Atiiq and Gehrmann argue their extension improves recovery under ticket tampering; its fallback and secure-placement assumptions qualify that assessment. ^v1

## Summary

The authors extend CIDER/Lazarus to escape unproductive recovery cycles, adding state tracking, verification and a minimal-function fallback. Availability that counts the fallback is different from full service. The prototype also weakens its proposed verification isolation because secure memory was insufficient.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

Accepted-manuscript transcription; numerical uptime table not adopted and no independent hardware replication.
