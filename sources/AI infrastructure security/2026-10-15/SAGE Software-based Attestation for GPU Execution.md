---
type: "source"
kind: "paper"
title: "SAGE: Software-based Attestation for GPU Execution"
author: ["Ivanov, Andrei", "Rothenberger, Benjamin", "Dethise, Arnaud", "Canini, Marco", "Hoefler, Torsten", "Perrig, Adrian"]
issued: 2022-09-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2209.03125"
arxiv: "2209.03125"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SAGE: Software-based Attestation for GPU Execution

## Provenance

Imported from `dot escher 2026-10-15/SAGE - GPU Attestation and Configuration-Specific Detection.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. Repaired punctuation in the exact quotation: the source says 100 runs followed by a period. The 100-run timing study assumes a normal distribution; the separate code-verification impracticality statement does not establish a field failure rate.

## Who is behind it

ETH Zürich/KAUST researchers built SAGE; relevant security expertise and developer interest. EU-funded, with CSCS computing support.

## Facts

- Using “100 runs” authors calibrate a 2.5σ timing threshold assuming normality; injected-NOP timing exceeds it in experiments 1–2, without self-modifying code (§7.2, Table 1). As of 2023-07; original source statement. ^c2imp20261015-79-f1

- The self-modifying variant reaches 75% GPU utilization; the fully utilized nested-loop variant is “too long to be practical” (§7.1). As of 2023-07; original source statement. ^c2imp20261015-79-f2

## Views

Authors call SAGE a first step (§10). Weight as implementation feasibility, not a uniform adversarial-security guarantee across configurations. ^c2imp20261015-79-v1

## Summary

SAGE evaluates a timing-based GPU attestation construction under specified hardware and statistical assumptions. Its timing study repeats a checksum workload and uses a threshold derived from observed variation. A separate implementation variant makes code verification impractically slow. These results inform the tradeoff between detection sensitivity and runtime overhead; they do not provide a general field detection rate for arbitrary GPUs or adversaries.

## Key numbers

- Using “100 runs” authors calibrate a 2.5σ timing threshold assuming normality; injected-NOP timing exceeds it in experiments 1–2, without self-modifying code (§7.2, Table 1). As of 2023-07; original source statement.

- The self-modifying variant reaches 75% GPU utilization; the fully utilized nested-loop variant is “too long to be practical” (§7.1). As of 2023-07; original source statement.

## Methods and limits

A100 testing uses specified Intel/AMD hosts; the same-machine SGX verifier, known configuration and CPU/GPU firmware are trusted (§3). Availability and undocumented-capability attacks are excluded. Self-modification targets memory-copy attacks but reduces timing separation (§§5–8). Runtime overhead excludes encryption/decryption (§7.4). Resource-takeover resistance requires maximum kernel occupancy; another kernel requires re-establishing trust (§8). Main text read; code and formal artifacts not independently audited.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. Repaired punctuation in the exact quotation: the source says 100 runs followed by a period. The 100-run timing study assumes a normal distribution; the separate code-verification impracticality statement does not establish a field failure rate. Bibliography helper failed (HTTP 429 or other recorded retrieval failure); identifier retained with bib: pending.

## Versions and access

- https://www.usenix.org/system/files/atc23-ivanov.pdf

## 2026-10-15 — codex-2 — gpt-6: bibliography upkeep

Bibliographic fields and the retraction flag were refreshed with the prescribed bib helper for identifier 2209.03125. The returned title identifies this work. This metadata check does not independently validate the research claims. Previously inspected link: "https://www.usenix.org/system/files/atc23-ivanov.pdf". Previous issued field: "2023-07". For arXiv records, the helper's issued date is the initial submission date; the inspected version and its claim dates remain as recorded in the body. ^c2ft20261015-bib-220903125

