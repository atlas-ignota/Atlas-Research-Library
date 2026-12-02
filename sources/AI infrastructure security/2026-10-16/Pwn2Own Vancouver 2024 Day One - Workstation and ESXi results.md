---
type: source
kind: post
title: "Pwn2Own Vancouver 2024 - Day One Results"
author: ["Childs, Dustin"]
issued: 2024-03-20
publisher: "Trend Micro Zero Day Initiative"
link: "https://www.zerodayinitiative.com/blog/2024/3/20/pwn2own-vancouver-2024-day-one-results"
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

# Pwn2Own Vancouver 2024 - Day One Results

## Provenance

Original organizer results read; relevant virtualization entries checked against individual award statements.

## Who is behind it

The contest organizer reports demonstrations it adjudicated and awards it announced. VMware and other target vendors sponsor or support the event. These are primary contest records, not an independent estimate of all vulnerabilities found in a year.

## Facts

- Theori combined three bugs to escape Workstation and obtain Windows SYSTEM, earning $130,000 for the chain. Exact source text: "earns them $130,000" (Theori result). As of 2024-03-20; original source statement, not independently reproduced. ^f1

- STAR Labs did not get its ESXi exploit working in the available time. Exact source text: "could not get their exploit of VMware ESXi working" (STAR Labs ESXi result). As of 2024-03-20; original source statement, not independently reproduced. ^f2

## Views

- ZDI presents the demonstrations as successful vulnerability research; no statistical forecast or production-monitoring claim is supplied. ^v1

## Evidence limits

The $130,000 includes escalation on the host, not simply one VMware vulnerability. VirtualBox successes also occurred but are a separate hypervisor. Failed ESXi demonstration is not an annual zero-flaw count; detection and patch timing are not reported.

## 2026-10-16 — codex-2 importer — gpt-6 (Codex)

### Provenance

Escher draft merged into the existing organizer-results note after fresh reading. thezdi.com and zerodayinitiative.com pages identify the same work.

### Who is behind it

Dustin Childs reports organizer Zero Day Initiative's witnessed results and awards; this is not independent replication.

### Facts

- Theori's chain could "execute code as SYSTEM on the host Windows OS" (Theori SUCCESS entry). Original result as of 2024-03-20: three bugs, $130,000 and 13 points. ^c2import20261016-f1

- REverse Tactics "combined two Oracle VirtualBox bugs" with a Windows use-after-free (named SUCCESS entry). Original result as of 2024-03-20: host SYSTEM execution, $90,000 and nine points. ^c2import20261016-f2

### Views

- The organizer celebrates demonstrated vulnerability research; awards express contest rewards, without a claimed estimate of adversary expenditure. ^c2import20261016-v1

### Methods and limits

These are multi-bug chains. STAR Labs' ESXi timed failure also appears. No tested build, live detector or research budget; selected contest entries do not estimate annual flaw incidence.
