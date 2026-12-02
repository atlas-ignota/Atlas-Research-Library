---
type: "source"
kind: "webpage"
title: "Confidential VM pricing"
author: ["Google Cloud"]
publisher: "Google Cloud"
link: "https://cloud.google.com/confidential-computing/confidential-vm/pricing"
tier: 2
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Remote attestation of AI inference", "AI inference cost and energy"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Confidential VM pricing

**Provenance.** Official pricing table read in its default Iowa/us-central1 selection. No publication date is displayed.

**Who is behind it.** Cloud provider's purchasable tariff; reliable for displayed charges, without performance or security validation.

## Facts

- H100 a3-highgpu-1g has an additional Spot charge $0.4391592/hour and DWS Flex-Start charge $0.512173102/hour; On-demand is N/A (GPU table, "total additional cost"). As of access 2026-10-13; original tariff. ^f1
- RTX PRO 6000 g4-standard-48 adds $0.45/hour on demand, $0.09 Spot or $0.22 Flex-Start (same table, "On-demand price"). Same as-of; original tariff. ^f2
- Confidential G4 also adds $0.08/GPU-hour for NVIDIA software (Software License table, "Price per GPU"). Same as-of; original tariff. ^f3

## Views

- No quantified efficacy or overhead view is supplied; this is a charge schedule. ^v1

## Summary

Published surcharge evidence makes a budget concrete. The displayed fee is only one cost component: it cannot establish the expense of classifier execution, request receipts or operational assurance.

At 720 billed hours, this reader calculates H100's additional charge as approximately $316.19 on Spot or $368.76 on Flex-Start. For one on-demand G4 GPU, $0.45 plus $0.08 gives $0.53/hour, or $381.60 across 720 hours. These are arithmetic illustrations for the displayed region and modes, not quotations for an actual workload. The operator would still need a matching base-machine price and utilization assumptions.

## Key numbers

- Additional hourly fees: f1–f3; derived 720-hour illustrations above.

## Methods and limits

Current default-region tariff, separate from Compute Engine charges. Spot prices change; no total bill, retrofit budget or classifier-specific fee supplied.
