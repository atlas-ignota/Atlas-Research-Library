---
type: "source"
kind: "post"
title: "Post mortem on the Cloudflare Control Plane and Analytics Outage"
author: ["Prince, Matthew"]
issued: "2023-11-04"
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/post-mortem-on-cloudflare-control-plane-and-analytics-outage/"
accessed: "2026-10-16"
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://blog.cloudflare.com/post-mortem-on-cloudflare-control-plane-and-analytics-outage/"
---

# Post mortem on the Cloudflare Control Plane and Analytics Outage

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://blog.cloudflare.com/post-mortem-on-cloudflare-control-plane-and-analytics-outage/). Scope: Byline/date, incident overview and Designing for Data Center Level Failure section.

## Who is behind it

Cloudflare executive Matthew Prince reports his company's incident, with operational access and reputational incentives.

## Facts

- "Kafka and ClickHouse" were available only in PDX-04, despite dependencies from the high-availability cluster (Designing for Data Center Level Failure). Original operator account of November2023 failure. ^f1
- Cloudflare had "never tested fully" taking the entire PDX-04 facility offline, despite testing other facilities and PDX-04's high-availability portion (same section). Original operator account,November2023. ^f2

## Views

- Matthew Prince argues that hidden dependencies should have been caught and failed more gracefully (same section); this is the operator's assessment, not an independent causal audit. ^v1

## Reading limits

Selected passages; no independent replication.
