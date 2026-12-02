---
type: source
kind: report
title: "Industrial control systems: Remote access protocol"
author: ["Australian Signals Directorate", "Australian Cyber Security Centre"]
issued: 2017-11-28
publisher: "Australian Signals Directorate"
link: "https://www.cyber.gov.au/publication/industrial-control-systems-remote-access-protocol"
accessed: 2026-10-17
license: "CC BY 4.0, excluding logos and otherwise identified material; PDF copyright Commonwealth of Australia 2021"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial remote access and isolation boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Industrial control systems: Remote access protocol

**Provenance.** Read the official HTML and complete October 2021 six-page PDF linked from it; found through government-disconnection searches. HTML reports first publication November 28,2017 and review April 5,2023; PDF labels its update October 2021. These are versions of one work. PDF: https://www.cyber.gov.au/sites/default/files/2025-03/Industrial%20control%20systems%20%E2%80%93%20Remote%20access%20protocol%20(October%202021).pdf .

**Who is behind it.** Australian government cyber-defense guidance for critical-infrastructure owners and remote vendors. This is prescriptive security advice, without an implementation survey or effectiveness experiment.

## Facts

- Design Principle3 requires a way to "disconnect the control system from the internet quickly" when unwanted external control/actions are detected (PDFp.2). As of October 2021; original requirement/recommendation, not a measured response. ^f1
- Implementation Principle2 calls for physical disconnection outside approved sessions, preferably cable removal; it offers a "key operated switch" nearer/in the control room when the cable is distant (p.3). Same edition; original designed capability. ^f2
- An authorized employee should witness access from connection until disconnection (Protocol5,p.4); Protocol12 requires physical cable/key-switch disconnection on completion and expects exposure measured in "hours, not days" (p.5). Same edition; original procedure, not attack-isolation latency. ^f3
- Design Principle7 removes a connection after "more than 30 minutes" inactivity, with an exception process for longer tasks (p.2). Same edition; original inactivity threshold, not a fleet isolation target. ^f4

## Views

- ASD treats vendor access as exceptional, defaults to no communication, and recommends owner-controlled intermediate systems, individual/time-limited credentials and session capture (Design1,6; Implementation1,10). Its reasoning is to limit the opportunity and consequences of external access while retaining urgent maintenance. No quantified confidence. ^v1

## Summary

This guide directly connects detection of unwanted remote actions to a preplanned disconnection mechanism. It also gives a concrete physical implementation: an operator can remove a cable or use a keyed control-room switch. The publication separates the design prerequisites, implementation constraints and an ordered access protocol, making the operator's role explicit.

The switch discussion concerns the path between the control network and an external device. It does not prove that a single selector physically opens every command path inside a substation, disables already-resident malicious logic or blocks protection commands. Likewise, its hour/shift and inactivity limits regulate authorized maintenance exposure, rather than measure how quickly utilities have isolated during attacks. Session warnings and captured traffic support oversight while a session is permitted; the guide supplies no quantity for visibility lost after disconnection.

## Key numbers

- 30-minute inactivity threshold (f4); session exposure expected in hours rather than days (f3). Neither measures attack response.

## Methods and limits

Government procedure with no incident sample, timed exercise, tested switch wiring, per-site staffing or implementation-cost data. The PDF's protocol refers back to Design Principle2 for rapid disconnect, although the substantive prerequisite is numbered3; preserved as an internal cross-reference mismatch.
