---
type: "source"
author: ["Rajkumar, Vetrivel Subramaniam","Ştefanov, Alexandru","Presekal, Alfan","Palensky, Peter","Torres, José Luis Rueda"]
publisher: "IEEE Access"
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Cyber Attacks on Power Grids: Causes and Propagation of Cascading Failures"
issued: "2023"
doi: "10.1109/access.2023.3317695"
link: "http://dx.doi.org/10.1109/ACCESS.2023.3317695"
license: "https://creativecommons.org/licenses/by-nc-nd/4.0/"
tier: 2
---

# Cyber Attacks on Power Grids: Causes and Propagation of Cascading Failures

**Provenance.** Original open-access paper read by parallel reader; parent checked extracted results. Bibliography verified with bib.

**Who is behind it.** TU Delft researchers; ERIGrid 2.0 and 4TU DeSIRE support. Academic modeling, not a vendor-platform exploit.

## Facts

- The experiment uses a “modified IEEE-39 Bus test system” (§VI, p.103168), PowerFactory dynamics and Mininet communications. As of 2023; original modeled experiment. ^f1
- Generator trips include units “disconnected by ROCOF protection” (§VI-B, p.103169). The modeled cascade reaches “∼5.2 GW load lost” around 20 seconds (§VI-C/Fig.11, p.103172). Original simulation; lost load is not damaged generation capacity. ^f2

## Views

- The authors argue protective operations can propagate cyber-induced disturbances; they assess mitigation through the modeled sequence, without a fleet attack probability. ^v1

## Summary

Manipulating one generator's excitation and a transmission connection initiates multiple subsequent generator/line trips. Frequency, ROCOF, synchronism, voltage, distance and load-shedding responses are explicitly modeled. This complements scenarios that simply assume all protection fails. It does not establish coordinated compromise of many plant controllers, equipment destruction or recovery duration.

## Key numbers

- 39-bus model; approximately 5.2 GW lost load at 20 seconds.

## Methods and limits

No production plant controller. Text and Figure 15 disagree on one generator identifier; that identifier is omitted.
