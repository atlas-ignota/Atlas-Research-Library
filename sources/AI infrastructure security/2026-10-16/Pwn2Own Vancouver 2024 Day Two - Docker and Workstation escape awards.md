---
type: source
kind: post
title: "Pwn2Own Vancouver 2024 - Day Two Results"
author: ["Childs, Dustin"]
issued: 2024-03-21
publisher: "Trend Micro Zero Day Initiative"
link: "https://www.zerodayinitiative.com/blog/2024/3/21/pwn2own-vancouver-2024-day-two-results"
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

# Pwn2Own Vancouver 2024 - Day Two Results

## Provenance

Original final-day results read, including uniqueness qualifications and the vendor-fix reminder.

## Who is behind it

The contest organizer reports demonstrations it adjudicated and awards it announced. VMware and other target vendors sponsor or support the event. These are primary contest records, not an independent estimate of all vulnerabilities found in a year.

## Facts

- STAR Labs demonstrated the contest’s first Docker Desktop escape with two bugs and earned $60,000. Exact source text: "earned $60,000" (Docker Desktop result). As of 2024-03-21; original source statement, not independently reproduced. ^f1

- Its Workstation chain earned $30,000 because one of two bugs was already known. Exact source text: "previously known" (STAR Labs Workstation result). As of 2024-03-21; original source statement, not independently reproduced. ^f2

- ZDI gave vendors 90 days to fix the event’s findings. Exact source text: "90 days to fix" (Opening conclusion). As of 2024-03-21; original source statement, not independently reproduced. ^f3

## Views

- ZDI presents the demonstrations as successful vulnerability research; no statistical forecast or production-monitoring claim is supplied. ^v1

## Evidence limits

Docker Desktop is a product stack, not an attribution to runc or containerd alone. Workstation collision handling prevents treating both chain components as newly discovered. Ninety days is the policy window, not measured patch latency. No production monitoring result.
