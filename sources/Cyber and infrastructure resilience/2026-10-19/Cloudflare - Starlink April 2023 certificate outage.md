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
title: "Q2 2023 Internet disruption summary"
author: ["Belson, David"]
issued: "2023-07-27"
publisher: "Cloudflare"
link: "https://blog.cloudflare.com/q2-2023-internet-disruption-summary/"
tier: 2
---

# Q2 2023 Internet disruption summary

**Provenance.** Read the SpaceX Starlink subsection in the original quarterly telemetry review; followed and read Musk's linked original post through fetch-source.

**Who is behind it.** Cloudflare's Internet analysis team; primary traffic visibility, with monitoring-vendor interests.

## Facts

- AS14593 traffic declined "Just before midnight UTC on April 7", 2023 (Technical problems → SpaceX Starlink). Original Cloudflare measurement. ^f1
- Traffic returned to expected levels "within two hours" (same subsection). Original aggregate-traffic recovery observation; no precise completed-recovery clock time or individual-user denominator. ^f2
- Cloudflare repeats Musk's explanation, "Caused by expired ground station cert" (same subsection). [Original April 8 post](https://x.com/elonmusk/status/1644505414296322048) also read and verified; company claim, not Cloudflare's diagnosis. ^f3

## Views

- Cloudflare suggests the certificate failure prevented satellite–ground communications; expressly a likely mechanism, not independently established. Musk says he is searching for other single points of failure. ^v1

## Summary

The record combines independent onset/recovery measurements with an operator's brief certificate explanation. It gives neither the certificate's role nor a published remediation result.

## Key numbers

- April 7–8 UTC incident; recovery within two hours (^f1–f2).

## Methods and limits

Aggregate traffic plus attributed operator post; no named affected organization.
