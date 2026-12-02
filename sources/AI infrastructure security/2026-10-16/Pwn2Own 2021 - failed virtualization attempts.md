---
type: source
kind: post
title: "Pwn2Own 2021 - Schedule and Live Results"
author: ["Childs, Dustin"]
issued: 2021-04-06
publisher: "Trend Micro Zero Day Initiative"
link: "https://www.zerodayinitiative.com/blog/2021/4/2/pwn2own-2021-schedule-and-live-results"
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

# Pwn2Own 2021 - Schedule and Live Results

## Provenance

Original complete three-day live-results page read for virtualization entries, including failures.

## Who is behind it

The contest organizer reports demonstrations it adjudicated and awards it announced. VMware and other target vendors sponsor or support the event. These are primary contest records, not an independent estimate of all vulnerabilities found in a year.

## Facts

- STAR Labs failed its Parallels Desktop attempt in the allocated time. Exact source text: "could not get their exploit to work within the time allotted" (Tuesday, 1530). As of 2021-04-06; original source statement, not independently reproduced. ^f1

- The same team also failed the VirtualBox attempt. Exact source text: "FAILURE" (Tuesday, 1730). As of 2021-04-06; original source statement, not independently reproduced. ^f2

- The same event recorded four full Parallels successes, each awarded $40,000: Jack Dates, Sunjoo Park, Benjamin McBride and Da Lao. Exact source text: "He earns $40,000" (Wednesday 0900/1530; Thursday 0900/1530). As of 2021-04-06; original source statement, not independently reproduced. ^f3

- Alisa Esage also demonstrated a Parallels exploit, adjudicated partial because the bug had previously been reported. Exact source text: "partial win" (Thursday, 1330). As of 2021-04-06; original source statement, not independently reproduced. ^f4

## Views

- ZDI presents the demonstrations as successful vulnerability research; no statistical forecast or production-monitoring claim is supplied. ^v1

## Evidence limits

Across this event there were seven virtualization entries: four full successes, one working partial/collision and two timed failures. This is an event count, not an annual flaw denominator. No VMware, Hyper-V, KVM or container escape outcome can be inferred from these different products. The 90-day vendor-fix reminder is a disclosure policy, not an observed fix time.
