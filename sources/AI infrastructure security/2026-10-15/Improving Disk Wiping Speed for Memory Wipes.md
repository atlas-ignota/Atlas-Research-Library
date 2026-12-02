---
type: "source"
kind: "post"
title: "Improving Disk Wiping Speed for Memory Wipes"
author: ["Amodo Design"]
issued: "2026-09-14"
publisher: "Amodo Design"
link: "https://amododesign.com/notes/2026-09-14-disk-wiping-speed/"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Improving Disk Wiping Speed for Memory Wipes

## Provenance

Imported from `dot escher 2026-10-15/Improving Disk Wiping Speed for Memory Wipes.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Amodo's prototype developers have direct implementation knowledge and incentives to promote their verification work; no independent replication reported.

## Facts

- Best measured run used "6 GPUs wiping 1 fast drive" (Results): six H100s, 401 seconds per decimal TB, 2,378.7 MiB/s; entire 1.75-TiB drive took 12m50s (Table2). Original, September2026. As of 2026-09-14; original source statement. ^c2imp20261015-48-f1

- Multipass HBM remains proposed: "We have yet to prototype this approach" (runtime-memory caveat). Optimized implementation reserves 25GiB; SSD-controller DRAM is excluded (enterprise-SSD appendix). Original, September2026. As of 2026-09-14; original source statement. ^c2imp20261015-48-f2

## Views

Amodo estimates 2.5 hours for NVL72 persistent storage, assuming approximately 840MiB/s per B200 and simultaneous tray availability (Extrapolating Results). Moderate engineering plausibility, not a rack measurement; B200 appendix uses a placeholder clock. ^c2imp20261015-48-v1

## Summary

Measured U.2-drive throughput peaks at six GPUs, then declines. The 6–13-minute rack figure assumes saturating drive bandwidth, not achieved performance. Sample label checks exclude network round-trip testing (Confirming the Wipe). Full-system wiping and verification integration remain unfinished (Conclusions). No preservation or workload-cessation endpoint was measured.

## Key numbers

- Best measured run used "6 GPUs wiping 1 fast drive" (Results): six H100s, 401 seconds per decimal TB, 2,378.7 MiB/s; entire 1.75-TiB drive took 12m50s (Table2). Original, September2026. As of 2026-09-14; original source statement.

- Multipass HBM remains proposed: "We have yet to prototype this approach" (runtime-memory caveat). Optimized implementation reserves 25GiB; SSD-controller DRAM is excluded (enterprise-SSD appendix). Original, September2026. As of 2026-09-14; original source statement.

## Methods and limits

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://amododesign.com/notes/2026-09-14-disk-wiping-speed/
