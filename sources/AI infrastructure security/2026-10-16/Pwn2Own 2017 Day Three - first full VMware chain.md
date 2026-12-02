---
type: source
kind: post
title: "The Results - Pwn2Own 2017 Day Three"
author: ["Childs, Dustin"]
issued: 2017-03-17
publisher: "Trend Micro Zero Day Initiative"
link: "https://www.zerodayinitiative.com/blog/2017/3/17/the-results-pwn2own-2017-day-three"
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

# The Results - Pwn2Own 2017 Day Three

## Provenance

Original day-three results read. Historical lead for the first Pwn2Own browser-through-VM escape, not the first escape ever discovered.

## Who is behind it

The contest organizer reports demonstrations it adjudicated and awards it announced. VMware and other target vendors sponsor or support the event. These are primary contest records, not an independent estimate of all vulnerabilities found in a year.

## Facts

- 360 Security demonstrated a browser/kernel/VMware chain and earned $105,000 for all three bugs. Exact source text: "These three bugs earned them $105,000" (Opening VMware result). As of 2017-03-17; original source statement, not independently reproduced. ^f1

- The code demonstration took 90 seconds, but the researchers declined to say how long development took. Exact source text: "needed only 90 seconds" (Opening VMware result). As of 2017-03-17; original source statement, not independently reproduced. ^f2

## Views

- ZDI presents the demonstrations as successful vulnerability research; no statistical forecast or production-monitoring claim is supplied. ^v1

## Evidence limits

The price covers a three-bug Edge/Windows/Workstation chain, not a standalone hypervisor flaw. Ninety seconds is execution time, not development time or detector latency. No end-to-end production monitor was tested.
