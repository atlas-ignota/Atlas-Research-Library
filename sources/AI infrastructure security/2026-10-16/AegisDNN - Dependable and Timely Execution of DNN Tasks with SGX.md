---
type: "source"
kind: "paper"
title: "AegisDNN: Dependable and Timely Execution of DNN Tasks with SGX"
author: ["Xiang, Yecheng","Wang, Yidi","Choi, Hyunjong","Karimi, Mohsen","Kim, Hyoseung"]
issued: "2021-12"
publisher: "2021 IEEE Real-Time Systems Symposium (RTSS)"
link: "http://dx.doi.org/10.1109/RTSS52674.2021.00018"
doi: "10.1109/rtss52674.2021.00018"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-2 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "https://doi.org/10.15223/policy-029"
imported-from: "dot escher 2026-10-16/AegisDNN - Dependable and Timely Execution of DNN Tasks with SGX.md"
---

# AegisDNN: Dependable and Timely Execution of DNN Tasks with SGX

## Provenance

Escher draft checked against author-hosted original §§IV–VI, particularly integrated experiments in §VI.E. DOI helper matches the work. No replication.

## Who is behind it

Yecheng Xiang, Yidi Wang, Hyunjong Choi, Mohsen Karimi and Hyoseung Kim, University of California, Riverside, evaluate their own selective-protection framework.

## Facts

- Integrated evaluation ran "during 10 minutes of test period" (§VI.E, physical PDF p. 10). Original 2021 experiments: two tasksets; RANFI/TFI on the first and BFA on the second, rather than every attack on both. ^f1

- Dependability means "same output as in the fault-free condition"; QoS additionally requires output "within their deadlines" (§VI.E, PDF p. 10). Original 2021 metric definitions; fault-free output preservation is not ground-truth accuracy. ^f2

## Views

- The authors propose selecting protected layers to satisfy dependability and timing requirements together. Their reasoning balances layer fault sensitivity with SGX execution cost, rather than asserting universal correctness. ^v1

## Summary

AegisDNN profiles execution cost and fault sensitivity of neural-network layers. It then uses dynamic programming to choose which layers execute under SGX protection within timing constraints, leaving other computation on a GPU. A learned predictor reduces the cost of searching protection configurations. The integrated evaluation compares this selective design with GPU-only, SGX-only and a simpler selective heuristic. Its combined objective rewards preserving fault-free outputs and meeting deadlines.

These are workload-dependent fault-containment results. The two tasksets are tested for ten minutes with different attack assignments. The threat model trusts CPU/enclaves and inter-enclave control/data-flow integrity, while excluding side channels, denial of service and delay from those attacks. The result therefore cannot establish unconditional hard-real-time timing or correctness against external ground truth. The authors also discuss that targeted fault/bit-finding normally requires substantial parameter visibility. No independent execution or replication was performed in this import.

## Key numbers

- Two integrated tasksets; ten-minute periods (§VI.E, PDF p. 10).

## Methods and limits

Trusted CPU/enclaves and inter-enclave integrity; side channels, denial of service and attack-caused delays excluded (§IV.B). Soft-real-time observations do not prove hard-real-time guarantees.
