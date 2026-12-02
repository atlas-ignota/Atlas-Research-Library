---
type: source
kind: paper
title: "PowerHammer: Exfiltrating Data from Air-Gapped Computers through Power Lines"
author: ["Guri, Mordechai", "Zadov, Boris", "Bykhovsky, Dima", "Elovici, Yuval"]
issued: 2018-04-10
publisher: "arXiv"
arxiv: "1804.04014"
link: "http://arxiv.org/abs/1804.04014"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Physical and removable-media channels across isolated computers"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# PowerHammer: Exfiltrating Data from Air-Gapped Computers through Power Lines

**Provenance.** A parallel reader examined the original arXiv v1 PDF, including attack model and evaluation; parent checked quoted anchors against cached text. Bibliography verified with the serial bib helper. Found through the assigned air-gap-channel literature. The arXiv record carries its nonexclusive distribution license rather than a general republication license; public full-text reuse permission was not established.

**Who is behind it.** Ben-Gurion University researchers evaluate their own proposed channel. Original laboratory research; no independent replication or field operation was established in this reading. Funding is not specified in the passages read. 

## Facts

- A desktop supports "1000 bit/sec without errors" with a receiver on the power line feeding it (§VI.B.4, p.9). As of April 2018; original conducted-emission experiment, not a free-space radio range. ^f1
- At the building service panel, "With 10 bit/sec we measured 4.2% errors" (§VI.C.3, pp.10–11). As of 2018; original phase-level experiment. This is a different electrical topology, not the same receiver position at a longer specified cable distance. ^f2
- The transmitter needs "no special or elevated privileges" (§VI.H, p.12). As of 2018; original implementation claim. The attacker still needs prior malware execution and physical access to suitable power wiring for the receiver. ^f3

## Views

- Guri and colleagues propose filtering, emission monitoring and deployment-specific wiring controls. Mechanism plausibility is demonstrated, but comparative defensive effectiveness and field use are not measured. ^v1

## Summary

CPU-load modulation produces conducted electrical signals. A split-core current transformer and laptop audio input receive them either near the computer's supply or at its power phase in the service panel. Desktop, server and Raspberry Pi behavior differs. The phase-level trial uses 200 random bits repeated three times; other electrical consumers and CPU workload add noise. Cable length is not given, so results should be described by topology rather than invented metre ranges.

## Key numbers

- Line-level 1000 bits/s, no measured errors; phase-level 10 bits/s, 4.2% errors (§VI).

## Methods and limits

- These experiments assume prior malware execution; they do not demonstrate initial compromise, real-campaign lifetime, operational discovery or stolen-data totals. A higher-rate 8-FSK claim is not retained because its stated equation and numeric result appear inconsistent; this note uses the explicit lower-rate experiments.
