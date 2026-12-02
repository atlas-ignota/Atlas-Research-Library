---
type: source
kind: article
title: "Rebuilding after NotPetya: How Maersk moved forward"
author: ["Swinhoe, Dan"]
issued: 2019-10-09
publisher: "CSO"
link: "https://www.csoonline.com/article/567845/rebuilding-after-notpetya-how-maersk-moved-forward.html"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Service restoration and backup readiness after infrastructure failures", "Critical-service continuity and downstream recovery"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Rebuilding after NotPetya: How Maersk moved forward

**Provenance.** Original coverage of Adam Banks and Andy Powell's 2019 Gartner Risk Summit account; found by named-speaker search. Read the incident and recovery sections. The older /3444620/ URL redirects to the canonical link.

**Who is behind it.** Banks was Maersk's technology/information chief; Powell its CISO. Named participants speaking retrospectively through a journalist; company interests favor a successful-recovery narrative.

## Facts

- Around day 14, "basic business technology" was operating at reduced volume; full scale took another four weeks, partly to obtain 17,000 devices (What Maersk did next). As of 2017, recounted 2019; speaker-derived reporting. ^f1
- Banks describes new client/server builds during "days four to nine" and distribution through Deloitte, IBM and Microsoft networks while AD propagation consumed bandwidth (Be open and lean on partners). Same dates and basis. ^f2
- The article places the surviving directory copy in "Lagos, Nigeria" (What Maersk did next). Same dates and basis; conflicts with [[The Untold Story of NotPetya - Surviving directory and recovery]]'s Ghana origin/Nigeria handoff. ^f3

## Views

- Powell identifies AD, DHCP and DNS as recovery priorities and describes a later 24-hour service-recovery goal (NotPetya aftermath). A target, not demonstrated recovery performance. ^v1

## Summary

Rebuilding basic services and returning to full operating scale had different clocks. Partners supplied distribution capacity as well as expertise.

## Key numbers

- Approximately 14 days plus four weeks; 17,000 replacement devices (f1).

## Methods and limits

Conference coverage, not a transcript or audit. The geographical discrepancy remains unresolved; neither account establishes a complete directory trust-validation process.
