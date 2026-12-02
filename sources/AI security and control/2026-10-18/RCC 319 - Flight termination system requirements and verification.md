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
kind: "standard"
title: "Flight Termination Systems Commonality Standard"
author: ["Range Commanders Council, Range Safety Group"]
issued: "2025-06"
publisher: "Range Commanders Council, US Army White Sands Missile Range"
link: "https://www.trmc.osd.mil/wiki/download/attachments/113019893/319-25_FTS_Commonality.pdf"
report-number: "RCC 319-25"
tier: 1
license: "DISTRIBUTION A: APPROVED FOR PUBLIC RELEASE; DISTRIBUTION IS UNLIMITED"
---

# Flight Termination Systems Commonality Standard

## Provenance
Official June 2025, 577-PDF-page standard, found through the RCC public catalogue. Read the authority, tailoring, functional-design, software, timing, preflight verification and analysis provisions cited below; not a line-by-line review of all component specifications. Earlier edition: [RCC 319-19](https://www.trmc.osd.mil/wiki/download/attachments/113019893/319-19_FTS_Commonality.pdf), located but not read. This note describes the 2025 requirements, not the exact tailored requirements applicable to a 2023 vehicle.

RCC 319 - Flight termination system requirements and verification - Full text

## Who is behind it
The participating US test ranges' Range Safety Group establishes common technical requirements; range commanders retain acceptance authority. It is a normative engineering standard, not an independent evaluation of fleet reliability. Tailoring, equivalent-level-of-safety certifications, waivers and grandfathering are explicit parts of the regime (§§1.8–1.10, chapter 2).

## Facts
- Range commanders have final safety authority: "Serving as final authority and responsibility for safety at the launch range" (§1.12.1, p.1-8). FTS operational control belongs to affected Range Safety personnel unless specifically waived; users need their approval for activation actions (§1.6.1, p.1-5). As of June 2025; original requirements. ^f1
- Vehicle failure must not disable the stop: "An FTS shall be capable of operating independently of any other vehicle systems" and "The failure of another vehicle system shall not inhibit the functioning of an FTS" (§3.2.5, p.3-7). Redundancy and survivability extend to errant flight and vehicle breakup (§§3.2.3–3.2.4, pp.3-5–3-6). As of June 2025; original requirements, not measured independence in any named vehicle. ^f2
- Predicted reliability: "The predicted design reliability shall be a minimum of 0.999 at the 95% confidence level" (§7.2, p.7-1). Its analysis includes at least 150% of predicted flight time and storage, transportation, handling and maintenance effects. As of June 2025; design prediction requirement, not an observed 99.9% success rate on actual termination demands. ^f3
- Timing: "The FTS activation time, from command initiation to airborne termination action, shall be specified and repeatable" (§3.2.12, p.3-11). Its explanatory text says "For most ranges, a maximum of a 250-ms delay" from commencement of a command to termination action is acceptable; the surrounding text includes tracking, displays, human reaction, transmission and airborne-system delays in total latency. As of June 2025; specified performance and typical accepted solution, not a universal measured command-to-complete-breakup bound. ^f4
- Software must undergo "independent verification and validation (IV&V)" before range-use approval (§3.2.8, p.3-9). Single software faults, undocumented backdoors, corrupted mission files and hardware-induced software errors are addressed there. As of June 2025; original requirements. ^f5
- Autonomous mission rules require two-organization validation: "The MDL shall be created and validated by two independent organizations" (§5.3.5.1, p.5-13), with both approving the flight load. Nominal and failure scenarios, statistical variations and flight-configured software are required. As of June 2025; original verification requirement. ^f6
- End-to-end testing normally occurs "within three days before flight" (§5.3.5.2, p.5-13); the test uses final flight configuration except initiators. The related command-system procedure uses "an FTS ordnance simulator in place of each flight ordnance initiator" (§5.3.4, p.5-11). As of June 2025; required test coverage, with exceptions/extension allowed by Range Safety; not a live destruction of every flight article. ^f7
- The post-flight obligation is to analyze "any in-flight anomaly or when termination action is taken" with Range Safety participation (§7.19, p.7-6). As of June 2025; original requirement. ^f8

## Views
- RCC treats termination as controlled hazard reduction: stopping propulsion, dispersing liquid propellant, reducing lift or using an acceptable intact-impact/shutdown alternative depending on vehicle and range (§3.1). The standard does not equate every safe stop with a large explosion. ^v1

## Summary
RCC 319 is a layered approval and verification regime. A separate range authority determines acceptable requirements, examines the design and test evidence, controls on-range FTS activities and accepts noncompliances. A lead range coordinates approvals across ranges but cannot accept a design for another commander (§1.5). Chapter 2 makes tailoring an explicit documented process rather than treating a generic standard as a ready-made certificate.

The core design must keep the safety function available after failure of the vehicle it supervises. Requirements address physical separation, dedicated power, single faults, software/hardware interactions and breakup survivability. Independence includes the tracking and supporting subsystems of an autonomous system. Software IV&V and independent mission-data-load validation address two different objects: the executable safety system and the mission-specific limits it will enforce.

The 0.999 reliability figure is a predicted design requirement (§7.2), supported by analysis and component qualification. Preflight end-to-end checks verify the installed chain using simulators in place of explosive initiators. These are important forms of evidence but cannot be relabeled as a measured on-demand fleet success fraction. Likewise, the typical 250-ms figure concerns the defined initiation-to-action segment and appears in explanatory/solution text; total protective latency also includes observation and decision delays. No vehicle-specific waiver, qualification record or aggregate termination-demand dataset was read here.

## Key numbers
- 0.999 predicted design reliability, 95% confidence; minimum 150% mission-time basis (§7.2; ^f3).
- Typical acceptable command-to-action delay: 250 ms (§3.2.12; ^f4).
- Usual preflight end-to-end-test window: three days, subject to range approval (§5.3.5.2; ^f7).

## Methods and limits
Normative source. The important distinction is between mandatory performance language, boxed example solutions and approved tailoring. No claim that Starship was certified to every provision of this edition.
