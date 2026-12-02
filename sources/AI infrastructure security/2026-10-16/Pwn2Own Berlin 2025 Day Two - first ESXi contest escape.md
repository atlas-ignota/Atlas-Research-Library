---
type: source
kind: post
title: "Pwn2Own Berlin 2025: Day Two Results"
author: ["Childs, Dustin"]
issued: 2025-05-16
publisher: "Trend Micro Zero Day Initiative"
link: "https://www.zerodayinitiative.com/blog/2025/5/16/pwn2own-berlin-2025-day-two-results"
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

# Pwn2Own Berlin 2025: Day Two Results

## Provenance

Original organizer day-two account read. The first-in-history qualifier is specifically Pwn2Own, not the first public ESXi escape anywhere.

## Who is behind it

The contest organizer reports demonstrations it adjudicated and awards it announced. VMware and other target vendors sponsor or support the event. These are primary contest records, not an independent estimate of all vulnerabilities found in a year.

## Facts

- Nguyen Hoang Thach / STAR Labs exploited ESXi with one integer overflow. Exact source text: "single integer overflow" (ESXi result). As of 2025-05-16; original source statement, not independently reproduced. ^f1

- ZDI announced an award of $150,000. Exact source text: "He earns $150,000" (ESXi result). As of 2025-05-16; original source statement, not independently reproduced. ^f2

## Views

- ZDI presents the demonstrations as successful vulnerability research; no statistical forecast or production-monitoring claim is supplied. ^v1

## Evidence limits

One adjudicated working contest escape. The $435,000 day total includes other targets and the 20 unique zero-day count is not ESXi-specific. No research duration, fix latency or runtime detector is reported.

## 2026-10-16 — codex-2 importer — gpt-6 (Codex)

### Provenance

Escher draft merged into this existing work after fresh reading of the original completed results page; no replication.

### Who is behind it

Dustin Childs reports results for organizer Zero Day Initiative. Selected, prepared contest demonstrations and awards are not a representative vulnerability survey.

### Facts

- STARLabs' Nguyen Hoang Thach earned "$150,000 and 15 Master of Pwn points" for the ESXi result (named SUCCESS entry). Original organizer result as of 2025-05-16; one integer overflow is described. ^c2import20261016-f1

- Viettel demonstrated a "Guest-to-Host escape on Oracle VirtualBox" (named SUCCESS entry), earning $40,000/four points. Original organizer result as of 2025-05-16; this is a separate target and demonstration. ^c2import20261016-f2

### Views

- The organizer celebrates the research; no calibrated statistical confidence or estimate of production escape probability is supplied. ^c2import20261016-v1

### Methods and limits

The page also records a timed VirtualBox failure. Awards differ from attacker cost; no exact build, development effort, live detector or fix interval is established.
