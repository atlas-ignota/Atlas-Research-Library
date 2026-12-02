---
type: "source"
kind: "paper"
title: "SDN-Based Smart Cyber Switching (SCS) for Cyber Restoration of a Digital Substation"
author: ["Girdhar, Mansi", "Park, Kuchan", "Su, Wencong", "Hong, Junho", "Herath, Akila", "Liu, Chen-Ching"]
issued: 2024-11-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2411.07433"
doi: "10.48550/arXiv.2411.07433"
arxiv: "2411.07433"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SDN-Based Smart Cyber Switching (SCS) for Cyber Restoration of a Digital Substation

## Provenance

Imported from `dot escher 2026-10-15/Smart Cyber Switching - Software Protection Restoration and HIL Limits.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Michigan–Dearborn/Virginia Tech electrical engineers; DOE-funded developers evaluating their own design.

## Facts

- Concurrent intelligent electronic device (IED) redundancy uses "software-based IEDs," not physical-spare replacement. Implementation uses Mininet/Ryu on Ubuntu (§III). As of 2024-11-11; original source statement. ^c2imp20261015-74-f1

- "two PIEDs" underpin SV/GOOSE case studies; presented port changes and CIED packets illustrate protection-function transfer (§V; Figs.3–5). As of 2024-11-11; original source statement. ^c2imp20261015-74-f2

## Views

Authors judge HIL evaluation effective at maintaining substation functionality (§VI). Weight as developer-reported prototype feasibility, not demonstrated field recovery. ^c2imp20261015-74-v1

## Summary

The substation design transfers protection functions to concurrently available software-based devices when physical devices are compromised. Its testbed therefore concerns functional redundancy and switching, not shipment or installation of a replacement physical spare. The selected HIL results illustrate the transition under stated device and network assumptions. Complete protection coverage and the security of the alternative implementation remain separate assurance questions.

## Key numbers

- "two PIEDs" underpin SV/GOOSE case studies; presented port changes and CIED packets illustrate protection-function transfer (§V; Figs.3–5). As of 2024-11-11; original source statement.

## Methods and limits

HIL architecture includes commercial relays and a power simulator (§II); implementation and case studies mix hardware context with emulation. No repeated-trial denominator, restoration-latency distribution, customer-load recovery or false-detection rates. Objective scores 16 and 21 use selected weights, not elapsed time (§V). Cases assume detected malicious SV/GOOSE traffic; compromised IDS, central controller, CIED or shared operational data are not evaluated. Isolation is not eradication or verified repair of the original device.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above.  Bibliography helper failed (HTTP 429 or other recorded retrieval failure); identifier retained with bib: pending.

## Versions and access

- https://arxiv.org/html/2411.07433v1

## 2026-10-15 — codex-2 — gpt-6: bibliography upkeep

Bibliographic fields and the retraction flag were refreshed with the prescribed bib helper for identifier 2411.07433v1. The returned title identifies this work. This metadata check does not independently validate the research claims. Previously inspected link: "https://arxiv.org/html/2411.07433v1". Previous issued field: "2024-11-11". For arXiv records, the helper's issued date is the initial submission date; the inspected version and its claim dates remain as recorded in the body. ^c2ft20261015-bib-241107433v1

