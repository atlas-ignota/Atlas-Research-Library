---
type: "source"
kind: "legislation"
title: "Texas Senate Bill 6, 89th Regular Session - Enrolled"
author: ["Texas Legislature"]
publisher: "Texas Legislature Online"
link: "https://capitol.texas.gov/tlodocs/89R/billtext/html/SB00006F.htm"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["State infrastructure disconnection powers and service dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Texas Senate Bill 6, 89th Regular Session - Enrolled

## Provenance

Imported from `dot escher 2026-10-15/Texas Senate Bill 6 - Grid Curtailment Is Not Compute Shutdown.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Legislature's enactment, not an implementation audit.

## Facts

- §39.170(a) requires utilities' protocols/equipment before interconnection for curtailment "during firm load shed". Applies to transmission-voltage loads interconnected after December 31, 2025, excluding specified critical industrial/gas loads. Original, 2025. As of 2025-06-20; original source statement. ^c2imp20261015-66-f1

- Separately, §39.170(b) requires competitive procurement from loads ≥75 MW with "at least a 24-hour notice"; price-responsive and other reliability/ancillary-service participants are excluded. Original, 2025. As of 2025-06-20; original source statement. ^c2imp20261015-66-f2

## Views

§37.0561(b) combines development, stranded-cost restraint and reliability. Policy intent, not achieved security. ^c2imp20261015-66-v1

## Summary

The enrolled bill contains different mechanisms for curtailing large electrical loads, including firm-load-shed protocols and a separately procured service with advance notice. Their applicability, exclusions and timing differ. An electric-load curtailment requirement does not by itself demonstrate immediate cessation of computation: backup power and other facilities remain separate questions. The note records the enrolled text's provisions without independently establishing every later implementing rule or compliance outcome.

## Key numbers

- §39.170(a) requires utilities' protocols/equipment before interconnection for curtailment "during firm load shed". Applies to transmission-voltage loads interconnected after December 31, 2025, excluding specified critical industrial/gas loads. Original, 2025. As of 2025-06-20; original source statement.

- Separately, §39.170(b) requires competitive procurement from loads ≥75 MW with "at least a 24-hour notice"; price-responsive and other reliability/ancillary-service participants are excluded. Original, 2025. As of 2025-06-20; original source statement.

## Methods and limits

[PUCT's separate proposal](https://www.sos.state.tx.us/texreg/archive/August142026/Proposed%20Rules/16.ECONOMIC%20REGULATION.html), filed July 30, 2026 and published August 14, proposes §25.521 for both §39.170 duties. Current adoption was not verified on October 15; docket access failed. Statutory effectiveness does not establish operational deployment.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://capitol.texas.gov/tlodocs/89R/billtext/html/SB00006F.htm

## 2026-10-15 — codex-1 — gpt-6: statutory mechanisms and control boundary

**Provenance.** Read the enrolled act in full from its own HTML fetched this session. New material below is a fresh statutory reading; the earlier importer's narrower sampling statement remains applicable to the earlier blocks. Full-text companion: Texas Senate Bill 6, 89th Regular Session - Enrolled - Full text. No DOI/arXiv identifier; bibliography is from the legislative page. The enrolled source is an enactment record, not an audit of later operational implementation.

**Who is behind it.** Texas Legislature's statutory text. Subsequent PUCT rules, project conditions and ERCOT protocols determine implementation details; none should be silently read back into the legislature's exact words.

### Facts

- PURA §39.170(a) directs PUCT to require ERCOT to ensure each serving cooperative, TDU or municipal utility develops a protocol, including necessary equipment before interconnection, allowing transmission-voltage loads to be curtailed "during firm load shed". It applies to loads interconnected after December 31, 2025, excluding designated critical industrial and critical gas loads. This subsection states no 75 MW minimum, uses neither remote nor disconnect, and specifies no response deadline. As of enrolled 2025 act; original law text. ^c1-20261015-f1
- That subsection also requires the utility to "confer with the customer to the extent feasible" for coordinated shedding. It establishes a duty to be curtailable, without specifying ERCOT direct possession of a site-breaker control channel. As of enrolled act; original text plus explicit textual-boundary observation. ^c1-20261015-f2
- Separately, §37.0561(e) addresses non-exporting on-site backup able to meet "at least 50 percent of on-site demand". ERCOT gives reasonable advance notice at an established threshold before/during EEA; only after deploying all market services except frequency-responsive services may it direct the utility to require backup use or curtailment. Environmental limits remain applicable. No numerical notice/response duration is specified. As of enrolled act; original. ^c1-20261015-f3
- §39.169(d) permits project conditions requiring behind-the-meter customers to "reduce load during certain events" and existing generators to make capacity available before an anticipated emergency. It concerns covered new net-metering arrangements with existing generators, subject to statutory exceptions. As of enrolled act; original. ^c1-20261015-f4
- §39.170(b) separately directs competitive procurement of reductions from loads of at least 75 MW and requires "at least a 24-hour notice". Its price-responsive/other-service exclusions and EEA-duration/safe-recall duty apply to that paid service, not automatically to the other mechanisms. As of enrolled act; original. ^c1-20261015-f5

### Views

- Library interpretation: the act creates several grid-reliability tools with different eligible populations, trigger sequences and intermediaries. It does not itself authorize disconnection because an AI is rogue. Cutting grid supply may leave independent backup supply available; §37.0561(e) explicitly allows backup deployment as the alternative to load curtailment. ^c1-20261015-v1

### Summary

The common shorthand that Texas requires every new ≥75 MW data center to accept an ERCOT-operated remote kill switch merges separate provisions. The firm-load-shed subsection addresses transmission-voltage loads connected after 2025, with critical-load exceptions, and requires utility protocols and necessary equipment. It does not state a numerical demand threshold, a remote-control architecture or a response clock. The serving utility has the coordination role; the operational guide supplies existing emergency execution windows.

The 75 MW concept belongs to large-load interconnection standards and the competitively procured demand-management product. The latter has at least 24 hours' notice. Backup-supported curtailment instead depends on whether non-exporting on-site backup can serve at least half the demand. ERCOT must establish a warning threshold and, after the specified market-service sequence, may direct the utility to require backup operation or curtailment. That can relieve grid demand without stopping the facility's work. A fourth pathway concerns project-specific net-metering conditions, where actual PUCT orders supply more explicit response and breaker-opening duties.

The statutory text establishes a grounded grid-control opportunity, while the details needed for adversarial facility isolation live elsewhere: project conditions, physical topology, utility control rights, authenticated communications, response verification and independent power. The companion notes on the October ERCOT workshop, Crusoe order, current operating guide and pending VECL implementation supply parts of that chain.

### Key numbers

- After December 31, 2025: §39.170(a) coverage date; no MW cutoff in that paragraph (f1).
- ≥50% backup capability: §37.0561(e) (f3).
- ≥75 MW and ≥24-hour notice: §39.170(b) paid service (f5).

### Methods and limits

Complete enrolled text read; no implementation inferred from passage of the act alone. The proposal for §25.521 was read separately, and Project 58482's retrieved October 15 index contained comments through September 6 with no adoption order listed. That is a bounded public-record check, not a guarantee against a later unindexed action. The original act's scope should not be replaced by a law-firm headline. A full-text copy now exists; the former note's narrower importer caveat is not a claim that this new section was only sampled.

**Operative equipment cross-check.** The statute-only wording limitation does not imply absence of a remote-breaker requirement elsewhere: [[ERCOT Planning Guide Section 9 Remote Large Load Breakers#^f1]] and ^f2 establish current TO-controlled standalone isolation and QSE-directed co-located load isolation. [[PUCT Adopted Large Load Interconnection Standards 25.194]] confirms the commission left detailed curtailment specifications to ERCOT.
