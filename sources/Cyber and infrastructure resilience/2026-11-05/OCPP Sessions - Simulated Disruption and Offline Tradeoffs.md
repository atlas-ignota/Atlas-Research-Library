---
type: "source"
kind: "article"
title: "How Mishandling of WebSockets Can Cause DoS and Energy Theft"
link: "https://www.saiflow.com/blog/how-mishandling-of-websockets-can-cause-dos-and-energy-theft"
author: ["Saposnik, Lionel Richard"]
issued: "2025-09"
publisher: "SaiFlow"
accessed: "2026-11-05"
bib: "page"
retracted: false
license: "All rights reserved; no reuse license found"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-vehicle charging attacks, grid models and recovery"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# How Mishandling of WebSockets Can Cause DoS and Energy Theft

**Provenance.** Imported from dot escher 2026-11-04/OCPP Sessions - Simulated Disruption and Offline Tradeoffs.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://www.saiflow.com/blog/how-mishandling-of-websockets-can-cause-dos-and-energy-theft).

**Who is behind it.** SaiFlow reports its own charging-security research and markets its product in the article. Provider tests and demonstrations were not independently reproduced.

## Facts

- The team says it "tested the attack with multiple known CSMS providers" (Uncovering The Problem). As of the displayed September 2025 edition; original vendor research claim. It gives neither a complete sample count nor a selection method or full provider list. ^f1
- A demonstration caption says "we simulate the original charge point connection" (OCPP Hijack Use Cases, case 1). The implementation discussed in Example attack on CSMS is named Steve in the article. Original demonstration account in the displayed September 2025 edition; no measured field energy loss or grid outage follows from it. ^f2

## Views

SaiFlow recommends authentication and monitoring changes to address connection ambiguity. The inspected demonstrations do not establish successful field rollout or recovery. ^v1

## Summary

SaiFlow explains how ambiguous handling of duplicate WebSocket sessions can disrupt the relationship between a charge point and its management system. The research includes provider testing and simulated connections, with different behavior across implementations. The article does not publish a complete sampling frame, and the demonstrations do not show field exploitation or measured energy theft. Outcomes also depend on charge-point configuration: loss of management connectivity may cause charging refusal, unauthorized use or other conditional behavior, rather than one inevitable effect. Authentication and monitoring are proposed mitigations, not measured deployment or recovery results. The work is useful mechanism-level evidence about identifier trust and connection management at a charging boundary. It does not establish fleet-wide exploitability, incident prevalence or aggregate grid consequences. Its displayed page date should not be mistaken for an independently verified original discovery date.

Importer assessment: identifier-only trust and ambiguous connection handling create a management boundary problem. The report does not demonstrate field exploitation, measured energy theft or aggregate grid disruption. Authentication and monitoring proposals are recommendations, not verified deployment or recovery results.

## Key numbers

- Multiple providers, but no full sample denominator (Uncovering The Problem).

## Methods and limits

Read the complete substantive article including demonstrations, source-code discussion and mitigation recommendations. Did not execute code or inspect linked software.

## Full-text handling

Full-text unavailable: plain "All rights reserved" and no reuse licence: the footer states "© 2026 SaiFlow. All rights reserved."
