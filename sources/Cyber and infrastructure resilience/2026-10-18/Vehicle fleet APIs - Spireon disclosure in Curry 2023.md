---
type: "source"
kind: "post"
title: "Web Hackers vs. The Auto Industry: Critical Vulnerabilities in Ferrari, BMW, Rolls Royce, Porsche, and More"
author: ["Curry, Sam"]
issued: "2023-01-03"
publisher: "Sam Curry"
link: "https://samcurry.net/web-hackers-vs-the-auto-industry"
tier: 2
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared-provider compromise and cascading service failure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Web Hackers vs. The Auto Industry: Critical Vulnerabilities in Ferrari, BMW, Rolls Royce, Porsche, and More

**Provenance.** Original discoverer's multi-author research account; read findings summary and §4 Spireon. The note covers fleet administration rather than treating the entire automotive survey as EV evidence.

**Who is behind it.** Curry and credited collaborators are vulnerability discoverers with reputational incentives. Screenshots and technical observations support administration access; broader device-impact claims are not a controlled fleet experiment.

## Facts

- The findings summary gives "15.5 million devices (mostly vehicles)". This is reported platform population, as of the 2022 research disclosed January 2023, not an independently audited EV count. ^f1
- Researchers obtained administration access and a test fleet invitation, allowing them to "track the entire police fleet" (§4). The account warns "the impact of each device differed": some exposed location, others starter/dispatch/configuration functions. Original access demonstration, disclosed January 2023. ^f2

## Views

- The researchers judge centralized administration could enable broad command and firmware abuse (§4). They did not demonstrate charging commands, simultaneous vehicle shutdown or a grid load step. ^v1

## Summary

The case demonstrates how a fleet service can centralize access across customers. It is relevant to the architecture of shared control, but its telematics population cannot be converted into controllable EV demand. Starter disabling and location tracking do not themselves establish a charging-load pathway. Patch completion for Spireon is not established in the section read.

## Key numbers

15.5 million reported devices: f1. No EV-only denominator, concurrent charging MW or grid base.

## Methods and limits

First-person web/API disclosure; no fleet-load experiment or audited population/function matrix. Public credentials or personal data from examples are not reproduced.
