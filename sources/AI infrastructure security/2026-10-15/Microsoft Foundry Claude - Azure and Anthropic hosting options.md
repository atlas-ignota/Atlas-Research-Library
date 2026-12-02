---
type: source
kind: webpage
title: "Data, privacy, and security for Claude models in Microsoft Foundry"
author: ["Microsoft"]
issued: 2026-06-29
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/claude-models/data-privacy"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Data, privacy, and security for Claude models in Microsoft Foundry

**Provenance.** Read complete substantive page despite an authorization banner; date is last update. No separate reuse grant verified. [Learn terms](https://learn.microsoft.com/en-us/legal/termsofuse), Documents, prohibit being "copied or posted on any network computer"; no full text made.

**Who is behind it.** Microsoft describes its commercial integration, not an independent custody audit.

## Facts
- Both hosting options retain Anthropic as "seller and operator" (Introduction). As of 2026-06-29 edition, accessed 2026-10-15; original disclosure. ^f1
- Azure hosting processes request ingress, API services and "GPU inference" on Azure (Hosted on Azure). Same date; original. ^f2
- Anthropic hosting can process data "outside of your selected Azure region" (Hosted on Anthropic Infrastructure). Same date; original. ^f3

## Views
- No explicit replica-count or inventory assessment.

## Summary
Foundry supports materially different physical hosting arrangements under one product. Azure hosting does not by itself transfer model operation from Anthropic to Microsoft.

## Key numbers
- Two hosting options (Introduction).

## Methods and limits
No artifact count, region-by-model replica census, key-access roster or backup/DR topology.
