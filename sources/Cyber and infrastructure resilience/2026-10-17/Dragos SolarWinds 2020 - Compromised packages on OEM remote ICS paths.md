---
type: source
kind: post
title: "Responding to the SolarWinds Software Compromise in Industrial Environments"
author: ["Miller, Ben"]
issued: 2020-12-21
publisher: "Dragos"
link: "https://www.dragos.com/blog/industry-news-responding-to-solarwinds-compromise-in-industrial-environments"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared infrastructure suppliers and fallback capacity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Responding to the SolarWinds Software Compromise in Industrial Environments

**Provenance.** Original Dragos post; incident reader located/fetched it, and primary agent read the incident observations, caveat and ICS architecture discussion. Found by searching for affected OEM maintenance links.

**Who is behind it.** Ben Miller writes for an OT threat-intelligence and incident-response company. Dragos reports direct awareness but withholds OEM identities; it also sells the monitoring/hunting services it recommends.

## Facts

- Dragos reports "at least two global OEMs" using affected SolarWinds packages on maintenance/remote paths into ICS, and says they were notified (opening considerations). Original firm observation, 2020-12-21; no OEM, plant or customer population is named. ^f1
- It explicitly states, "Finding the backdoor does not confirm that adversary conducted operations" (What to do if you detect a compromised Solar Winds Orion Server). Original evidentiary qualification, 2020-12-21. ^f2

## Views

- Miller warns that a monitoring server could interact with PLCs or change configuration if network paths and write permissions allow it (Further Considerations for ICS/OT). Conditional architecture assessment, not an observed malicious control write. ^v1

## Summary

This is direct OT-firm evidence that the compromised management supply chain extended into OEM support environments. It supports treating the vendor's own tools as part of a customer plant's exposure. It does not demonstrate exploitation of those remote links or common access to a particular generation fleet.

## Key numbers

- At least two global OEMs (f1); affected-software counts elsewhere in the post are not OT-victim counts.

## Methods and limits

No session approver, equipment class, firmware/protection authority or simultaneous reach is disclosed. The post's SNMP wording should not be treated as a precise protocol specification; its security point is conditional configuration-write access.
