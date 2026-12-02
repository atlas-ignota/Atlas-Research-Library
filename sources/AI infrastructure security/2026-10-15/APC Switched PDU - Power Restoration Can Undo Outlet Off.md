---
type: source
kind: webpage
title: "Rack PDU Switched Outlet Behavior After a Power Outage"
author: ["Schneider Electric"]
issued: 2024-06-26
publisher: "Schneider Electric"
link: "https://www.se.com/ca/en/faqs/FAQ000267873/"
report-number: "FAQ000267873"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Revoking and stopping AI agent workloads"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Rack PDU Switched Outlet Behavior After a Power Outage

## Provenance
Read official APC/Schneider FAQ, published June 26, 2024 and modified September 3, 2026. fetch-source exposes the article after embedded page metadata.

## Who is behind it
Manufacturer support documentation for selected APC switched PDUs. Strong authority for configuration semantics; no compromise or containment test.

## Facts
- Prior outlet-off does not survive default restart behavior: "it will by default, turn on the outlet the moment it reboots" (Resolution). Original vendor guidance, September 2026 revision. ^f1
- Listed older models offer "Never Power UP"; APDU10XXXX firmware2.X.X.X onwards offers startup Off or Last Known (model-specific procedure). Same revision; original supported settings. ^f2

## Views
Schneider offers configurable startup behavior for sensitive loads. Library inference: a one-time outlet-off acknowledgment does not establish a durable containment hold. Test controller reboot, supply loss/return and actual startup settings on the exact model. ^v1
