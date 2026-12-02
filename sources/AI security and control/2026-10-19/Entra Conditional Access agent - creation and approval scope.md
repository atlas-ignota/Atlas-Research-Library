---
type: source
kind: webpage
title: "Conditional Access Optimization Agent Settings"
author: ["Microsoft"]
issued: 2026-05-22
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/entra/security-copilot/conditional-access-agent-optimization-settings"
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

# Conditional Access Optimization Agent Settings

**Provenance.** Original settings guide, complete relevant sections read from helper text; displayed update May 22, 2026. ServiceNow integration and activity-triggered runs are preview.

**Who is behind it.** Microsoft documents its own identity-security agent. Claimed security improvements are not measured here.

## Facts

- By default the agent "can't create new policies", including report-only policies; an optional setting permits unattended report-only creation (Capabilities). As read October 19, 2026; original specification. ^f1
- Even with that setting, an "administrator must approve" a new policy before enforcement. With it disabled, report-only creation also requires approval (Capabilities). Original documented gates, as read October 19, 2026. ^f2
- ServiceNow integration can implement changes automatically "when the change request is approved" (ServiceNow integration). This is an approval-triggered action, not evidence of arbitrary unapproved policy enforcement. As read October 19, 2026. ^f3
- The agent's automatically assigned permission list includes "Policy.Create.ConditionalAccessRO" (Agent permissions). Original scope listing as read October 19, 2026. ^f4

## Views

- Microsoft presents configurable scope, instructions and phased rollout as organizational controls, without an independent safety evaluation. ^v1

## Summary

Unattended assessment and optional report-only creation are separated from enforcing a new policy. A change-management approval can trigger implementation through ServiceNow. Specific users/groups can be excluded through custom instructions.

## Methods and limits

The trigger sections conflict on six- versus four-hour cooldowns; no single cadence inferred. This page supplies no universal action-undo guarantee. See [[Entra Conditional Access phased rollout - failure thresholds and rollback]].
