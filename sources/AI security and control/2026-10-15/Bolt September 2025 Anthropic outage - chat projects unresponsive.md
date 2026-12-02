---
type: "source"
kind: "report"
title: "Bolt projects are not responding to chat messages"
author: ["Bolt.new"]
issued: "2025-09-10"
publisher: "Bolt.new Status"
link: "https://status.bolt.new/incidents/01K4T7Q9EYBKNMKZJZ43RBV67J"
accessed: "2026-10-15"
tier: 3
areas: ["AI security and control"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Bolt projects are not responding to chat messages

## Provenance

Read all updates from the official Bolt status page and fetched text; paired with Anthropic's same-day supplier incident. Displayed times are retained as the page presents them, without inferring a precisely measured user-impact onset.

## Who is behind it

Bolt reports its own app-building chat service. It initially calls the Anthropic cause an early indication, then reports upstream fix and local testing; no independent telemetry is published.

## Facts

- Bolt reported projects failing to answer chat at 16:35 September 10; at 16:46 it was monitoring Anthropic, and at 17:33 it said local testing confirmed restoration. Exact anchor: "bolt projects failing to respond to chat messages" (Investigating; Monitoring; Resolved). As of 2025-09-10. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f1

## Views

- Bolt attributes the disruption to an apparent Anthropic issue and describes waiting/monitoring followed by recovery testing. No alternate-model route is reported; that does not establish that no fallback existed elsewhere in the product. ^v1
