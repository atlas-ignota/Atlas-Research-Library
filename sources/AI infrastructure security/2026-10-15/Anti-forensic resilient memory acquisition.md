---
type: "source"
kind: "paper"
title: "Anti-forensic resilient memory acquisition"
author: ["Stüttgen, Johannes","Cohen, Michael"]
issued: "2013-08"
publisher: "Digital Investigation"
link: "http://dx.doi.org/10.1016/j.diin.2013.06.012"
doi: "10.1016/j.diin.2013.06.012"
archived: "https://web.archive.org/web/20240421195539id_/https://dfrws.org/sites/default/files/session-files/2013_USA_paper-anti-forensic_resilient_memory_acquisition.pdf"
accessed: "2026-10-15"
license: "https://www.elsevier.com/tdm/userlicense/1.0/"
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

# Anti-forensic resilient memory acquisition

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Friedrich-Alexander University Erlangen-Nuremberg; Google

## Facts

- Every tested acquisition tool was subverted by at least one tested condition. Table 1 has six named tools and nine tool/format rows, tested on Windows 7 SP1; this is a bounded historical test. Source text: "every tested acquisition tool" (§3.1.1, printed S109, Table 1). source edition 2013-08; original documented statement; checked 2026-10-15. ^c2i-20261015-162-f1
- Modified WinPmem acquired the tested address space on a Windows 7 VM and a Windows 8 Ivy-Bridge machine with 4 GB RAM under the injected compromise conditions, including hidden memory. Source text: "both fully compromised systems" (§4.3, Evaluation, printed S113). source edition 2013-08; original documented statement; checked 2026-10-15. ^c2i-20261015-162-f2

## Views

Authors argue increased robustness raises adversarial engineering difficulty (§6). Credible mechanism argument, not immunity or a measured adversary-cost estimate. ^c2i-20261015-162-v1

## Summary

Hardware-informed acquisition reduces some OS dependence, but kernel execution, output integrity and translation trust remain (§5). Repeat counts are unspecified; hardware coverage is narrow. Live-image atomicity remains unresolved. No modern GPU-cluster validation.

## Key numbers

- Every tested acquisition tool was subverted by at least one tested condition. Table 1 has six named tools and nine tool/format rows, tested on Windows 7 SP1; this is a bounded historical test. (§3.1.1, printed S109, Table 1).
- Modified WinPmem acquired the tested address space on a Windows 7 VM and a Windows 8 Ivy-Bridge machine with 4 GB RAM under the injected compromise conditions, including hidden memory. (§4.3, Evaluation, printed S113).

## Methods and limits

Read the draft and targeted primary-source passages around two distinct fact blocks. No execution or independent replication. No duplicate or inbox-done filename match found. Unsampled draft claims and supporting references were not independently revalidated.

Read the draft and targeted primary-source passages around two distinct fact blocks. No execution or independent replication. No duplicate or inbox-done filename match found. Unsampled draft claims and supporting references were not independently revalidated.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Direct DFRWS helper route returned 403; existing 2024 Wayback capture supplied the primary PDF. No current-system or all-adversary guarantee is established.

## Versions and access

- https://dfrws.org/sites/default/files/session-files/2013_USA_paper-anti-forensic_resilient_memory_acquisition.pdf
- https://web.archive.org/web/2024id_/https://dfrws.org/sites/default/files/session-files/2013_USA_paper-anti-forensic_resilient_memory_acquisition.pdf

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot escher 2026-10-14/Anti-forensic resilient memory acquisition.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

### Facts checked in this import

- Table 1 has six named tools, nine tool/format rows; all failed at least one condition: "every tested acquisition tool" (S109, §3.1.1). Windows 7 SP1; PatchGuard disabled for testing. As of 2013-08; original source statement. ^c2imp20261015-95-f1

- Modified WinPmem recovered tested regions on a Windows 7 VM and Windows 8 Ivy-Bridge/4-GB machine: "both fully compromised systems" (S113, §4.3). Only the injected conditions. As of 2013-08; original source statement. ^c2imp20261015-95-f2

### Source check

Primary passage checks completed for the two Facts below. 

### Versions and access

- https://dfrws.org/sites/default/files/session-files/2013_USA_paper-anti-forensic_resilient_memory_acquisition.pdf
- https://web.archive.org/web/2024id_/https://dfrws.org/sites/default/files/session-files/2013_USA_paper-anti-forensic_resilient_memory_acquisition.pdf
