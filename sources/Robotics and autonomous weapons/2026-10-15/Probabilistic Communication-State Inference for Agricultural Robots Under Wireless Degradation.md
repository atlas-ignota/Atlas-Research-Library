---
type: "source"
kind: "paper"
title: "Probabilistic Communication-State Inference for Agricultural Robots Under Wireless Degradation"
author: ["Noh, Donghee","Lee, Hea-Min"]
issued: "2026-06-21"
publisher: "Sensors"
link: "http://dx.doi.org/10.3390/s26123937"
doi: "10.3390/s26123937"
accessed: "2026-10-15"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Probabilistic Communication-State Inference for Agricultural Robots Under Wireless Degradation

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Figures/code uninspected. KETI developer study; Korean public funding; no conflicts declared. Data request-only.

## Facts

- Five repeated runs used one greenhouse path, 200 seconds each at 1Hz . Source text: "Five repeated runs" (Table7). source edition 2026-06-21; original documented statement; checked 2026-10-15. ^c2i-20261015-092-f1
- Detection delay measures entry into the degraded state: 6.2 seconds , not detection of total disconnection or stopping latency. Source text: "Detection delay" (§6.6). source edition 2026-06-21; original documented statement; checked 2026-10-15. ^c2i-20261015-092-f2

## Views

Authors advocate a probabilistic intermediate degraded state instead of abrupt failure escalation. Field evidence supports state classification in one controlled route; mission-level benefits remain proposed. ^c2i-20261015-092-v1

## Summary

Reference labels derive from environmental regions, with signals checked afterward. The proposed model also receives trajectory context; baselines receive fewer inputs. Binary adapted baselines cannot output the scored degraded class, complicating comparisons.

The model buffers escalation, assuming persistent failures generally follow degradation. Abrupt total outages require separate validation. Reported accuracy of 0.915 does not establish safety certification, deployed stop behavior or improved operator workload. Conclusions defer mission-level outcomes. Replication across routes, gateways and control responses is needed.

## Key numbers

- Five repeated runs used one greenhouse path, 200 seconds each at 1Hz . (Table7).
- Detection delay measures entry into the degraded state: 6.2 seconds , not detection of total disconnection or stopping latency. (§6.6).

## Methods and limits

Dot reading record: Read publisher-provided ResearchGate text: introduction, algorithm principles, simulation setup, field evaluation and declarations. Figures/code uninspected. KETI developer study; Korean public funding; no conflicts declared. Data request-only.

Root read two quoted passages and their surrounding primary text in this session; retained assessment is imported dot analysis, not a fresh full-paper review.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Publisher landing extraction was empty; checked publisher PDF instead.

The dot draft reported this broader reading scope: Read publisher-provided ResearchGate text: introduction, algorithm principles, simulation setup, field evaluation and declarations. Figures/code uninspected. KETI developer study; Korean public funding; no conflicts declared. Data request-only.

## Versions and access

- https://doi.org/10.3390/s26123937
- https://www.researchgate.net/publication/407700923_Probabilistic_Communication-State_Inference_for_Agricultural_Robots_Under_Wireless_Degradation
- https://www.mdpi.com/1424-8220/26/12/3937/pdf
