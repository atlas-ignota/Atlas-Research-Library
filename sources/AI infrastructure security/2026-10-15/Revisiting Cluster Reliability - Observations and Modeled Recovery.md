---
type: source
kind: paper
title: "Revisiting Reliability in Large-Scale Machine Learning Research Clusters"
author: ["Kokolis, Apostolos", "Kuchnik, Michael", "Hoffman, John", "Kumar, Adithya", "Malani, Parth", "Ma, Faye", "DeVito, Zachary", "Sengupta, Shubho", "Saladi, Kalyan", "Wu, Carole-Jean"]
issued: 2024-10-29
publisher: "arXiv"
arxiv: "2410.21680"
link: "http://arxiv.org/abs/2410.21680"
original: "https://arxiv.org/pdf/2410.21680v2"
edition: "arXiv:2410.21680v2, visibly dated 6 February 2025; PDF identifies HPCA 2025"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "Cyber and infrastructure resilience"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/pdf/2410.21680v2"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Revisiting Cluster Reliability - Observations and Modeled Recovery.md"
---

# Observations and modeled recovery

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-c.json.

Original arXiv v2 text and appendix read; graph images unavailable.

## Who is behind it

FAIR at Meta authors study their clusters (PDF p.1); throughput interests are an analyst inference.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Eleven months across two clusters cover "4 million jobs" and over 150 million A100 GPU-hours (PDF p.1). ^f1

- Overheads use "free parameters" informed anecdotally, not reliable fleet-wide tracking; initialization is approximately 5–20 minutes. ETTR comparisons assume five-minute restart/write costs and optimal checkpointing (PDF pp.4, 9–10). ^f2

- Authors "project the MTTF" for 16,384/131,072-GPU jobs; validation extends through 4K GPUs, not those extrapolated scales (PDF pp.2, 7–8). ^f3

- Over 90% of jobs occupy under one server but consume "less than 10%" of GPU time (PDF p.7). ^f4

## Views and limits

Analyst assessment: substantial operational evidence, not independent replication. Heuristic attribution misses causes; changing checks affect rates. ETTR estimates depend on selection, queue assumptions and overhead parameters (PDF pp.5–10, 16–17). ^v1

## Summary

Eleven months across two clusters cover 4 million jobs and over 150 million A100 GPU-hours (PDF p.1). Overheads use free parameters informed anecdotally, not reliable fleet-wide tracking; initialization is approximately 5–20 minutes. ETTR comparisons assume five-minute restart/write costs and optimal checkpointing (PDF pp.4, 9–10). Analyst assessment: substantial operational evidence, not independent replication. Heuristic attribution misses causes; changing checks affect rates. ETTR estimates depend on selection, queue assumptions and overhead parameters (PDF pp.5–10, 16–17).

## Methods and limits

Analyst assessment: substantial operational evidence, not independent replication. Heuristic attribution misses causes; changing checks affect rates. ETTR estimates depend on selection, queue assumptions and overhead parameters (PDF pp.5–10, 16–17).
