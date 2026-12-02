---
type: source
kind: post
title: "Pwn2Own Berlin 2025: Day Three Results"
author: ["Childs, Dustin"]
issued: 2025-05-17
publisher: "Trend Micro Zero Day Initiative"
link: "https://www.zerodayinitiative.com/blog/2025/5/17/pwn2own-berlin-2025-day-three-results"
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

# Pwn2Own Berlin 2025: Day Three Results

## Provenance

Original final-day results read. The preceding day’s first ESXi success is a separate note; this entry is partly a collision.

## Who is behind it

The contest organizer reports demonstrations it adjudicated and awards it announced. VMware and other target vendors sponsor or support the event. These are primary contest records, not an independent estimate of all vulnerabilities found in a year.

## Facts

- REverse Tactics demonstrated a two-bug ESXi exploit, with one component colliding with an earlier entry; award $112,500. Exact source text: "he still earns $112,500" (Corentin Bayet ESXi result). As of 2025-05-17; original source statement, not independently reproduced. ^f1

- Synacktiv’s heap-buffer-overflow Workstation exploit earned $80,000. Exact source text: "They earn $80,000" (Thomas Bouzerar / Etienne Helluy-Lafont result). As of 2025-05-17; original source statement, not independently reproduced. ^f2

- Wiz’s NVIDIA Container Toolkit finding earned $30,000, a different component from the virtualization targets. Exact source text: "This unique bug earns them $30,000" (Wiz result). As of 2025-05-17; original source statement, not independently reproduced. ^f3

## Views

- ZDI presents the demonstrations as successful vulnerability research; no statistical forecast or production-monitoring claim is supplied. ^v1

## Evidence limits

Two ESXi successes across May 16–17 do not imply two wholly disjoint exploit chains: one bug collided. The STAR Labs VM-plus-Windows result on this page does not name its VM target, so this note does not assign it. No measured repair/detection latency or labor price.
