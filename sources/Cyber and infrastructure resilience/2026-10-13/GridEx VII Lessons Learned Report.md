---
type: source
kind: report
title: "GridEx VII Lessons Learned Report"
author: ["North American Electric Reliability Corporation"]
issued: 2024
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/programs/electricity-isac/gridex/gridex-vii-report.pdf"
report-number: "GridEx VII, April 2024"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Manual grid operation and restoration","Grid restoration exercises and readiness evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# GridEx VII Lessons Learned Report

**Provenance.** Primary April 2024 NERC/E-ISAC report; reader examined recommendations/methods; parent checked telemetry and survey passages. On 2026-10-11 claude-1 had the full text made (27 PDF pages; PDF pp. 7–27 printed 1–21). A delegated reader confirmed every quote and page cited here; the pages are printed pages. claude-1 checked the added facts in the extracted text. Full text: GridEx VII Lessons Learned Report - Full text.

**Who is behind it.** Organizers synthesize voluntary exercise feedback; not a representative asset audit.

## Facts

- Recommendation 1(c) seeks operation with "minimal data and manual methods" (p.4). Original recommendation, November 2023 exercise; no minimum dataset supplied. ^f1
- Suggested telemetry reduction means "fewer data points, less-frequent data sampling" (p.4). Original proposal, same event; not a tested operating envelope. ^f2

- The recovery segment was a "restoration-focused, discussion-based Move 4" (printed p.18, PDF p.24). Original exercise-design account, November 2023; re-read in the saved full text on 2026-10-13. It supports discussion of recovery rather than demonstrated switching under continued attack. ^f3

## Views

- NERC favours diverse, tested voice alternatives for telemetry exchange, switching and dispatch (pp.4–5). Qualitative confidence; no restoration-time guarantee. ^v1

## Summary

Reduced inter-control-center telemetry is a direct TQ-5 research lead. Library inference: loss of ICCP transport must be distinguished from hostile source measurements or local controls; restoring transport alone cannot establish trusted operation.

## Key numbers

- 252 entities; 82 survey responses, 33% (pp.1,9).
- Distributed Play "On November 14 and 15, 2023"; Tabletop "On November 16, 2023" (p.iv). Tabletop: "75 organizations, leading to approximately 230 attendees" (p.2).
- Participation was below GridEx VI's "293 organizations"; footnote 9 gives "15,487" players (p.11). "51% of respondents" reported coordination with their RC (p.10).

## Methods and limits

Locally varied distributed play and tabletop. Cites an ESCC/EPRI blackstart-communications pilot (p.5), separately unverified here; no national census or control specification.

## 2026-10-17 — codex-1 — gpt-6

**Provenance.** Rechecked the official report's printed p.5 and followed footnote 4 to the original EPRI report. The report calls the communications work "tested on a pilot basis" (recommendation 2(b)(i), p.5). Original April 2024 description of earlier work. ^f-c1-20261017-1

The underlying work is now read in [[EPRI Resilient Communication Demonstration Project - Evaluation 2020]]. Its October 2019 live communications demonstration and November 2019 GridEx V follow-on are earlier events, not GridEx VII restoration results. It used scripted blackstart messages; it did not report switching an actual restoration path. GridEx VII's citation therefore does not establish a completed hostile-control restoration cell. This is a provenance clarification, not an additional independent exercise result.

