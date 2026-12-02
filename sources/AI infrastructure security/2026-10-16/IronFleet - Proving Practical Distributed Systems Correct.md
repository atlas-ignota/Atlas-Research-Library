---
type: "source"
kind: "paper"
title: "IronFleet: Proving Practical Distributed Systems Correct"
author: ["Hawblitzel, Chris","Howell, Jon","Kapritsos, Manos","Lorch, Jacob R.","Parno, Bryan","Roberts, Michael L.","Setty, Srinath","Zill, Brian"]
issued: "2015-10-04"
publisher: "Proceedings of the 25th Symposium on Operating Systems Principles"
link: "https://dx.doi.org/10.1145/2815400.2815428"
doi: "10.1145/2815400.2815428"
accessed: "2026-10-16"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Formal verification of cloud isolation and control components"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://pdos.csail.mit.edu/6.5840/papers/ironfleet.pdf"
---

# IronFleet: Proving Practical Distributed Systems Correct

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://pdos.csail.mit.edu/6.5840/papers/ironfleet.pdf). Scope: Independently read original PDF cover/byline/copyright, abstract/introduction, §2.5 assumptions, §5.1.4 liveness, §7.1 effort and §8 limitations; no artifact reproduction or performance-chart audit. The helper abbreviates the title; the document supplies the fuller title above. Same identifier/work. The PDF PDF p.1 permission notice says permission "requires prior specific permission". No full text made.

## Who is behind it

Microsoft Research authors evaluate their own methodology and implementations.

## Facts

- IronRSL's retrying client "eventually receives a reply" only under stated live-quorum, timing, scheduling, traffic, clock, memory and overflow assumptions (§5.1.4, PDF p. 10). Original proof claim, 2015. ^f1
- Approximately "3.7 person-years" covered methodology development plus building and verifying both systems (§7.1, PDF pp. 12–13). Original author effort estimate, 2015; no marginal verification-cost estimate follows. ^f2

## Views

- Hawblitzel et al. argue that layered refinement makes practical distributed-system verification feasible; their argument concerns implementations satisfying specifications under assumptions, not hostile operational control. ^v1

## Summary

Layered refinement connects replication and sharded-storage implementations to specifications. The runtime, OS, hardware and message integrity remain trusted; post-crash recovery remains future work (§§2.5,8).

## Key numbers

3.7 person-years for method development and both systems (§7.1).

## Methods and limits

Conditional proofs; no independent replication, adversarial deployment or performance-chart check.
