---
type: "source"
kind: "report"
title: "NRC Fact-Finding Task Force report on the ATWS event at Salem Nuclear Generating Station, Unit 1, on February 25, 1983"
author: ["U.S. Nuclear Regulatory Commission, Region I Task Force"]
issued: "1983-03-01"
publisher: "Office of Scientific and Technical Information (OSTI)"
link: "http://dx.doi.org/10.2172/6391289"
doi: "10.2172/6391289"
report-number: "NUREG-0977"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["Nuclear reactor shutdown reliability and common-cause failure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# NRC Fact-Finding Task Force report on the ATWS event at Salem Nuclear Generating Station, Unit 1, on February 25, 1983

**Provenance.** NRC Region I fact-finding report, located through OSTI's public API and read from its original scanned PDF. Read the summary, system description, operational sequences, operator response and management findings; appendices were searched, not independently re-investigated. DOI bibliography verified. Printed pp.2-3 and 2-6 were visually checked for the event clocks. The cover and DOI title name February 25, while the report also investigates February 22.

**Who is behind it.** NRC Region I task force led by W. J. Raymond; chartered March 1, 1983 to investigate factual and management controls behind the Salem event. Uses licensee records, interviews and inspectors' findings. It explicitly calls parts of its operator-decision discussion subjective and does not present a detailed plant-transient simulation.

## Facts

- On February 22, 1983, loss of a bus and main feedwater at about 20% power produced a low-low steam-generator-level automatic trip demand. The report records manual scram "3.6 seconds after the low-low SG level demand signal" (p.2-3). Both breakers opened and reactor shutdown followed that manual signal; operators verified inserted rods and falling power. Original NRC reconstruction, as of March 1983. This is the demand-to-manual-scram interval, not a separately measured time to a specified neutron-power threshold. ^f1
- On February 25, at about 12% power, the automatic trip signal occurred at 12:21:43 a.m.; the manual trip opened the breakers at 12:22:08 a.m.: "the control rods dropped into the core" (pp.2-5–2-6). The narrative calls the interval "about 25 seconds" (p.2-6). Original reconstruction as of March 1983. Its introductory description rounds this to about 30 seconds (p.1-1); the detailed chronology is the more precise record. ^f2
- The automatic path actuated undervoltage attachments; the manual switch also energized shunt attachments: "this energizes the shunt trip attachment and deenergizes the undervoltage trip attachment" (p.1-3). Original system description, March 1983. Thus the successful manual trip used a physically different breaker actuator as well as the undervoltage path. ^f3
- Initial investigation found mechanical binding of the undervoltage latch mechanisms, while later tests verified SSPS circuitry operable and reproduced breaker failures (pp.1-1, 2-6). The record says "both A and B reactor breakers failed repeated tests" (p.2-6). The footnote cautions that counts of individual tests/failures differed between licensee documents and were unresolved. Original findings, March 1983. ^f4
- The task force found the breakers had not been in a preventive-maintenance programme: "Nor have the reactor trip breakers been included in a preventive maintenance program" (Summary). It also found safety classification, procurement, maintenance traceability and review deficiencies. Original regulatory investigation, March 1983. ^f5

## Views

- The task force regarded both operator interventions as placing the reactor safely shut down despite the automatic-trip failures; it found no resulting plant damage (Summary and §2). This is the investigators' event assessment, not evidence that manual intervention would suffice for a severe full-power ATWS. ^v1

## Summary

This is the principal event-level source for the two Salem automatic-stop failures. The underlying protection logic called for shutdown, but both redundant trip breakers failed to open through their automatic undervoltage attachments. Manual operation succeeded through the shunt-trip route. The detailed accounts distinguish the two recovery intervals: 3.6 seconds on February 22 and about 25 seconds on February 25. Neither is a fleet distribution of human response times.

February 22 involved a complicated loss-of-bus transient and multiple alarms. The operator was already directed to trip based on degrading conditions; the automatic failure was not correctly recognized in the post-trip review. February 25 was more readily recognizable: operators initially announced a trip on seeing the demand annunciator, then checked rod and turbine indications and discovered the reactor had not tripped. The report separates the command from its physical outcome.

The investigation reaches beyond the failed attachments to maintenance, safety classification, procurement, breaker interchangeability and inadequate analysis of preceding problems. The first event's recorded sequence could have exposed the automatic failure before the second event. The report therefore supports reading the subsequent requirements as both equipment changes and an organizational requirement to understand shutdown behavior before restart.

## Key numbers

- February 22: approximately 20% power, manual scram 3.6 seconds after automatic demand (pp.2-1–2-3).
- February 25: approximately 12% power, 12:21:43 demand and 12:22:08 manual trip, about 25 seconds (pp.2-5–2-6).

## Methods and limits

- Record reconstruction and interviews; no independently measured fission-stop latency finer than the reported breaker/scram observations.
- Read alongside [[Salem generic implications - NUREG-1000 Volume 1]] and [[Salem required actions - Generic Letter 83-28]] for recommendations and subsequent requirements.
