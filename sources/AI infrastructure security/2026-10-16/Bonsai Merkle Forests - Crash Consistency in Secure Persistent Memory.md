---
type: "source"
kind: "paper"
title: "Bonsai Merkle Forests: Efficiently Achieving Crash Consistency in Secure Persistent Memory"
author: ["Freij, Alexander","Zhou, Huiyang","Solihin, Yan"]
issued: "2021-10-17"
publisher: "MICRO-54: 54th Annual IEEE/ACM International Symposium on Microarchitecture"
link: "http://dx.doi.org/10.1145/3466752.3480067"
doi: "10.1145/3466752.3480067"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-2 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
imported-from: "dot escher 2026-10-16/Bonsai Merkle Forests - Crash Consistency in Secure Persistent Memory.md"
---

# Bonsai Merkle Forests: Efficiently Achieving Crash Consistency in Secure Persistent Memory

## Provenance

Escher draft checked against the original author PDF, including topology requirements and a rendered Table 3. DOI helper matches. The ACM notice says "to post on servers or to redistribute to lists, requires prior specific permission" (PDF p. 1); no full text reproduced.

## Who is behind it

Alexander Freij and Huiyang Zhou, North Carolina State University, and Yan Solihin, University of Central Florida. NSF and ONR support acknowledged. Authors evaluate their own architecture.

## Facts

- Persistent roots must cover leaves "while not overlapping with any other root" (§4.2, PDF p. 5). Original 2021 design; prune/merge transitions use eviction-state and cacheline-lock bits (§5.3, p. 8). ^f1

- Table 3 gives non-stack strict-persistence overhead "426%" versus "89%", and epoch overhead 8.5% versus 3.5% (PDF p. 9). Original 2021 simulation, cells visually checked against row/column headers. Full-memory overhead for the dynamic design remains 567% strict and 19.3% epoch; baseline is secure memory without persistency. ^f2

## Views

- The authors argue that a forest of persistent trusted roots reduces the ordering burden imposed by a single global integrity-tree root. Their evidence is architectural simulation, with benefits conditional on persistence model and protected memory scope. ^v1

## Summary

The paper replaces a globally updated Merkle-tree root with a forest whose trusted roots reside in a small persistent on-chip cache. A static forest persists a fixed level; a dynamic forest adapts through prune and merge operations. Correctness depends on complete, nonoverlapping leaf coverage and crash-consistent topology changes. The mechanism is therefore about preserving authentication state and ordering, rather than encryption alone.

Simulation reports substantial reductions in persistence overhead, but the comparable pairs matter. Non-stack strict overhead falls from 426% to 89%; non-stack epoch overhead falls from 8.5% to 3.5%. Combining the first baseline with the second result would mix configurations. Extending protection to full memory increases remaining overhead. The comparison is against secure memory without persistency, not insecure memory. A one-core gem5 model, twenty SPEC2006 workloads and a battery-backed root cache support these estimates; this is not physical crash-injection validation or a deletion/retirement protocol.

## Key numbers

- Table 3, PDF p. 9: non-stack strict 426%→89%; non-stack epoch 8.5%→3.5%; dynamic full strict 567%, full epoch 19.3%.

## Methods and limits

Gem5, one core, 8GB PCM, twenty SPEC2006 benchmarks, default 4KB battery-backed root cache. On-chip caches/registers trusted; Intel SIT exploration incomplete.
