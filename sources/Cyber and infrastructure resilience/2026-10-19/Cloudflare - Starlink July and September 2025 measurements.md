---
type: "source"
accessed: "2026-10-19"
areas: ["Cyber and infrastructure resilience"]
topics: ["Satellite network outages and fallback dependencies"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "post"
title: "Online outages: Q3 2025 Internet disruption summary"
author: ["Belson, David"]
issued: "2025-10-28"
publisher: "Cloudflare"
link: "https://blog.cloudflare.com/q3-2025-internet-disruption-summary/"
tier: 2
---

# Online outages: Q3 2025 Internet disruption summary

**Provenance.** Read both Starlink subsections and methodological conclusion in the original quarterly review.

**Who is behind it.** Cloudflare supplies primary aggregate traffic/routing observations; commercial monitoring interests.

## Facts

- July 24, 2025 traffic initially fell "around 19:15 UTC"; disruption lasted approximately 2.5 hours (Technical problems → Starlink). Original traffic measurement; SpaceX's quoted cause is attributed separately. ^f1
- Another disruption occurred "between 04:00-05:00 UTC on September 15", 2025 (No definitive cause → SpaceX Starlink). Original aggregate-traffic window, not uniform per-terminal downtime. ^f2
- September's traffic loss coincided with a "drop in announced IPv4 address space" and increased BGP announcements (same subsection). Original measurements. ^f3

## Views

- Cloudflare infers a possible network-related September cause, interpreting announcements as likely withdrawals; no confirmed SpaceX root cause. ^v1

## Summary

Independent evidence establishes another broad outage after July. [[Reuters - September 2025 Starlink frontline outage|Reuters' military account]] supplies a different user's onset/return milestones. These should remain separate from the broader traffic window.

## Key numbers

- July approximately 2.5 hours; September aggregate disruption window 04:00–05:00 UTC (^f1–f2).

## Methods and limits

Traffic and public routing visibility; no population denominator. Deleted-acknowledgement claim repeats DCD, not independently verified here.
