---
type: "source"
kind: "post"
title: "Memory Wipes - Filling in the Gaps"
author: ["Amodo Design"]
issued: "2026-10-02"
publisher: "Amodo Design"
link: "https://amododesign.com/notes/2026-10-02-dpu-memory-wipes/"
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

# Memory Wipes - Filling in the Gaps

## Provenance

Imported from `dot escher 2026-10-15/Memory Wipes - Filling in the Gaps.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Amodo evaluates its own hardware prototype: implementation expertise, commercial stake, no independent validation reported.

## Facts

- Performance tests erase a "512 MiB subset"; approximately two-hour DPU duration is extrapolated (Performance Tests, Table 2). As of 2026-10-02; original source statement. ^c2imp20261015-44-f1

- BMC userspace lacks "Cache-Flush Instructions"; RAM arrival remains unguaranteed (Another CPU architecture). As of 2026-10-02; original source statement. ^c2imp20261015-44-f2

## Views

Amodo concludes secure DPU wiping is feasible within two hours (Conclusions). Moderate weight for component feasibility; weak support for complete-system assurance given its stated gaps. ^c2imp20261015-44-v1

## Summary

Reference hardware is BlueField-3 plus its discrete BMC. Table 1 estimates at least 85% DPU RAM and 75% BMC RAM coverage, not observed whole-system sanitization. Firmware, working memory and tiny EEPROM exclusions remain. BMC duration could approach three hours (Conclusions). Performance varies with proof-strength parameters; no adversarial whole-tray validation is reported.

## Key numbers

- Performance tests erase a "512 MiB subset"; approximately two-hour DPU duration is extrapolated (Performance Tests, Table 2). As of 2026-10-02; original source statement.

## Methods and limits

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://amododesign.com/notes/2026-10-02-dpu-memory-wipes/
