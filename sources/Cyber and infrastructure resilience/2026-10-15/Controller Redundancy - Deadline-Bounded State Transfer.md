---
type: source
kind: paper
title: "Checkpointing and state transfer for industrial controller redundancy"
author: ["Johansson, Bjarne", "Leander, Björn", "Holmgren, Olof", "Nolte, Thomas", "Papadopoulos, Alessandro V."]
issued: 2026-09
publisher: "Journal of Systems Architecture"
related-doi: "10.1016/j.sysarc.2026.103872"
link: "http://dx.doi.org/10.1016/j.sysarc.2026.103872"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Manual grid operation and restoration"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
doi: "10.1016/j.sysarc.2026.103872"
license: "https://www.elsevier.com/tdm/userlicense/1.0/"
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Controller Redundancy - Deadline-Bounded State Transfer.md"
---

# Checkpointing and state transfer for industrial controller redundancy

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: September 2025 author preprint; main text read. Related [2026 publication](https://doi.org/10.1016/j.sysarc.2026.103872); final-edition equivalence unverified.

The importer checked facts f1 and f2 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://www.idt.mdu.se/~aps01/research/2025_Johansson/2025-JSA-Johansson.pdf). The verified DOI record describes the September 2026 journal version; only the September 2025 author-hosted preprint was checked. Final-edition equivalence remains unverified. Bibliography verified with the library bib helper using `10.1016/j.sysarc.2026.103872`; identifier lookup and retraction flag succeeded.

## Who is behind it
ABB/Mälardalen controller researchers: implementation expertise; potential vendor/developer adoption incentives.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- The "simulated redundant controller pair" used two VxWorks mini-PCs and 1-Gbps Ethernet (§6.3, pp.54–55). Source as of 2025-09-16. ^f1
- Their Reliable State Transfer Protocol (RSTP) transferred 1 MiB in a maximum of 11 ms lossless; with ten dropped packets it "peaks at 16 milliseconds" (§8.4, Table 21, p.82). Source as of 2025-09-16. ^f2
- Eleven synthetic applications met transfer deadlines for one hour at 74.3% payload utilization, with "one packet per second" dropped (§§8.3–8.5, Tables 20/22, pp.81–84). Source as of 2025-09-16. ^f3

## Views
Authors say RSTP "fulfills the desired features" (§9, p.86). Deadline-aware retransmission and scheduling are promising; this does not establish secure operational continuity. ^v1

## Summary
The preprint benchmarks checkpoint transport for controller redundancy under synthetic loads and specified packet drops. It reports transfer deadlines rather than validated failover or correct recovery state. Failure detection, Byzantine faults and several prototype components are excluded. The journal DOI is a related version whose metadata is verified; the quoted results remain scoped to the earlier author-hosted preprint.

## Key numbers and locations
- 1 MiB: maximum 11 ms without loss, 16 ms with ten dropped packets; 100 iterations per single-transfer condition (§6.3; §8.4, Table 21; f 2, Methods).

## Methods and limits
Single-transfer tests: 100 iterations/condition (§6.3, p.53). Fail-silent primary assumed; failure detection/Byzantine faults excluded (§2.3, p.9). Prototype security and double buffering omitted; receiver application is a placeholder (§8.2, p.79). No demonstrated failover, semantic checkpoint validation or field deployment. One concurrent workload, not fleet reliability; no measured packet-loss-rate denominator.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f2 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
