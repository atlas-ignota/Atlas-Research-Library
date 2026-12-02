---
type: "source"
author: ["Kaspersky ICS CERT"]
publisher: "Kaspersky"
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Turbine protection and digital control dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "What it feels like for a turbine"
issued: "2020-10-13"
link: "https://ics-cert.kaspersky.com/publications/reports/2020/10/13/what-it-feels-like-for-a-turbine/"
tier: 2
---

# What it feels like for a turbine

**Provenance.** Original SPPA-T3000 vulnerability research, read by the parallel reader and checked against the fetched article. The linked [PDF](https://ics-cert.kaspersky.com/media/Kaspersky-Security-of-DCS-for-turbines-2020.pdf) is another version of this work. No full text archived because the article includes credential examples.

**Who is behind it.** Independent-of-Siemens security researchers at a commercial cybersecurity vendor; original technical analysis, with Siemens's response included.

## Facts

- The studied system can “control start, stop and power output functions” (Threat model). As of October 2020; original product analysis. ^f1
- Physical testing was constrained: “hard to get an after-market turbine for tests” (Process control). The source discusses potential process effects, not an actual damaged turbine. Original limitation. ^f2

## Views

- Kaspersky argues network/server compromise can propagate to automation authority. Siemens responds that recommended architecture limits external exposure and identifies release R8.2 SP2 remediation (Remediation). Neither position establishes final-trip survival under controller compromise. ^v1

## Summary

The investigation covers application, automation and migration components and attack chaining through a compromised plant environment. Its concrete contribution is platform-specific authority escalation, rather than a generic ICS warning. Physical damage remains a potential consequence and independent overspeed hardware is not shown bypassed. [[SPPA-T3000 Vulnerabilities - Siemens SSA-451445]] documents the overlapping vendor disclosure and network prerequisites.

## Key numbers

- Disclosure submitted in 2018; public article 2020.

## Methods and limits

Technical research without a physical turbine adversarial experiment.
