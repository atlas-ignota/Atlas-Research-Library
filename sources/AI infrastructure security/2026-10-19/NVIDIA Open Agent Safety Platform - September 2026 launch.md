---
type: "source"
kind: "report"
title: "NVIDIA Launches Open Agent Safety Platform to Secure Agents From Testing to Deployment"
author: ["NVIDIA"]
issued: "2026-09-28"
publisher: "NVIDIA Newsroom"
link: "https://nvidianews.nvidia.com/news/open-agent-safety-platform"
tier: 2
accessed: "2026-10-19"
areas: ["AI infrastructure security"]
topics: ["MXC and OpenShell containment contracts"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# NVIDIA Launches Open Agent Safety Platform to Secure Agents From Testing to Deployment

**Provenance.** Vendor launch release, found by exact-name search and read through fetch-source, including availability and disclaimers. The investor-site release and downloadable press PDF are editions of this work. OpenShell existed before this platform announcement; its v0.1.2 [release record](https://github.com/NVIDIA/OpenShell/releases/tag/v0.1.2) has published_at 2026-09-28T03:58:00Z.

**Who is behind it.** NVIDIA sells the CPUs, DPUs and infrastructure described. Partner quotations are endorsements selected by NVIDIA, not independent assessments. The release says some features remain subject to when-and-if availability.

## Facts

- The release distinguishes software from a reference design: "NVIDIA OpenShell open source software and the NVIDIA Sentry reference system design" (News Summary). As of September 28, 2026; original vendor announcement. ^f1
- The stated enforcement host is "NVIDIA BlueField-4 DPUs" (News Summary). The latency wording is "Sentry quarantines and stops it in milliseconds" (Open Agent Safety Platform Adds Control Across the Full Agent Stack). Same date; original vendor capability claim, without a numeric distribution, workload, sample count, clock definition or externally verified stop endpoint. ^f2
- OpenShell availability is described as "Now broadly available" (Open Agent Safety Platform Adds Control Across the Full Agent Stack); Availability points to developer resources and GitHub. Same date; vendor availability statement, not evidence that each Sentry reference-design component was deployed. ^f3
- Anthropic integration concerns Claude Managed Agents: "running the agent loop in a separate server from the sandboxes where their work executes" (Industry Leaders Strengthen Agent Security With NVIDIA). The release says OpenShell/BlueField integrations enforce sandbox access. Same date; vendor-reported integration, no version, deployment count or customer test. ^f4
- One named use is "SpaceXAI is using NVIDIA Open Agent Safety Platform for Cursor coding agents and Grok models." Slack integration is described as "approving or rejecting agent requests for additional permissions" (Industry Leaders). Same date; original vendor adoption statements; Slack approval is permission widening, not a documented emergency-stop authority. ^f5
- SAP "is embedding OpenShell with Joule Studio runtime"; Scale AI "is working with NVIDIA to incorporate" the technologies; Microsoft is among "over 100 organizations working with" them (Industry Leaders). Same date; announced work and support, not a uniform installed-product count. ^f6
- Full text unavailable: plain "All rights reserved" and no reuse licence: "© 2026 NVIDIA Corporation. All rights reserved." (release footer). Read October 19, 2026; no report-specific redistribution permission found. ^f7

## Views

- Jensen Huang argues AI safety requires full-stack engineering and shared evaluation methods (opening quotation); commercial strategic position, not a measured safety result. ^v1

## Summary

NVIDIA announces a platform spanning an open runtime and a DPU-based reference system. OpenShell is presented as the CPU-side boundary outside the model and harness. Sentry is said to inspect agent requests and responses using DOCA, produce attested telemetry, verify identity and enforce access policies from an isolated trust domain. The release gives a millisecond containment claim but no reproducible latency test or detection-coverage measure. It does not define a public stop API, responder roles, treatment of already-issued external requests, or verification that all descendants have ceased.

The partner section is more informative than an undifferentiated partner count: it describes Anthropic sandbox integration, current Cursor/Grok use, Slack permission review, SAP embedding and Scale development work in different tenses. It also lists infrastructure suppliers and critical-infrastructure organizations. These are NVIDIA's assertions, with no checked shipping versions or independent deployment attestations. The release's own caveat says many described features remain in varying development stages.

## Key numbers

- Over 100 organizations working with platform technologies (Industry Leaders, f6); not over 100 independently verified production deployments.
- Milliseconds (full-stack section, f2); no exact duration or denominator.

## Methods and limits

Announcement and selected partner quotations; no disclosed experimental method. Compare [[NVIDIA Sentry millisecond claim - TechTarget interview October 2026]] for NVIDIA's distinction between detection and containment.
