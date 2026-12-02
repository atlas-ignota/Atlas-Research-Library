---
type: source
kind: paper
title: "TORCH: Characterizing Invalid Route Filtering via Tunnelled Observation"
author: ["Tian, Renrui","Li, Yahui","Yin, Xia","Zhang, Han","Shi, Xingang","Wang, Zhiliang"]
issued: 2026-03-31
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.29207"
arxiv: "2603.29207"
accessed: 2026-10-19
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["BGP routing security and RPKI deployment"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# TORCH: Characterizing Invalid Route Filtering via Tunnelled Observation

**Provenance.** Found while following measurement-literature citations; read arXiv v1, particularly §§5–8 and methods. The bibliography helper verified this work; no peer-reviewed venue is established by this edition.

**Who is behind it.** Tsinghua University networking/security researchers; Yahui Li is corresponding author. Research-team assessment, with no funding declaration located in the read edition.

## Facts
- Measurements ran "between December 17 and December 27, 2025" and the filtered analytic sample contained "1,685 ASes" (§6.1). Original IPv6 study; networks needed reachability observations for at least twenty target prefixes. ^f1
- "26.9%" scored above 0.9; "30.4%" scored below 0.5 (§6.1.1). As of that campaign; original results. These are shares of the measured sample. ^f2
- High protection may be "inherited from upstream filtering" (§5.4). As of that campaign; original score definition, not a local-configuration census. ^f3

## Views
- The authors recommend active data-plane checks because correct local rejection can coexist with upstream forwarding to an invalid origin (§§7–8). ^v1

## Summary
TORCH uses permissive 6in4 tunnel endpoints as distributed vantage points and combines traces with public routing information. It expands IPv6 measurement beyond a few controlled beacons and documents forwarding/control-plane discrepancies.

## Key numbers
- Sample 1,685 ASes; 26.9% near-complete measured protection (f1–f2).

## Methods and limits
Tunnel availability biases coverage; mapping errors and load balancing affect inference. Results cannot be generalized to all IPv6 ASes or compared directly with RoVista's earlier IPv4 perfect-score threshold.
