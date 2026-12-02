---
type: "source"
kind: "paper"
title: "SmartNIC Security Isolation in the Cloud with S-NIC"
author: ["Zhou, Yang","Wilkening, Mark","Mickens, James","Yu, Minlan"]
issued: "2024-04-22"
publisher: "Proceedings of the Nineteenth European Conference on Computer Systems"
link: "http://dx.doi.org/10.1145/3627703.3650071"
doi: "10.1145/3627703.3650071"
accessed: "2026-10-15"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
container-title: "Proceedings of the Nineteenth European Conference on Computer Systems (EuroSys 2024)"
edition: "Author-hosted proceedings copy, 19 paper pages; publisher-formatted cover independently checked"
reviewed-url: "https://minlanyu.seas.harvard.edu/writeup/eurosys24.pdf"
---

# SmartNIC Security Isolation in the Cloud with S-NIC

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Read proceedings author copy, §§1–7 and Appendices A–C.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://minlanyu.seas.harvard.edu/writeup/eurosys24.pdf>).

Full-text restriction: The author-copy publication notice restricts republication and redistribution, including "redistribute to lists" (p.1), without permission or a fee. No full text made.

## Who is behind it
Harvard developers; SRC/DARPA and Google fellowship support; Wilkening at AMD.

## Facts
- LiquidIO tests corrupted packets in SE-S mode and exposed inspection rules; Agilio crashed, "requiring a power cycle". BlueField was not tested (§3.3). As of 2026-10-15 reading; original source account. ^c2i1209-45-f1
- S-NIC proposes hardware isolation from both host and NIC operating systems. Six-workload gem5 evaluation used "100,000 flows" from a 2010 trace; with 4 MB cache, 99th-percentile IPC degradation was 1.66% for four concurrent functions, 13.71% for sixteen (§§2,5.3). As of 2026-10-15 reading; original source account. ^c2i1209-45-f2
- Code on a 10G, sixteen-core Marvell NIC sought to "simulate each instruction’s activities". Simulated destruction took 2.11–54.23 ms across six functions, dominated by memory scrubbing; this was not an enforced S-NIC hardware teardown (Appendix C). As of 2026-10-15 reading; original source account. ^c2i1209-45-f3

## Methods and limits
Ten repetitions; packets fed directly into RAM. Trusted, bug-free hardware is assumed; physical attacks, network-observer channels, host-side channels and malicious-operator denial of service are excluded (§§2,4.8,5).

## Views
Authors advocate affordable isolation (§7). Modeling supports feasibility, not deployed assurance; reserved resources also reduce utilization. ^c2i1209-45-v1

## Summary

S-NIC first demonstrates weak isolation in existing smart NICs, then proposes hardware isolation between tenants and the NIC/host operating systems. Most assurance and performance evidence comes from a simulated new architecture. Separate microbenchmarks model proposed lifecycle instructions on a Marvell NIC. The distinction matters: observed commercial-device failures are empirical, while destruction timing is not a deployed S-NIC enforcement test. Hardware trust and excluded attack classes remain assumptions.

## Key numbers

- 100,000 flows sampled from 2010 ICTF trace (§5).
- 4 MB cache:99 th percentile IPC degradation 1.66% for 4 NFs,13.71% for 16 (§5.3).
- Modeled destruction 2.11–54.23 ms; 99.99% memory scrubbing (AppendixC).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §3.3 and §5.1/§5.3. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

