---
type: "source"
accessed: "2026-10-18"
areas: ["AI security and control"]
topics: ["Launch flight termination and range safety"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Autonomous Flight Safety System September 27, 2005, Aircraft Test"
author: ["Simpson, James C."]
issued: "2005-11-28"
publisher: "NASA Kennedy Space Center, Applied Technology Directorate"
link: "https://ntrs.nasa.gov/citations/20120003576"
report-number: "KSC-KT-7971, Revision Basic"
tier: 1
---

# Autonomous Flight Safety System September 27, 2005, Aircraft Test

## Provenance
Read NASA's original report PDF obtained through NTRS. Cover and approval page date it November 28, 2005; September 27 is the test date, not the publication date. Located through NASA developmental-test citations.

NASA AFSS aircraft test 2005 - Measured rule-to-command timing - Full text

## Who is behind it
NASA developer test report by James C. Simpson, with named software-engineering concurrence. A single small experimental flight test of the rules/software chain; developers evaluate their own prototype. Cover states the document contains no export-controlled technical data.

## Facts
- Aircraft test occurred September 27, 2005 near KSC using a "privatelyowned single-engine plane" (§1, Introduction; spacing as extracted). This followed a February 2005 road test. As of November 28, 2005; original experiment report. ^f1
- The installed experimental system was "a subset of the final multiprocessor/sensor design" with one computer, one GPS receiver and a battery; recorded messages updated at "10 Hz" (§2, Hardware). As of the test; original configuration. Redundant final-design ambitions are not redundancy demonstrated in this aircraft setup. ^f2
- "Time permitted two passes through the test scenario" (§3, Results). The tested rules included moving/exit gates, predicted-impact and present-position corridor violations, plus a green-time rule. As of September 27, 2005; original test record. ^f3
- Thresholds were configured at 0.3 s for ARM and 0.5 s for DESTRUCT: "Both of these times were verified using the recorded data for all violations" (§3, Time to Arm/Destruct). The report allows actual times "within ± 0.1 s" from processing, assumptions and tolerance. As of September 27, 2005; original logged command timing, not physical destruction time. ^f4

## Views
- Simpson calls the test simple but valuable and reports the hardware performed as expected (§4). The planned next step was a sounding-rocket test; no statistical reliability claim is established by two aircraft passes. ^v1

## Summary
NASA placed a prototype autonomous rule evaluator in a light aircraft and flew it through a deliberately constructed set of boundary and event scenarios. This is useful early empirical evidence because the report specifies hardware, rule definitions, logging frequency and observed command timing, rather than only asserting that autonomy is faster.

The software's ARM and DESTRUCT outputs were configured to follow rule violations after 0.3 and 0.5 seconds. The recorded data verified those thresholds for the observed violations, allowing approximately a tenth of a second of variation. These are configured and verified software-command timings. They cannot be treated as violation-to-complete-vehicle-breakup measurements, and the aircraft was not a sacrificial rocket with a live destructive chain.

The test flew two passes. It exercised a subset of final intended hardware with a single processor and GPS receiver, so it is not a qualification demonstration of the proposed redundant system under launch vibration, thermal loads or vehicle breakup. Figures plot the flight and rule events, but this note does not extract numerical values from their raster plots. The result belongs between a design requirement and an operational safety record: genuine measured prototype behavior with a narrow scope and small sample.

## Key numbers
- September 27, 2005 experiment; November 28 report (§1 and cover).
- Two passes, 10-Hz recorded messages, 0.3-s ARM and 0.5-s DESTRUCT settings with ±0.1-s variation (§§2–3; ^f2–^f4).

## Methods and limits
Developer flight test, not fault-on-demand reliability estimation or physical termination of a rocket. Text/OCR of figures is noisy; no table or plot alignment inferred.
