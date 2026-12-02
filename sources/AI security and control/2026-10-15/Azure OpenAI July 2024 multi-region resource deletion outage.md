---
type: "source"
kind: "report"
title: "Post Incident Review (PIR) – Azure OpenAI Service – Errors in multiple regions"
author: ["Microsoft Azure"]
publisher: "Azure Status"
link: "https://azure.status.microsoft/en-us/status/history?trackingid=4L44-3F0"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Service restoration and backup readiness after infrastructure failures","Cloud control-plane failures and recovery validation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
report-number: "4L44-3F0"
---

# Post Incident Review (PIR) – Azure OpenAI Service – Errors in multiple regions

## Provenance

Read the complete selected Azure PIR, tracking ID 4L44-3F0, through the prescribed helper. Found by triangulating GitHub's July report with the provider's resource-deletion account. The page groups the incident under July 13, 2024; a separate PIR publication date is not stated.

## Who is behind it

Microsoft operates Azure OpenAI and investigates its own deployment automation. Detailed chronology is first-party evidence; no independent request trace is released.

## Facts

- A cleanup operation deleted critical resources and affected Azure OpenAI base-model endpoints during July 13, 00:00–23:35 UTC, spanning half the offered regions. Exact anchor: "14 of the 28 regions" (What happened?). As of 2024-07-13. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f1

- New standard fine-tuned deployments were unavailable in four regions from July 13, 01:00 to July 15, 16:54 UTC; existing deployed models could still serve inference. Exact anchor: "currently deployed models" (What happened?). As of 2024-07-15. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f2

- Rebuilding required secure model transfer and serial deployments inside each region/model pool, although pools ran in parallel; some services needed manual fixes. Exact anchor: "each deployment is serial" (How did we respond?, 02:00 UTC; model-specific recovery notes). As of 2024-07-15. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f3

## Views

- Azure recommends endpoints in multiple regions and consideration of its global deployment offer (customer mitigation section). These are architectural recommendations, not evidence that customers had working failover. No confidence interval is supplied. ^v1

## Summary

An ostensibly regional automation service read a global configuration. Incorrect resource inventories caused a cleanup change to delete serving VMs and model endpoints in many regions before region-by-region safeguards could intervene. Both pay-as-you-go and provisioned-throughput endpoints were involved. Most models and regions recovered by 10:20 UTC, but the tail extended to 23:35; fine-tuning deployment management remained impaired into July 15.

The recovery account exposes physical and organizational costs beneath an API: copying model artifacts, rebuilding pools, reconnecting networking and identities, and coordinating multiple teams. A planned recall that preserves healthy replacement pools could be cheaper than this destructive failure; an emergency withdrawal that forces new capacity could encounter similar constraints. GitHub describes a matching July 13 partner cleanup incident, but does not name Azure, so identifying the two as one causal chain is explicit triangulation, not a direct GitHub attribution.

## Key numbers

- 14 of 28 regions; base-model overall interval 23h35, What happened? (f1).
- Four regions; fine-tuning deployment-management interval 63h54, calculated from What happened? (f2).
- Most models/regions recovered by 10:20 UTC; all base models by 23:35, provider Timeline.

## Methods and limits

- Full incident envelopes are not per-customer downtime. Existing fine-tuned inference and creation of new deployments had different outcomes.
- No customer counts, loss estimates, alternate-provider adoption rate or all-host model withdrawal was measured.
