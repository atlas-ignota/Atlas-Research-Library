---
type: source
kind: paper
title: "OT-CRIT: Impact-based Criticality Ranking of Internet-facing Operational Technology"
author: ["Tommasini, Martino"]
issued: 2023-04-05
publisher: "Eindhoven University of Technology"
link: "https://research.tue.nl/en/studentTheses/ot-crit-impact-based-criticality-ranking-of-internet-facing-opera"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Exposed industrial devices and owner notification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# OT-CRIT: Impact-based Criticality Ranking of Internet-facing Operational Technology

**Provenance.** Master's thesis; delegated primary reading of tracing/results, root checked repository metadata and notice.

**Who is behind it.** TU/e student, supervised by Emmanuele Zambon; not a peer-reviewed trial.

## Facts

- Dutch Censys scope 1,241 OT assets; WHOIS/rare TLS evidence generated 128 owner fingerprints (§5.1, p. 14; §6.4, p. 17). Original; 2023. Quote: "128 ownership fingerprints". ^f1
- Identified 74 owners for 118 assets: "accounting for 118 exposed assets" (§6.3, p. 16). Original; same period. ^f2
- Contacted 17 owners covering 66 devices; two municipalities replied; one reported VPN isolation (§6.3, p. 16). Original; self-reported action. Quote: "Two municipalities". ^f3

## Views

- Tommasini recommends ranking exposed OT by operational impact; supporting context remains incomplete. ^v1

## Summary

Organization-specific fingerprints can help when registry/certificate data names a customer. Sparse coverage and limited replies show why identifying a plausible organization must be separated from reaching staff and verifying remediation.

## Key numbers

118/1,241=9.5% calculated asset coverage; no validated population-wide precision/recall.

## Methods and limits

§7.1.1 says one response, conflicting with §6.3's two. No comprehensive follow-up/control. No full text: cover states "You may not further distribute the material".

## Versions

[Repository thesis PDF](https://research.tue.nl/files/305655112/Tommasini_M.pdf).
