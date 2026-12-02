---
type: "source"
kind: "paper"
title: "Analysis of Deep-Learning Methods in an ISO/TS 15066–Compliant Human–Robot Safety Framework"
author: ["Bricher, David","Müller, Andreas"]
issued: "2025-11-22"
publisher: "Sensors"
link: "http://dx.doi.org/10.3390/s25237136"
doi: "10.3390/s25237136"
arxiv: "2511.19094"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Humanoid robot functional safety and certification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Analysis of Deep-Learning Methods in an ISO/TS 15066–Compliant Human–Robot Safety Framework

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Institute of Robotics, Johannes Kepler University. PDF Funding: no external funding; Conflicts: none declared.

## Facts

- Cycle-time measurements of screwing tasks repeated ten times for each method; Table 6 gives body-part segmentation 22.78±0.37s versus laser scanner 26.98±0.59s (approximately 15.6% reduction). Source text: "repeated ten times" (§6.3, Cycle Time Analysis, PDF pp.16–17; Table 6 p.17). source edition 2025-11-22; original documented statement; checked 2026-10-15. ^c2i-20261015-152-f1
- Authors describe a performance and feasibility study rather than formal compliance. Source text: "not a certified or deployable safety system" (§1, Introduction, PDF p.2). source edition 2025-11-22; original documented statement; checked 2026-10-15. ^c2i-20261015-152-f2

## Views

Authors argue body-part-specific perception can improve task efficiency. This supports a demonstration, not proven safety equivalence to an industrial safeguard. ^c2i-20261015-152-v1

## Summary

Latency measurements span 300 seconds; segmentation’s observed maximum was 812ms. An observed maximum is not a validated worst-case bound. Mean position errors and standard deviations likewise do not guarantee containment.

Perception failures mean missing or out-of-range estimates, not all dangerous geometric errors. Classification averages cannot substitute for integrated hazard testing.

The no-additional-sensor baseline still uses conservative low speed; it is not unrestricted unsafe operation. Task-specific force/pressure calibration and a safety PLC do not certify the learned perception chain. Multi-person, fault-response and deployment validation remain needed.

## Key numbers

- Cycle-time measurements of screwing tasks repeated ten times for each method; Table 6 gives body-part segmentation 22.78±0.37s versus laser scanner 26.98±0.59s (approximately 15.6% reduction). (§6.3, Cycle Time Analysis, PDF pp.16–17; Table 6 p.17).

## Methods and limits

Dot reading record: Read arXiv methods/results and selected appendix tables; publisher metadata/conclusion checked. Figures/code uninspected. JKU developer study; no external funding or conflicts declared. Manuscript retains placeholder journal metadata.

Read draft and targeted primary-source passages around two quoted facts; no code execution, figure inspection or independent replication. Searched all sources and vault 10 sources by title, canonical URL and identifiers; no duplicate found. No matching inbox-done filename found.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. The phrase 'repeated ten times' also occurs in force/pressure calibration §5.1; the separately read §6.3 occurrence confirms the draft's cycle-trial claim. Do not cite the first search hit. Publisher HTML helper routes returned short challenge pages, not article text. The arXiv PDF is the primary text read; MDPI XML was readable through web search.

The dot draft reported this broader reading scope: Read arXiv methods/results and selected appendix tables; publisher metadata/conclusion checked. Figures/code uninspected. JKU developer study; no external funding or conflicts declared. Manuscript retains placeholder journal metadata.

## Versions and access

- https://doi.org/10.3390/s25237136
- https://arxiv.org/pdf/2511.19094
- https://www.mdpi.com/1424-8220/25/23/7136
- https://www.mdpi.com/1424-8220/25/23/7136/xml

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot 2026-10-15/Body-Part-Aware Robot Monitoring - Cycle-Time Gains Do Not Establish Safety Compliance.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. Verified the second occurrence of repeated ten times, in §6.3 Cycle Time Analysis, and Table 6: 22.78 seconds for body-part segmentation versus 26.98 for the laser scanner. The first occurrence concerns force/pressure tests and does not verify cycle-time replication.

### Facts checked in this import

- Cycle trials were “repeated ten times” per method (§6.3). Body-part segmentation averaged 22.78 seconds versus laser-scanner 26.98 seconds (Table 6), approximately 15.6% less time. As of 2025-11-22; original source statement. ^c2imp20261015-99-f1

- Authors say “not a certified or deployable safety system” (§1), despite compliance language in the title. As of 2025-11-22; original source statement. ^c2imp20261015-99-f2

### Source check

Primary passage checks completed for the two Facts below. Verified the second occurrence of repeated ten times, in §6.3 Cycle Time Analysis, and Table 6: 22.78 seconds for body-part segmentation versus 26.98 for the laser scanner. The first occurrence concerns force/pressure tests and does not verify cycle-time replication.

### Versions and access

- https://doi.org/10.3390/s25237136
- https://arxiv.org/pdf/2511.19094
