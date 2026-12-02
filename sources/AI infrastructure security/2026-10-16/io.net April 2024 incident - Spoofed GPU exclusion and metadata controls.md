---
type: "source"
kind: "post"
title: "25th April Incident Report"
author: ["Sharma, Gaurav","io.net"]
issued: "2024-04-27"
publisher: "io.net / Medium"
link: "https://ionet.medium.com/25th-april-incident-report-176e5fb5c576"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Cloud-provider safeguards and enforcement coverage"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# 25th April Incident Report

**Provenance.** Complete original Medium report read through browser; signed by CTO Gaurav Sharma. Found by tracing spoofed-capacity reports to the original.

**Who is behind it.** Network operator explaining its own security failure; assurances that hardware stayed secure are not an independent forensic finding.

## Facts

- How it Happened reports checks that “blocked spoofed GPUs from the network.” Activated April 23, 2024; spoofed-device cleanup remained unfinished. Original operator report of exclusion, not a verified real-GPU census. ^f1
- Actions Taken says originating-IP blocking was evaded; io.net “temporarily halted the ability to update metadata”, deployed user-specific authentication and migrated authentication data. Original response account to the April 25 metadata incident. ^f2

## Views

- Sharma attributes the visible disruption to device-metadata changes and maintains that underlying GPU job resources remained secure (Issue Overview). That assurance is the vendor’s position. ^v1

## Summary

This documents actual supplier/account exclusion and a reversible platform control during an attack. It concerns counterfeit capacity, rewards incentives and metadata authorization. It does not describe harmful customer inference, a regulator’s request or a court-ordered GPU workload termination.

## Key numbers

- April 23 checks; April 25 incident; April 27 report. No validated physical-device removal count is given.

## Methods and limits

Self-reported incident timeline. Original report does not supply the often-repeated 1.8-million-device figure; no such number is imported here.
