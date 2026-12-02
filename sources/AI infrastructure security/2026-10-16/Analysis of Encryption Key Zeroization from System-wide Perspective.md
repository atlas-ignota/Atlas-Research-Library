---
type: "source"
kind: "paper"
title: "Analysis of Encryption Key Zeroization from System-Wide Perspective"
author: ["Sawa, Toyofumi","Suzaki, Kuniyasu"]
issued: 2025-12-08
publisher: "2025 IEEE Annual Computer Security Applications Conference (ACSAC)"
link: "https://www.acsac.org/2025/program/final/s491.html"
doi: "10.1109/acsac67867.2025.00084"
original: "https://lab.iisec.ac.jp/~suzaki_lab/PDF/ACSAC2025-Sawa.pdf"
edition: "Author-hosted ACSAC 2025 manuscript; publisher edition not compared"
venue: "2025 IEEE Annual Computer Security Applications Conference (ACSAC)"
accessed: 2026-10-16
license: "https://doi.org/10.15223/policy-029"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Analysis of Encryption Key Zeroization from System-Wide Perspective

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://lab.iisec.ac.jp/~suzaki_lab/PDF/ACSAC2025-Sawa.pdf.

## Who is behind it
Institute of Information Security researchers; JSPS-funded; evaluate their own forensic instrument.

## Facts

- Authors observed key persistence after abnormal termination across their tested app/setup combinations; does not establish every existing app behaves so. Exact wording: "all combinations" (§ 5.2, PDF p.8). As of 2025 study; Original source’s study, design or operational account; not independently replicated. ^f1
- Instrument does not recover initialization vectors, so the source says decryption cannot be performed. Exact wording: "does not retrieve the IV" (§ 4.6, PDF p.7). As of 2025 study; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Authors favor system-wide validation. Weight: physical-memory observations demonstrate cross-layer failure, not universal detection or certified deletion (§§ 2,8). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
The authors examine whether application-level key cleanup corresponds to removal of keys throughout a running system. Their physical-memory investigation follows copies created by application execution and operating-system behavior. The sampled findings retained in Facts establish specific blind spots and experimental limits, rather than a universal failure rate for encryption software. Immediate forced termination and context-switch copies are important distinctions in the draft, but detailed table counts require the original table. The instrument also has temporal and alignment limits and does not recover every ingredient required for decryption. This is evidence that key retirement spans several layers of a system. It does not demonstrate complete recovery of protected data or validate an exhaustive deletion test across current hardware, snapshots and backups.

## Key numbers

- The retained finding spans the tested application/setup combinations (§ 5.2, PDF p.8). Table 3 row counts are omitted; the instrument does not recover IVs (§ 4.6, PDF p.7).

## Methods and limits
Selected AES applications, four hardware platforms; IOMMU and memory encryption disabled for measurement. Temporal/alignment blind spots remain; decryption was not demonstrated. Findings do not establish current patched-version prevalence (§§ 4–5). Import limitation: unverified table/figure-derived adjuncts from the draft are omitted; the two retained Facts are supported by original prose.
