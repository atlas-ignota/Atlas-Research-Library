---
type: source
kind: paper
title: "Upgrade of the Process Control System for the Cryogenic Installation of the CERN LHC Atlas Liquid Argon Calorimeter"
author: ["Fluder, Czeslaw", "Fabre, Caroline", "Goralczyk, Lukasz", "Mastyna, Krzysztof", "Pezzetti, Marco", "Zmuda, Andrzej"]
issued: 2023-12-11
publisher: "JACoW Publishing, Geneva, Switzerland"
venue: "ICALEPCS 2023"
doi: "10.18429/JACOW-ICALEPCS2023-TUPDP091"
link: "https://jacow.org/icalepcs2023/doi/JACoW-ICALEPCS2023-TUPDP091.html"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Manual grid operation and restoration"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/CERN Cryogenic Controls - Tested Migration and Human-Supported Restoration.md"
license: "CC BY 4.0"
---

# Upgrade of the Process Control System for the Cryogenic Installation of the CERN LHC Atlas Liquid Argon Calorimeter

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Full six-page conference paper read; publisher lists December 2023 issuance.

The importer checked facts f1 and f3 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://proceedings.jacow.org/icalepcs2023/papers/tupdp091.pdf). Bibliography verified with the library bib helper using `10.18429/JACoW-ICALEPCS2023-TUPDP091`; identifier lookup and retraction flag succeeded.

## Who is behind it
CERN/AGH project engineers: direct implementation expertise, but developer reporting and institutional success incentives.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- Each of four programmable logic controller (PLC) configurations was "tested individually"; early failover-associated SCADA communication losses prompted a framework fix (§2, p.754). Source as of 2023-12-11. ^f1
- Critical alarms used "individual relays"; the design allowed one automatic failover before support intervention, with manual return (§§1–2, pp.753–754). Source as of 2023-12-11. ^f2
- February 2023 replacement needed approximately six hours per PLC to "restore the process"; under twelve hours was the planned interruption ceiling (§4, p.756). Source as of 2023-12-11. ^f3

## Views
Authors call the system "immune to PLC crashes" (Conclusion, p.756). Tested redundancy supports narrower confidence than immunity to common-mode or malicious failures. ^v1

## Summary
The control upgrade combines redundancy with a planned human-supported replacement process. Individual configuration testing revealed a communication issue that required correction before deployment. Redundant operation still allowed only one automatic failover before intervention. The actual replacement's recovery time therefore gives a different endpoint from failover continuity, and does not establish immunity to common-mode or hostile faults.

## Key numbers and locations
- Four PLC configurations tested; about six hours to restore the process per PLC during February 2023 replacement (§§2, 4, pp.754, 756; f 1, f 3).

## Methods and limits
Hardware fault tests and staged software checks by developers, process engineers and operations teams (§§2–3), not independent assessment. No repeated-trial counts, timing distributions or measured failover latency. Maintaining cryogenic conditions does not imply zero process interruption. Planned migration, not cyber-incident recovery; automatic continuity still depends on human repair.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f3 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
