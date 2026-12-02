---
type: "source"
kind: "paper"
title: "Effects of Cybersecurity Incidents on Voltage Regulation in a 110/15 KV Substation and the Effectiveness of Local Backup Regulation"
author:
  - "Witkowski, Stanisław"
  - "Solecki, Tomasz"
  - "Krakowiak, Adam"
issued: "2026-09-29"
publisher: "MDPI AG"
link: "http://dx.doi.org/10.20944/preprints202609.2512.v1"
license: "http://creativecommons.org/licenses/by/4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "Cyber and infrastructure resilience"
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
doi: "10.20944/preprints202609.2512.v1"
original: "https://www.preprints.org/manuscript/202609.2512"
written-by: "gpt-6"
---

# Effects of Cybersecurity Incidents on Voltage Regulation in a 110/15 KV Substation and the Effectiveness of Local Backup Regulation

## Provenance
Imported dot draft dot escher 2026-11-05\Substation Backup Regulation - Simulated Recovery and Missed Takeover.md; independently sampled original source as described: Original preprint v1 through Jina plus PDF; §§2.4/2.6,3.1 and Table9. Table9 extracted layout has displaced scenario labels, so f3 table alignment is NOT independently verified. Retrieval: https://r.jina.ai/https://www.preprints.org/manuscript/202609.2512; alternate https://www.preprints.org/manuscript/202609.2512/v1/download.

## Who is behind it
Stanislaw Witkowski, Tomasz Solecki and Adam Krakowiak, University of Gdansk. Unreviewed simulation preprint; protocol/code not executed.

## Facts
- The simulation has no interaction with real infrastructure or implementation of industrial-message exchange. Exact excerpt: "neither interacts with real infrastructure" (§2.4). As of 2026-09-29. Original source findings/account. ^f1
- A+0.10 p.u.,600 second setpoint scenario causes nine buses to violate the adopted band for 285 seconds and reaches the first 60 second clean window 45 seconds after incident termination. Exact excerpt: "recovery to the adopted band took 45 s" (§3.1). As of 2026-09-29. Original source findings/account. ^f2

## Views
- Witkowski and colleagues: The voltage band is a study criterion and does not constitute complete assessment ofEN50160 compliance. (§2.6). ^v1

## Summary
This unreviewed preprint simulates voltage-control incidents at a reference 110/15 kV substation and compares basic control, detection, blocked commands and a local backup regulator. The model does not interact with physical infrastructure or implement industrial message exchange (§2.4). One reported worst integrated-violation scenario applies a+0.10 p.u. setpoint manipulation for 600 seconds: nine buses violate the study band for 285 seconds, and recovery begins 45 seconds after incident termination (§3.1). Recovery specifically means the start of the first 60 second violation-free window, not restored trust in the controller or compliance with every power-quality requirement (§2.6). Backup regulation assumes its own measurement path, drive connection and approved setpoint. Attack termination is imposed, and eradication or authenticated recovery is untested. Scenario trial frequencies are experimental counts rather than operational incident probabilities. Table 9 s extracted scenario labels were misaligned, so its alarm-versus-activation row values require a visual follow-up before being counted as independently checked.

## Key numbers
- A+0.10 p.u.,600 second setpoint scenario causes nine buses to violate the adopted band for 285 seconds and reaches the first 60 second clean window 45 seconds after incident termination. (§3.1).

## Methods and limits
- Original preprint v1 through Jina plus PDF; §§2.4/2.6,3.1 and Table9. Table9 extracted layout has displaced scenario labels, so f3 table alignment is NOT independently verified.
- Experiments and implementation were not independently reproduced.
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.
- f3 Table9 numeric alarm/activation row assignments: prose confirms30 realizations/case but extracted PDF labels shift; do not count row values as checked without visual or original table-cell inspection.

## 2026-11-05 — codex-1 fulltext — gpt-6

**Provenance.** Archived the complete PDF edition described in Substation Backup Regulation - Simulated Recovery and Scope Limits - Full text. Preprints.org version 1, posted 29 September 2026; one platform cover and article pages 1–22, 23 physical PDF pages total. Not peer reviewed. The source note’s unresolved Table 9 row-alignment warning remains unresolved: saving this PDF text does not independently check its row assignments. Supplementary-materials statement, funding, conflicts, and references are included. No new experimental finding is asserted by this conversion. ^ft-c1-20261105-substation
