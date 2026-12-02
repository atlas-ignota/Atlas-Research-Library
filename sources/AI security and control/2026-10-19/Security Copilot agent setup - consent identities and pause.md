---
type: source
kind: webpage
title: "Setup and Manage Security Copilot agents"
author: ["Microsoft"]
issued: 2026-03-23
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/copilot/security/agents-manage"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Automated security actions authority and recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Setup and Manage Security Copilot agents

**Provenance.** Original administration guide, read in full from helper-cached page; displayed update March 23, 2026. Includes a prerelease disclaimer.

**Who is behind it.** Microsoft documents its own platform; no evidence here of observed guardrail effectiveness.

## Facts

- Setup assigns an identity, trigger, permissions and plugins (Set up Microsoft-built agents): "Identity" means the credentials used during execution. As read October 19, 2026; original platform documentation. ^f1
- A partner agent accessing the listed Microsoft products needs a "Global Administrator within the tenant" to consent; "approval isn't required" if Microsoft-product permissions are unnecessary (Set up partner-built agents). This is setup consent, not approval of each later action. Original specification as read October 19, 2026. ^f2
- Agents can run automatically or manually and be paused "to stop its operations temporarily" (Run or pause an agent). As read October 19, 2026; original documented control. ^f3

## Views

- Microsoft recommends least-privilege roles, reserving Global Administrator for exceptional cases (Set up partner-built agents). ^v1

## Summary

The guide distinguishes organizational permission grants from triggers that run an agent later. Owners and contributors configure execution and manage feedback memory. Pausing is documented generically; the page does not specify cancellation latency, treatment of already-issued external commands, or reversal of completed changes.

## Methods and limits

Documentation snapshot, without runtime tests. Agent-specific behavior can differ: [[Intune Vulnerability Remediation Agent - guidance and stopping limits]].
