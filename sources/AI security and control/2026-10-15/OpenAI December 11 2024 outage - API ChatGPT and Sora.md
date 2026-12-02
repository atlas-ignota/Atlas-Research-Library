---
type: "source"
kind: "report"
title: "API, ChatGPT & Sora Facing Issues"
author: ["OpenAI"]
publisher: "OpenAI Status"
link: "https://status.openai.com/incidents/01JMYB483C404VMPCW726E8MET/write-up"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# API, ChatGPT & Sora Facing Issues

## Provenance

Official postmortem of the December 11, 2024 incident, found by targeted status-page search. Read the complete substantive write-up from the prescribed fetch helper. Other editions: original incident https://status.openai.com/incidents/ctrsv3lwd797 and migrated incident https://status.openai.com/incidents/01JMYB483C404VMPCW726E8MET. The standalone write-up was used for the refined recovery times; the early resolved update gives approximate, different recovery milestones. A separate publication date is not displayed on the standalone page.

## Who is behind it

OpenAI is the affected supplier investigating its own infrastructure. It has direct operational knowledge and an incentive to reassure customers; no underlying telemetry or independent audit is provided.

## Facts

- OpenAI reports degradation or unavailability from 15:16 to 19:38 PST on December 11, a calculated 4h22 overall incident interval; it does not say every request failed for this entire time. Exact anchor: "significant degradation or complete unavailability" (Impact). As of 2024-12-11. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f1

- API substantial recovery was 17:36 PST and full recovery 19:38 across models; ChatGPT full recovery was 19:01. These are supplier recovery milestones, not downstream workflow completion times. Exact anchor: "full recovery across all models" (Impact). As of 2024-12-11. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f2

- A telemetry rollout overloaded Kubernetes control planes, disrupted DNS discovery and impeded rollback access. Engineers began moving traffic at 15:27; the first cluster recovered at 16:36. Exact anchor: "Remediation was very slow" (Root Cause; Remediation; Timeline). As of 2024-12-11. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f3

## Views

- OpenAI recommends phased infrastructure rollouts, control-plane failure injection, emergency administrative access, decoupled service discovery and practiced cluster replacement (Prevention). These are announced remediation measures, without measured later effectiveness or stated confidence. ^v1

## Summary

This is a concrete natural experiment in losing one major API supplier across its model portfolio. The same infrastructure incident also affected the supplier's consumer products, so ChatGPT-only reports cannot measure API exposure. The postmortem explains a common failure that spanned many clusters: a resource-intensive telemetry deployment and expiring DNS caches turned administrative-plane overload into serving failures. Recovery required restoring control-plane access before removing the faulty service.

The principal downstream inference needs separate evidence: Vapi reported using Azure OpenAI during this event, while a mirrored Zapier notice reported failed automation steps and planned replay. OpenAI publishes neither downstream company counts nor dollar losses, and no fallback adoption fraction follows from its aggregate availability report. Model withdrawal across independent hosts would also remove a substitute route that remained possible during this infrastructure outage.

## Key numbers

- 4h22: overall degradation interval, Impact (f1).
- 2h20: onset to substantial API recovery; 4h22 to full API recovery, calculated from Impact (f2).
- 11 minutes: onset to beginning traffic movement; 80 minutes to first recovered cluster, Timeline (f3).

## Methods and limits

- First-party retrospective; no customer-weighted failure fraction, request loss count, downstream recovery audit or economic-loss estimate.
- Keep substantial recovery, full recovery, incident closure and downstream replay separate. The incident affected a provider portfolio; it was not an all-host withdrawal of one model version.
