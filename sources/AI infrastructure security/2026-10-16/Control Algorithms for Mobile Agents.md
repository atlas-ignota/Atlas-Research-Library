---
type: source
kind: paper
title: Control Algorithms for Mobile Agents
author:
  - Baumann, Joachim
issued: 1999
publisher: University of Stuttgart
link: https://elib.uni-stuttgart.de/server/api/core/bitstreams/2eaf8bb2-c78a-40c1-9bbf-68c5658dfdc5/content
accessed: 2026-10-16
tier: 2
areas:
  - AI infrastructure security
topics: ["Credential revocation and session survival"]
found-by: dot escher; codex-1
written-by: gpt-6 (Codex)
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Control Algorithms for Mobile Agents

## Provenance

Imported from Escher’s 2026-10-16 draft. Selected primary passages checked by a delegated reader and reviewed by the parent; source interpretation is adapted from the draft within the reading limits below. Both selected protocol/model facts hold. Mathematical/system assumptions differ from Byzantine or modern AI systems; no production containment timing measured.

Read source: [original](https://elib.uni-stuttgart.de/server/api/core/bitstreams/2eaf8bb2-c78a-40c1-9bbf-68c5658dfdc5/content).

## Who is behind it

Stuttgart distributed-systems researcher analyzing his own protocols, not independent implementation validation.

## Facts

- The model assumes nodes suffer "crash failures only", transient failures, bounded-drift clocks and ordered exactly-once delivery when no network failure occurs (§§3.2–3.3, p.30). Original 1999 thesis model assumptions. ^f1
- A newly created child inherits its parent’s shadow and "remaining ttl", rather than a fresh full lifetime (§4.3.1.1, pp.46–47). Original 1999 protocol design, which prevents indefinite lifetime renewal through cloning under its system assumptions. ^f2

## Views

- Baumann proposes inherited lifecycle limits for mobile-agent descendants, reasoning within an explicit crash-failure model; this is protocol analysis, not a production shutdown measurement. ^v1

## Summary

The thesis treats mobile agents as distributed computation with a controlled lifecycle. In the checked design, a child inherits the parent's remaining lifetime rather than renewing its own authority indefinitely. This mechanism is meaningful only within the specified assumptions about platforms, clocks, delivery and failures. The work supplies an older distributed-systems treatment of descendant control and availability tradeoffs. It does not establish a deadline for arbitrary modern AI deployments, hostile platforms or downstream effects outside the protocol.

## Key numbers

The checked quantities, denominators and locations are given in Facts; they are source reports, not independent replications.

## Methods and limits

Selected model and shadow-protocol sections. Assumes crash failures, bounded clock drift, cooperative platform stopping and delivery conditions. No machine-checked proof, Byzantine containment, production latency or external-effect cancellation demonstrated.
