---
type: source
kind: post
title: "TRITON Actor TTP Profile, Custom Attack Tools, Detections, and ATT&CK Mapping"
author: ["Miller, Steve","Brubaker, Nathan","Kapellmann Zafra, Daniel","Caban, Dan"]
issued: 2019-04-10
publisher: "FireEye / Mandiant (now Google Cloud)"
link: "https://cloud.google.com/blog/topics/threat-intelligence/triton-actor-ttp-profile-custom-attack-tools-detections/"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# TRITON Actor TTP Profile, Custom Attack Tools, Detections, and ATT&CK Mapping

**Provenance.** Follow-on Mandiant incident-response analysis; fetched article read, especially Overview and intrusion lifecycle.

**Who is behind it.** Commercial responders promoting services; findings derive from multiple responses.

## Facts

- Reports intrusion at "a second critical infrastructure facility" (Overview). Original response finding as of April 2019; does not establish a second successful SIS sabotage. ^f1
- Actor remained in target networks "for almost a year" before SIS-workstation access (Prolonged and Persistent Access). Original investigated timeline, not a general preparation-time estimate. ^f2

## Views

- Mandiant recommends hunting across Windows conduit systems connecting IT and OT, reasoning that these expose attacker activity before controller access. ^v1

## Summary

The report describes custom and commodity tools, persistent access, evasion and lateral movement preceding the safety-controller stage. DCS access was followed by concentrated SIS-payload work; observed activities should not be assigned wholesale to the newly announced second site. The new intrusion enlarges known targeting, without reporting that its process became unsafe.

## Methods and limits

Response artifacts and tool analysis; victim identities and complete site-specific timelines withheld. No AI acceleration measurement.
