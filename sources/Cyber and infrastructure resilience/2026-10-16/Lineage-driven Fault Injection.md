---
type: "source"
kind: "paper"
title: "Lineage-driven Fault Injection"
author: ["Alvaro, Peter","Rosen, Joshua","Hellerstein, Joseph M."]
issued: "2015-05-27"
publisher: "Proceedings of the 2015 ACM SIGMOD International Conference on Management of Data"
link: "https://dx.doi.org/10.1145/2723372.2723711"
doi: "10.1145/2723372.2723711"
accessed: "2026-10-16"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 3
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Formal verification of cloud isolation and control components"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://people.ucsc.edu/~palvaro/molly.pdf"
---

# Lineage-driven Fault Injection

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://people.ucsc.edu/~palvaro/molly.pdf). Scope: Byline, §§2.1,5.1.3 and 7; downloaded original title/text checked. The read PDF limits copying: "For all other uses, contact the owner/author(s)." No full text made.

## Who is behind it

Berkeley database researchers evaluating their own MOLLY prototype (byline).

## Facts

- LDFI's guarantee assumes "internally deterministic" programs (§7), supplied inputs/topology and bounded synchronous simulation. Byzantine and crash-recovery faults are excluded (§2.1.1). Original method,2015. ^f1
- The Kafka sketch treats ZooKeeper as one "abstract node" (§5.1.3). Its evaluation concerns a model, rather than directly testing the deployed Kafka binary. Original prototype evaluation,2015. ^f2

## Views

- The authors argue lineage can focus fault exploration; they explicitly limit completeness to their execution/failure model (§§2.1,7). No universal correctness or termination guarantee follows. ^v1

## Reading limits

Selected passages; no independent replication.
