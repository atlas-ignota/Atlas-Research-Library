---
type: "source"
kind: "paper"
title: "D-Shield: Enabling Processor-side Encryption and Integrity Verification for Secure NVMe Drives"
author: ["Chowdhuryy, Md Hafizul Islam","Jung, Myoungsoo","Yao, Fan","Awad, Amro"]
issued: "2023-02"
publisher: "2023 IEEE International Symposium on High-Performance Computer Architecture (HPCA)"
link: "http://dx.doi.org/10.1109/HPCA56546.2023.10070924"
doi: "10.1109/hpca56546.2023.10070924"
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
imported-from: "dot escher 2026-10-16/D-Shield - Enabling Processor-side Encryption and Integrity Verification for Secure NVMe Drives.md"
---

# D-Shield: Enabling Processor-side Encryption and Integrity Verification for Secure NVMe Drives

## Provenance

Escher draft checked against author-hosted original performance and methods passages. DOI helper matches the original byline, including Chowdhuryy. No replication.

## Who is behind it

Md Hafizul Islam Chowdhuryy, Myoungsoo Jung, Fan Yao and Amro Awad, affiliated with UCF, KAIST and NC State, evaluate their proposed storage protection architecture.

## Facts

- D-Shield-Pro obtains "94% throughput of the performance of insecure baseline" (§IX.A, PDF p. 10). Original 2023 simulated YCSB result; software encryption plus integrity obtains 47%. This is not uniform across all workloads. ^f1

- Random-pattern FIO retains "41% runtime overhead among the random patterns" (§IX.A, PDF p. 10), relative to insecure storage. Original 2023 simulation; locality materially affects overhead. ^f2

## Views

- The authors advocate extending processor-side trust to the storage path through DMA interception, encryption and integrity metadata, without changing NVMe protocols. ^v1

## Summary

D-Shield brings NVMe encryption and integrity checking inside the processor's trust boundary. A DMA interception mechanism maintains security metadata while retaining ordinary storage interfaces. Its optimized variants reduce redundant cryptographic operations and cache metadata in protected memory. The evaluated design improves I/O-intensive workload performance relative to software encryption and integrity checking.

Performance depends on access pattern and application behavior. The aggregate D-Shield-Pro YCSB throughput is 94% of the insecure baseline, but random-pattern FIO still has 41% runtime overhead. In-memory applications benefit less from storage acceleration. Proposed-design measurements use SimpleSSD over gem5 with secure main memory and a metadata cache; the motivating physical software-overhead experiment is a separate testbed. The paper's performance advantage is not evidence of universal attack detection or complete crash recovery. It does not inventory copies of model weights or establish secure deletion.

## Key numbers

- 94% insecure-baseline YCSB throughput vs 47% software encryption/integrity; 41% random-pattern FIO runtime overhead (§IX.A, PDF p. 10).

## Methods and limits

Architectural simulation with cache warmup; CPU and secure main memory trusted. Advanced SSD crash-consistency schemes remain future work (§X); no model-weight-specific validation.
