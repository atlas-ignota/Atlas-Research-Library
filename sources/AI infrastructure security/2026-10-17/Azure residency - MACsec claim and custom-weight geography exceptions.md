---
type: "source"
kind: "webpage"
title: "Data residency in Azure"
author: ["Microsoft"]
publisher: "Microsoft Azure"
link: "https://azure.microsoft.com/en-us/explore/global-infrastructure/data-residency/"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Data residency in Azure

**Provenance.** Read the official Data security section and regional-service exceptions; no publication date displayed.

**Who is behind it.** Microsoft's cloud security/residency description; commercially interested self-report, not a model-specific transfer audit.

## Facts
- Azure identifies "IEEE 802.1AE MAC Security Standards" for all traffic between datacenters (Data security). Read October 17, 2026; original platform claim. ^f1
- Fine-tuned Global/DataZone deployments can place "custom model weights" temporarily outside the selected Geo (Data storage for regional services, Foundry Models exception). Same date/status; original service condition. ^f2
- Resilient network paths may cross Geo boundaries; inter-region replication uses "encrypted network connections" (Data security). Same date/status; original claim. ^f3

## Views
- Microsoft presents multiple encryption layers as its security basis (Data security); no measured protection or completeness estimate. ^v1

## Summary
This page combines a general link-protection assertion with an explicit custom-weight residency exception. Those two statements do not disclose the transfer protocol or cryptographic termination points for a particular model. Custom fine-tuned weights must not be silently treated as every frontier developer's base checkpoint; geographic request processing is also distinct from movement of weight files.

## Key numbers
No model-copy or transfer count disclosed.

## Methods and limits
Undated mutable service page; no per-route inventory, partner handoff, key custodian or monitoring evidence.
