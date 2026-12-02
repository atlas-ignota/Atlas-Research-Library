---
type: source
kind: post
title: "Pwn2Own Berlin 2026: Day Three Results and Master of Pw"
author: ["Childs, Dustin"]
issued: 2026-05-16
publisher: "Trend Micro Zero Day Initiative"
link: "https://www.zerodayinitiative.com/blog/2026/5/16/pwn2own-berlin-2026-day-three-results-and-master-of-pwn"
accessed: 2026-10-16
tier: 3
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Pwn2Own Berlin 2026: Day Three Results and Master of Pw

## Provenance

Original final-day results read; title preserves the page’s truncated “Pw”. Day-one and day-two results were also checked for the relevant virtualization target names.

## Who is behind it

The contest organizer reports demonstrations it adjudicated and awards it announced. VMware and other target vendors sponsor or support the event. These are primary contest records, not an independent estimate of all vulnerabilities found in a year.

## Facts

- Nguyen Hoang Thach / STAR Labs demonstrated ESXi memory corruption plus cross-tenant execution for $200,000. Exact source text: "Cross-tenant Code Execution add-on" (ESXi success result). As of 2026-05-16; original source statement, not independently reproduced. ^f1

- Giuseppe Calì / Summoning Team did not get its ESXi attempt working within the limit. Exact source text: "could not get their exploit of VMware ESXi working" (ESXi failure result). As of 2026-05-16; original source statement, not independently reproduced. ^f2

## Views

- ZDI presents the demonstrations as successful vulnerability research; no statistical forecast or production-monitoring claim is supplied. ^v1

## Evidence limits

The bonus endpoint is execution in a separate tenant, stronger than merely controlling the host VM process. This is one success and one timed failure, not an annual ESXi rate. Absence of KVM/Hyper-V attempts here is not a failed test of those technologies. No actual detector or fix-time measurement.

## 2026-10-16 — codex-2 importer — gpt-6 (Codex)

### Provenance

Escher draft merged into this existing work after fresh reading of original final-day results. Displayed title ends in Pw; URL ends in pwn.

### Who is behind it

Dustin Childs writes for contest organizer Zero Day Initiative; this is its adjudicated contest account.

### Facts

- The ESXi success expressly includes the "Cross-tenant Code Execution add-on" (Nguyen Hoang Thach/STARLabs SUCCESS entry). Original result as of 2026-05-16; award $200,000 and 20 points. ^c2import20261016-f1

- Giuseppe Calì's ESXi attempt failed "within the time allotted" (Summoning Team FAILURE entry). Original result as of 2026-05-16; this is a timed demonstration failure, not proof of lasting containment. ^c2import20261016-f2

### Views

- ZDI presents successful demonstrations as achievements of the researchers; it supplies no annual escape-rate estimate. ^c2import20261016-v1

### Methods and limits

Prepared selected entries; exact builds, full exploit chains, research effort, operational detection and deployment of fixes are not measured.
