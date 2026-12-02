---
type: "source"
kind: "report"
title: "Cybersecurity Management and Oversight at the Jet Propulsion Laboratory"
author: ["NASA Office of Inspector General"]
issued: "2019-06-18"
publisher: "NASA Office of Inspector General"
link: "https://oig.nasa.gov/wp-content/uploads/2024/02/IG-19-022.pdf"
report-number: "IG-19-022"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cybersecurity Management and Oversight at the Jet Propulsion Laboratory

**Provenance.** Original NASA OIG audit IG-19-022, found through primary inventory audits. Read inventory findings on printed pp.11–13, incident-response findings on pp.23–24 and Appendix A pp.31–34. The URL's 2024 upload directory is not publication date. JPL cybersecurity management audit - Full text preserves the complete report.

**Who is behind it.** NASA's independent Inspector General auditing JPL's cybersecurity and NASA oversight of Caltech's operation of JPL. Evidence includes DHS scanning, records from several organizations, interviews and incident accounts; the thirteen-system sample is judgmental, not representative probability sampling.

## Facts

- "Four of the 13 systems were not properly recorded" and could not be traced in the Application Security Registry (printed p.12). Auditors selected systems from April 2018 DHS vulnerability scans and Caltech/NASA/JPL critical-system reports, then compared them to ITSDB/ASR. Original audit test; **4/13 is a sample discrepancy fraction, not population device or dependency recall**. ^f1
- Eight of eleven administrators responsible for sampled systems maintained "a separate inventory spreadsheet" and periodically entered it into ITSDB manually (p.12). One described failed updates and later forgetting to register devices. Original interviews during the April 2018–April 2019 audit. ^f2
- The April 2018 intrusion targeted a Raspberry Pi "not authorized to be attached" to JPL's network (p.12). This is the OIG's account of the incident, not a controlled inventory-discovery experiment. It links registration shortcomings to a real unauthorized device. ^f3
- NASA requested independent US-CERT scope assessment after JPL closed the known path. Full-network scanning did not occur until "4 months after the incident was detected" (p.24), delayed by access, mission-disruption and engagement-procedure concerns. OIG says DHS then deemed the network clean; the report does not publish the scans' sensitivity or coverage denominator. Original audit account of response operations. ^f4

## Views

- NASA OIG argues that incomplete inventories undermine patching, monitoring and incident response, and that closing a known path is not sufficient assurance of eradication (pp.11–12, 24). This is an audit assessment based on actual deficiencies; confidence in universal absence of alternative paths is not measured. ^v1

## Summary

The audit compares independently selected security-relevant systems with JPL's authoritative registries and finds missing or inaccurate entries. It also describes a process failure: administrators kept local records and did not reliably propagate changes into the central database. The incident involving an unauthorized small computer makes the inventory issue operationally concrete.

The response account supplies an additional timing constraint beyond technical discovery performance. NASA sought independent assurance after JPL had already blocked the known entry path, but organizational and access issues delayed comprehensive scanning by four months. The later clean finding is a reported operational judgment; the public audit does not expose a benchmark showing that scans would find all residual access or dormant dependencies.

## Key numbers

- Four of thirteen selected systems inadequately represented; eight of eleven administrators used separate spreadsheets (printed p.12; ^f1–^f2).
- Four months from incident detection until DHS could scan the full network (p.24; ^f4).

## Methods and limits

Judgmental external/mission/corporate-system selection using scan and critical-system reports; traced security plans covered 3,541 systems (Appendix A, p.31). That larger plan population is not the audited thirteen-system denominator. No independently complete network census, precision/recall or device-discovery runtime is provided. Scans of internet-facing systems and later entire-network incident scans are distinct activities.
