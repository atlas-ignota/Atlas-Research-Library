---
type: source
kind: paper
title: "Talking After Lights Out: An Ad Hoc Network for Electric Grid Recovery"
author: ["Janak, Jan", "Chee, Dana", "Retty, Hema", "Baloian, Artiom", "Schulzrinne, Henning"]
issued: 2021-02-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2102.05870"
arxiv: "2102.05870"
accessed: 2026-10-17
license: "Distribution statement A: public release, distribution unlimited; not export controlled per ES-FL-020821-0013."
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Emergency communications during prolonged outages"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Talking After Lights Out: An Ad Hoc Network for Electric Grid Recovery

## Provenance

Author preprint found by tracing RADICS emergency-network work; read design, threat assumptions, security mechanism, evaluation qualifications and conclusion. Bibliography verified with the supplied arXiv helper. Citations use physical PDF pages, since the manuscript has no printed page numbers. Full text: PhoenixSEN - Talking After Lights Out - Full text.

## Who is behind it

Columbia University, Perspecta Labs and BAE Systems researchers, funded by DARPA RADICS; developer evaluation. No independent benchmark reported.

## Facts

- Devices join the replacement network after inspection and being "deemed healthy" (§II, PDF p.2). Original 2021 design assumption. ^f1
- EtherShield protects a "trusted (not compromised) SCADA device" (§VIII, PDF p.10); it authenticates traffic rather than repairing the endpoint. Original architecture, 2021. ^f2
- EtherShield was "tested in a lab at Columbia University" (§X, PDF p.11), not the Plum Island exercises. Original evaluation qualification, 2021. ^f3

## Views

- Authors propose isolated utility networks with local naming, time and voice services to support recovery during continuing attack (§IV, PDF pp.4–6). Engineering rationale, without quantified recovery benefit. ^v1

## Summary

PhoenixSEN replaces damaged or hostile communications infrastructure with deployable nodes, shared transport and isolated utility networks. It supports voice and inspected SCADA devices; it does not independently establish trustworthy physical measurements. Portions were exercised at Plum Island, but EtherShield and configuration synthesis remained laboratory tests. Deployed nodes lacked GPS; a familiar third-party application replaced the proposed chat service (§X, PDF pp.11–12).

## Key numbers

No minimum sensor count or end-to-end restoration time reported.

## Methods and limits

Prototype and exercise report. Feature-specific validation differs; healthy endpoints and deployable staff/equipment remain prerequisites.
