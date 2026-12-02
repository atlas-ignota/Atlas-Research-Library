---
type: "source"
kind: "report"
title: "Time Synchronization in the Electric Power System"
author: ["North American Synchrophasor Initiative Time Synchronization Task Force"]
issued: "2017"
publisher: "North American Synchrophasor Initiative / Pacific Northwest National Laboratory"
link: "https://www.naspi.org/sites/default/files/reference_documents/tstf_electric_power_system_report_pnnl_26331_march_2017_0.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
report-number: "NASPI-2017-TR-001; PNNL-26331"
status: "unreviewed"
standing: "noncanonical"
---

# Time Synchronization in the Electric Power System

**Provenance.** Read contributors, introduction, grid uses (§4), holdover (§5.3), timing distribution (§5.5), remedies and recommendations (§§7–8). Other sections were searched/skipped selectively. Public March 2017 report; full-text reproduction basis remains for a later rights/conversion pass.

**Who is behind it.** NASPI's task force includes utilities, NIST/ORNL/PNNL, SEL, NetInsight and other technical contributors; Alison Silverstein is a principal contributor. Government-sponsored collaborative engineering report, with both vendor and operator interests. Guidance and collected experience, not a regulatory standard or representative survey.

## Facts

- In its conventional-protection discussion, relays "do not rely on precise time" for tripping (§4.1, p.19). As of March 2017; engineering overview with GPS-dependent exceptions elsewhere, not a statement covering every 87L/process-bus scheme. ^f1
- Traveling-wave fault location requires accurate relative arrival-time measurement at line ends; synchrophasor automatic controls need accurate common time (§4.1, pp.19–20). The latter specifies "1 microsecond" absolute accuracy (p.20). As of 2017; technical guidance, not measured installed performance. ^f2
- Incorrect timestamps can drop PMU data, choke PDC processing or align different physical instants (§4.4, p.25). The report quotes a BPA account of losing "two 500 kV lines"; this repeats Martin's workshop comments via the RNT Foundation, not a second incident. Original [BPA slides](https://www.nist.gov/system/files/documents/2016/11/02/02_martin_timing_needs_for_power_industry_final.pdf) read separately. ^f3
- It describes IRIG-B and growing IEEE 1588 distribution, including the "PTP Profile for Power Systems" and IEC 61850-9-3 utility profile (§§4.3, 5.5, 7.4). As of 2017; these distribute time and do not establish independent generation of UTC. ^f4

## Views

- NASPI recommends "Back-up time sources independent of GNSS" (§7.3, p.44) and warns against sole-GPS timing for mission-critical applications (§8, p.49). It calls for testing and reporting time uncertainty through the full timing chain. ^v1

## Summary

This report is the broadest grid-specific map of timing functions found in this review. Event recorders and conventional relays use time to reconstruct events, while selected distributed measurement and control applications use it during operation. The report's general conventional-relay statement must be read alongside its explicit bad-GPS differential-protection incident.

Common time, accurate UTC and prompt data delivery are separate requirements. Local devices can remain synchronized to each other even as they lose accuracy against UTC, and a perfectly timestamped measurement may arrive too late for its application. PTP/IRIG-B are delivery mechanisms whose original source and distribution equipment must also be assessed.

Holdover varies with oscillator quality and application tolerance. A substation may share a better clock across devices, but a disciplined GPS clock is not an independent reference simply because it contains an oscillator. The report favors diverse sources, explicit uncertainty, application behavior on bad data, and conformance/interoperability tests. Its installed-practice descriptions are historical and do not establish current fleet coverage.

## Key numbers

- Synchrophasor automatic-control target: 1 μs absolute accuracy (§4.1, p.20).
- No Table 4 oscillator-duration rows are copied: their extracted row alignment was not visually checked. This report is not an installed holdover inventory.

## Methods and limits

Multistakeholder engineering synthesis and cited incidents, with many forward-looking applications. PRC-002/PRC-018 descriptions reflect 2017 editions; current mandatory text was not independently checked here. Do not transfer leap-second effects to the January 2016 GPS anomaly without event-specific evidence.
