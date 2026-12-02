---
type: source
kind: report
title: "Resilient Communication Demonstration Project: Demonstration Evaluation Report"
author: ["Electric Power Research Institute"]
issued: 2020-03
publisher: "Electric Power Research Institute"
link: "https://www.epri.com/research/products/000000003002017908"
report-number: "3002017908"
accessed: 2026-10-17
license: "Copyright 2020 EPRI; all rights reserved; no republication licence identified."
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Manual grid operation and restoration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Resilient Communication Demonstration Project: Demonstration Evaluation Report

## Provenance

Original March 2020 final report, obtained through EPRI's [public PDF endpoint](https://restservice.epri.com/publicdownload/000000003002017908/0/Product), following GridEx VII p.5 footnote 4. Read the abstract, executive summary, design, technologies, test methods, evaluation narrative and conclusions; inspected the appendix's test sequence. Printed section-page numbers below. The cover identifies this as the final report; EPRI's June 2020 ICCS newsletter calls the same product a draft, so the document's own designation is used. No DOI located.

The 70-page PDF is publicly downloadable, but its notice says "All rights reserved." (copyright page). No licence permitting republication was found; the library retains this reading note and public link rather than a full copy.

## Who is behind it

EPRI produced and sponsored the research to inform the ESCC Resilient Communications Working Group. J. Herman was principal investigator and project manager. PJM, NYPA and Southern Company hosted core sites; other utilities, E-ISAC and commercial communications vendors participated. This is a first-party demonstration evaluation, with vendor installation/troubleshooting assistance, rather than independent certification. No separate third-party funding is identified in the acknowledgments.

## Facts

- The live demonstration occurred on 25 October 2019 at three core control centers, with five procured solutions: one interoperability platform, GEO satellite, two LEO satellite systems and HF radio. Its operational traffic consisted of "scripts that simulated black start activities" (§1, p.1-3). Original test description, reported March 2020; not a physical blackstart or resynchronization. ^f1
- The RCWG assessment distinguished two early restoration stages judged supportable by voice from later stages requiring data: "later stages require data connectivity" (p.1-3). Original project scoping, as of March 2020; no validated minimum measurement list accompanies this statement. ^f2
- Integration used Mutualink at PJM, Southern Company and NYPA; the two-hop Stallion/Intelsat GEO design avoided intermediate ground stations/gateways. EPRI reports "successful conference calls" (pp.3-4–3-5, 6-1). Original demonstration account, October–November 2019; does not establish autonomous operation through a real regional blackout. ^f3
- During the live event neither LEO solution nor HF completed the required three-core-site conference; HF failed its required "three-way connection" (p.6-2). Original March 2020 evaluation. Iridium had completed such a call before the event; Globalstar never did, with an integration problem suspected. ^f4

## Views

- EPRI judges the limited test promising for a temporary emergency communications capability, but recommends more sites, longer testing, a laboratory integration step, EMP testing, and documented maintenance and procedures (pp.6-2–6-3). These are qualitative engineering judgments, not measured all-hazards survival or nationwide scalability. ^v1
- EPRI attributes the HF conference difficulty partly to having only one NOC operator console and, elsewhere, inadequate operator training. Its suggestion that more consoles would have enabled the conference is a counterfactual, not a successful test (pp.5-10, 6-2). ^v2

## Summary

This is the underlying pilot cited in GridEx VII, rather than a pilot conducted during GridEx VII itself. The main test was in October 2019; temporary installations then supported GridEx V in November 2019. The design connected three distant control centers and edge endpoints at generating plants, substations and neighboring organizations. A local interoperability workstation bridged different voice systems. Procurement sought independence from terrestrial commercial communications providers, while some tested paths still depended on vendor networks, remote base stations, or a network operations center. Those dependencies must be evaluated by path rather than inferred from a technology label.

The GEO links and interoperability platform met the principal conferencing function. LEO and HF results were mixed, including failures of the required three-way call. Troubleshooting and training were substantial parts of the exercise. Systems were installed and commissioned before the event; this was not a measured rapid deployment from storage. The authors recommend a larger and longer trial and testing under adverse propagation and weather conditions. Cyber benefits are argued from isolation; the report does not describe an adversarial compromise test.

Voice traffic followed scripts representing grid-state assessment, blackstart and initial restoration. Opportunistic ping and throughput measurements examined data capabilities, but the paper's principal endpoint was successful voice communication, not trusted sensor acquisition, breaker operation or island synchronization. The report consequently supplies a concrete communications design and failure record, without an end-to-end restoration-cell demonstration.

## Key numbers

- Three core sites and five procured solutions: abstract and pp.2-1, 6-1; see f1.
- 25 October 2019 live test; GridEx V follow-on on 13–14 November 2019: pp.1-6, 6-1.
- Approximately six hours includes voice testing and subsequent data measurement (p.5-3); it is not a restoration duration.
- Data-table latency/throughput values are deliberately omitted: the flattened extraction was not checked against rendered table rows.

## Methods and limits

Small, short, volunteer demonstration at real control centers, using scripted messages, connection-attempt records, subjective voice-quality scoring and ancillary network measurements. Vendor help was available. No regional power loss, hostile measurement source, persistent malicious local controller or completed physical restoration is reported. Individual satphone numbers were redacted in the published PDF; none are reproduced here.
