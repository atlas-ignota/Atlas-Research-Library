---
type: "source"
kind: "report"
title: "In-flight upset, 154 km west of Learmonth, WA, 7 October 2008, VH-QPA, Airbus A330-303"
author: ["Australian Transport Safety Bureau"]
issued: "2011-12-19"
publisher: "Australian Transport Safety Bureau"
link: "https://www.atsb.gov.au/investigations/ao-2008-070"
report-number: "AO-2008-070"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Diverse AI monitors and common-cause failure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Qantas 72 — shared command/monitor specification

## Provenance
Read selected flight-control architecture and investigation findings in the [ATSB final report](https://www.atsb.gov.au/sites/default/files/investigation-reports/ao2008070.pdf), with delegated reading of §§2.1–2.6 and §5.2. Official investigation page dates release to 2011-12-19; PDF says December 2011. Found through dissimilar flight-control searches. Downloaded 18394441851da24f.txt; this note does not claim a full 313-page audit.

## Who is behind it
Australia's independent transport-safety investigator, reporting technical investigation of a 2008 A330 upset. Manufacturer information supports the reconstruction but ATSB supplies the conclusions. Exact upstream ADIRU hardware-trigger mechanism remained unresolved; suggestions such as a particle strike are possibilities, not established causes.

## Facts
- The flight-control computer command/monitor software was “developed by different teams using the same specification” (§2.1.2, p.69). As of the 2011 investigation; primary investigator's description of the installed architecture. ^f1
- Repeated bad angle-of-attack spikes about 1.2 seconds apart from one air-data unit triggered a shared algorithm limitation and erroneous pitch-down commands despite two other units supplying normal data (§§2.1, 5.2, pp.70–76, 192–196). ATSB says: “None of these activities identified the design limitation” (executive summary, p.xvi), referring to review, safety assessment, validation and testing. Original investigation of 2008 event. ^f2
- ATSB identified one known flightpath event in over 28 million A330/A340 flight hours, versus three upstream data-spike events in over 128 million ADIRU unit-hours (executive summary, pp.xv–xvii). The relevant source phrase is “over 28 million flight hours.” As of 2011; original investigator's exposure context, with distinct denominators. ^f3

## Views
- ATSB emphasizes defenses against unexpected complex data patterns and redesigned angle-of-attack logic. It classified the effect as hazardous, and judged the observed frequency within the then-applicable hazardous range (executive summary; §5.2). This does not establish a catastrophic failure probability or invalidate certification as a whole. ^v1

## Summary
The architecture used dissimilar hardware/software and command-versus-monitor computations to detect discrepancies. Independent teams implemented a shared specification. A common requirement/algorithm blind spot survived those protections: rare spike timing could pass the angle-of-attack processing logic, even though redundant air-data sources existed.

This is close to the AI monitor analogy because a monitor can reproduce the actor's reasoning and miss the same unusual case. It is not evidence that two independent teams wrote identical coding bugs. The failure mechanism was in the shared functional treatment of input sequences, and the command and monitor computations were consistent with each other.

The report's exposure figures describe one documented algorithm outcome and a different upstream unit failure mode. They cannot be divided or pooled as the joint-failure rate of independently built software. They also do not reveal all latent misses, which demand rates would activate the defect, or how modern systems compare.

## Key numbers
- About 1.2-second spike separation; one flightpath event in >28 million aircraft flight hours; three spike events in >128 million unit-hours (f2–f3).

## Methods and limits
- Detailed single-occurrence investigation plus fleet context; no controlled pairwise-independence experiment. Shared specification and temporal data pattern, not demonstrated intentional collusion or unrelated independent software bugs.
