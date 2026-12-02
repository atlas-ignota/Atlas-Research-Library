---
type: source
kind: paper
title: "Security Risks Due to Data Persistence in Cloud FPGA Platforms"
author: ["Zhang, Zhehang", "Madabhushi, Bharadwaj", "Kundu, Sandip", "Tessier, Russell"]
issued: 2024-08-19
publisher: "arXiv"
doi: 10.48550/arXiv.2408.10374
arxiv: "2408.10374"
link: "http://arxiv.org/abs/2408.10374"
original: https://arxiv.org/html/2408.10374v1
edition: arXiv v1; submitted August 19, 2024; MWSCAS proceedings version not compared
accessed: 2026-10-16
tier: 2
areas:
  - AI infrastructure security
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: dot escher; codex-1
written-by: gpt-6 (Codex)
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "http://creativecommons.org/publicdomain/zero/1.0/"
---

# Security Risks Due to Data Persistence in Cloud FPGA Platforms

## Provenance

Imported from Escher’s 2026-10-16 draft. Selected primary passages checked by a delegated reader and reviewed by the parent; source interpretation is adapted from the draft within the reading limits below. Read original arXiv v1 setup, decay/image-result text and license; figures not visually checked and artifacts not reproduced. Bibliographic helper failed (HTTP 429 from export.arxiv.org); identifier retained for a later metadata/retraction check.

Read source: [original](https://arxiv.org/html/2408.10374v1).

## Who is behind it

UMass Amherst researchers; NSF-supported, with complimentary OCT access. Report their own measurements.

## Facts

- The experiment uses "four separate OCT FPGA-based nodes" and reads a 4-GB DDR4 region after removing refresh capability (§III). Original August 2024 study on Alveo U280, with prior charge/polarity preparation. ^f1
- Only "the last data point" in the decay plots uses actual session turnover; preceding points remove/reinsert the DRAM controller during a continuing session (§IV-A). Original 2024 measurement design; shorter-delay points are not tenant-turnover tests. ^f2

## Views

- Zhang and colleagues advocate explicit external-DRAM erasure, reasoning from retained charge after controller/session changes; no deployed sanitization remedy is benchmarked. ^v1

## Summary

The experiments examine external memory attached to an FPGA, rather than configuration memory alone. Their setup removes refresh capability and reads a prepared region to observe decay. A crucial design distinction is that most short-delay points are within-session controller experiments; only a final point in each decay plot uses actual session turnover. The evidence therefore bears on memory remanence without turning every plotted delay into a tenant-reassignment test. Preconditioning, device scope and inconsistencies in reported retention metrics constrain broader recovery claims, and the paper does not demonstrate extraction of arbitrary unrelated tenants' model weights.

## Key numbers

The checked quantities, denominators and locations are given in Facts; they are source reports, not independent replications.

## Methods and limits

Prepared charge/polarity and selected OCT hardware; controller-removal and actual turnover are distinct procedures. Figures not visually checked and exact survival percentages not adopted. Not a GPU/HBM, all-cloud or arbitrary prior-tenant data-acquisition demonstration.
