---
type: "source"
kind: "paper"
title: "Data Recovery from “Scrubbed” NAND Flash Storage: Need for Analog Sanitization"
author: ["Hasan, Md Mehedi","Ray, Biswajit"]
issued: 2020-08
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/usenixsecurity20/presentation/hasan"
original: "https://www.usenix.org/system/files/sec20-hasan.pdf"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Data Recovery from “Scrubbed” NAND Flash Storage: Need for Analog Sanitization

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://www.usenix.org/system/files/sec20-hasan.pdf.

## Who is behind it
University of Alabama in Huntsville researchers self-evaluate.

## Facts

- All-zero digital readback can mask threshold-voltage differences after data retention; scrubbing does not show physical absence. Exact wording: "significant and detectable differences" (§ 4.2, p.1402). As of 2020 study; Original source’s study, design or operational account; not independently replicated. ^f1
- Threat model requires raw NAND access, low-level read/erase operations, FTL bypass and no ECC; not the normal SSD interface. Exact wording: "raw NAND memory chip" (§ 3, p.1401). As of 2020 study; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Authors favor analog sanitization; credible mechanism demonstration, not a validated universal deletion guarantee (§§ 6.3,8). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
The study investigates whether NAND that reads as scrubbed at the digital interface can retain recoverable analog information. It uses raw-chip access and controlled experiments on historical SLC devices, outside the normal translation and error-correction path. The results distinguish partial bit-level recovery from recovery of complete files or all stored contents. Accelerated aging is an experimental treatment, not direct observation of years at ambient conditions. The proposed analog sanitization approach also depends on device history and a retention model, with calibration still requiring further work. The paper challenges an inference from zero readback to physical absence. It does not establish a validated sanitization procedure for modern SSD fleets or the retirement of every copy of model weights.

## Key numbers

- No table-derived bit-recovery percentages are adopted. The checked evidence concerns raw-chip access and detectable analog differences (§§ 3,4.2, pp.1401–1402); bit recovery is not complete-file recovery.

## Methods and limits
Historical raw-chip SLC image experiment; no modern SSD, model-weight, or last-copy recovery demonstrated. Import limitation: unverified table/figure-derived adjuncts from the draft are omitted; the two retained Facts are supported by original prose.
