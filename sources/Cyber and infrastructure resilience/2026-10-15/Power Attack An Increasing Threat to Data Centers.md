---
type: "source"
kind: "paper"
title: "Power Attack: An Increasing Threat to Data Centers"
author: ["Xu, Zhang","Wang, Haining","Xu, Zichen","Wang, Xiaorui"]
issued: "2014-02-22"
publisher: "Internet Society, NDSS Symposium 2014"
link: "https://www.ndss-symposium.org/ndss2014/ndss-2014-programme/power-attack-increasing-threat-data-centers/"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Power Attack: An Increasing Threat to Data Centers

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** College of William and Mary; Ohio State University

## Facts

- One reported accidental breaker trip involved a four-server test rack in a 16-server room: the CB of the server room was tripped . As of 2014; original observation, not a trial success rate. Source text: "the CB of the server room was tripped" (§IV-C, printed p.6). source edition 2014-02-22; original documented statement; checked 2026-10-15. ^c2i-20261015-134-f1
- Datacenter results are modeled: we build the simulation models . As of 2014; original modeling, not a Google outage. Source text: "we build the simulation models" (§VII-A, Simulation Setup, printed p.10). source edition 2014-02-22; original documented statement; checked 2026-10-15. ^c2i-20261015-134-f2

## Views

- Xu et al. propose power-aware balancing; design, implementation and evaluation remain future work (§IX, p.13). Mechanistically useful, unvalidated mitigation. ^c2i-20261015-134-v1

## Summary

Oversubscription and workload-dependent power undermine utilization-only safeguards. Assumptions include public workload access and substantial resources; whole-datacenter simulations assume all servers accessible (§III; §VII-B). 53% covers simulated hours 58–69, not all requests. Historical CPU-era experiments do not calibrate modern GPU facilities. Capping discussion identifies sampling and settling delays, not a universal bypass (§VIII).

## Key numbers

- One reported accidental breaker trip involved a four-server test rack in a 16-server room: the CB of the server room was tripped . As of 2014; original observation, not a trial success rate. (§IV-C, printed p.6).

## Methods and limits

Importer sampled two primary-source quoted fact blocks; full independent replication was not performed.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

## Versions and access

- https://www.ndss-symposium.org/ndss2014/ndss-2014-programme/power-attack-increasing-threat-data-centers/
- https://www.eecis.udel.edu/~hnw/paper/NDSS14.pdf
