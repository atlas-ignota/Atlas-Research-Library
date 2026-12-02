---
type: "source"
kind: "paper"
title: "Styx: Countering robust memory acquisition"
author: ["Palutke, Ralph","Freiling, Felix"]
issued: "2018-03"
publisher: "Digital Investigation"
link: "http://dx.doi.org/10.1016/j.diin.2018.01.004"
doi: "10.1016/j.diin.2018.01.004"
archived: "https://web.archive.org/web/20240423220847id_/https://dfrws.org/sites/default/files/session-files/2018_EU_paper_styx-countering_robust_memory_acquisition.pdf"
accessed: "2026-10-15"
license: "CC BY-NC-ND 4.0"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Styx: Countering robust memory acquisition

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: [Conference-hosted original](https://dfrws.org/sites/default/files/session-files/2018_EU_paper_styx-countering_robust_memory_acquisition.pdf), followed from acquisition-resilience research. Read introduction, evaluation and conclusions; implementation instructions deliberately excluded from this note.

**Who is behind it.** Friedrich-Alexander-Universität Erlangen-Nürnberg. FAU computer-science researchers evaluating their own prototype; Freiling coauthored earlier memory-forensics methodology. Peer-reviewed proceedings, not independent replication.

## Facts

- Prototype testing was limited to KVM with varied CPU/RAM allocations; physical-host functionality was expected by the authors, not demonstrated. Source text: "exclusively tested under KVM" (Evaluation, printed S26). source edition 2018-03; original documented statement; checked 2026-10-15. ^c2i-20261015-165-f1
- Enhanced pmem acquisition of the two evaluated ranges returned no meaningful data in this in-guest test; this is not a universal detection trial. Source text: "did not contain any meaningful data" (Evaluation, printed S27). source edition 2018-03; original documented statement; checked 2026-10-15. ^c2i-20261015-165-f2

## Views

- Palutke and Freiling favor alternative acquisition methods for selected configurations. Moderate weight for the demonstrated trust-boundary failure; their broader stealth claim exceeds the tested endpoint. ^c2i-20261015-165-v1

## Summary

A counterexample to treating a clean guest-visible dump as complete evidence when its observation boundary is compromised.

## Key numbers

No independently checked quantitative outcome is established by these two passages.

## Methods and limits

Self-evaluation with modified pmem; no physical-host validation or current GPU coverage.

Read the draft and targeted primary-source passages around two distinct fact blocks. No execution or independent replication. No duplicate or inbox-done filename match found. Unsampled draft claims and supporting references were not independently revalidated.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Direct DFRWS helper route returned 403; existing 2024 Wayback capture supplied the readable primary PDF.

## Versions and access

- https://doi.org/10.1016/j.diin.2018.01.004
- https://dfrws.org/sites/default/files/session-files/2018_EU_paper_styx-countering_robust_memory_acquisition.pdf
- https://web.archive.org/web/2024id_/https://dfrws.org/sites/default/files/session-files/2018_EU_paper_styx-countering_robust_memory_acquisition.pdf

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot escher 2026-10-14/Styx - Countering Robust Memory Acquisition.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

### Facts checked in this import

- Testing was "exclusively tested under KVM" (Evaluation, p. S26): Ubuntu Server 14.04.1 LTS, varied virtual CPU/RAM configurations; insufficient memory prevented some installations. As of 2018; original experiment. As of 2018-03; original source statement. ^c2imp20261015-92-f1

- Enhanced pmem dumps of two evaluated ranges "did not contain any meaningful data" (Evaluation, p. S27). This is an in-guest acquisition result, not an all-channel detection trial. As of 2018; original experiment. As of 2018-03; original source statement. ^c2imp20261015-92-f2

### Source check

Primary passage checks completed for the two Facts below. 

### Versions and access

- https://doi.org/10.1016/j.diin.2018.01.004
- https://web.archive.org/web/20240423220847id_/https://dfrws.org/sites/default/files/session-files/2018_EU_paper_styx-countering_robust_memory_acquisition.pdf
