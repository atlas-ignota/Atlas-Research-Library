---
type: source
kind: post
title: "Agent.btz - A Threat That Hit Pentagon"
author: ["Shevchenko, Sergei"]
issued: 2008-11-30
publisher: "ThreatExpert Blog"
link: "http://blog.threatexpert.com/2008/11/agentbtz-threat-that-hit-pentagon.html"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Physical and removable-media channels across isolated computers"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Agent.btz - A Threat That Hit Pentagon

**Provenance.** Parallel reader examined the complete original post; parent checked infection, collection and unknown-payload passages. Followed backward from Kaspersky's 2014 article. HTTPS failed, while the original HTTP page was retrievable. The Pentagon association repeats contemporary reporting and F-Secure's naming, not direct military forensics.

**Who is behind it.** ThreatExpert malware analyst Sergei Shevchenko reports analysis of multiple samples. Direct expertise on sample behavior; incident attribution and the specific military deployment lie outside that evidence.

## Facts

- Infection occurs when media attach: "Once a removable disk is connected", the malware copies itself and creates an autorun instruction (Infection Vector). Mapped shares provide another path. As of November 30, 2008; original sample analysis. ^f1
- A CAB container can carry "system info and logs collected from another computer" across USB; the next infected computer imports it (Files thumb.dd and mssysmgr.ocx). As of November 2008; original reverse engineering. This establishes a ferry mechanism, not measured operational exfiltration. ^f2
- System-information logging repeats "once in every 24 hours" (File winview.ocx). As of November 2008; original analysis. This is collection cadence, not bits per second or a bound on transfer latency. ^f3
- Follow-on code was "unknown" because download links were down (Functionality). As of November 2008; explicit investigation limit on the browser-injected payload. ^f4

## Views

- Shevchenko suggests browser injection could evade firewalls, expressly as an assumption rather than observed behavior of the missing payload. ^v1

## Summary

The contemporary analysis explains removable-media replication, internal propagation, persistence and log containers. It supplies the mechanism that official military accounts omit while carefully limiting what can be said about downloaded modules. It contains no measured military theft volume, rate, exact dwell time or cleanup interval. The missing payload prevents treating arbitrary file theft or a complete remote egress chain as established by this sample alone.

## Key numbers

- 24 hours is the system-information logging interval, not an exfiltration benchmark.

## Methods and limits

- Several malware samples analyzed outside the military network; source association is partly secondary.
