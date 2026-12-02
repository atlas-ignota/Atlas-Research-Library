---
type: source
kind: webpage
title: "Troubleshoot Azure RBAC"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/role-based-access-control/troubleshooting"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Troubleshoot Azure RBAC — propagation and listing caches

**Provenance.** Microsoft's original troubleshooting reference, found by following an Azure agent revocation drill's citation. Read the role-assignment propagation, management-group data-plane and PowerShell listing-cache sections, not the complete troubleshooting guide. Footer updated 2026-05-06; initial issue date absent.

**Who is behind it.** Microsoft explaining its own role authorization system. The estimates are operational documentation, without published underlying trials or reliability statistics.

## Facts

- Adding/removing role assignments can take "up to 10 minutes" to take effect (Role assignment changes are not being detected, Solution 1). As of 2026-05-06 update; original provider guidance. ^f1
- For managed identities granted access through groups, caches persist per resource URI for "around 24 hours"; group/role membership changes can take hours (same section, Cause/Solution 2). Same as-of date; original guidance. ^f2
- Built-in roles with DataActions added/removed at management-group scope can leave data-plane access unchanged for "several hours" (Role assignment changes at management group scope are not being detected). Same as-of date; original scope-specific exception. ^f3
- PowerShell may list a removed role for another "around 10 minutes" because its listing cache has not refreshed (Removing role assignments using PowerShell takes several minutes). Same as-of date; original description of stale observation, not continued authorization. ^f4

## Views

- Microsoft recommends refreshed sign-in/access tokens for ordinary role-assignment changes and a subscription-wide role-list query filtered by principal to avoid a stale PowerShell listing. These troubleshooting steps improve the observer's view; they do not demonstrate rejection of a token held by an adversary. ^v1

## Summary

The guide identifies multiple delays that can look similar in an incident dashboard while having different security implications. Ordinary role-assignment propagation can take ten minutes. Managed-identity access mediated through group membership can take hours because its identity infrastructure maintains a separate cache. Built-in data-action permissions inherited from management-group assignments have another explicitly hours-long propagation case, limited to that scope and the data plane.

The final case is a measurement trap: a command that lists assignments can continue displaying a role that has already been removed. Microsoft's explanation is a client-side PowerShell listing cache. Such an observation does not prove that requests signed with the principal's token are still authorized. Conversely, disappearance from an administrative list cannot alone certify denial at the actual resource.

**Library interpretation:** the ten-minute guidance is useful but cannot serve as a universal Azure workload stop deadline. A revocation measurement should record whether a permission was direct or group-derived, the assignment scope, and the actual data-plane operation attempted with the retained token. The endpoint should be repeated rejection of that operation, with management-list state recorded separately. [[Five Questions Five Drills - Foundry agent revocation test]] gives a sixty-second observation for one direct grant, which neither estimates these slower paths nor contradicts them. These documented allowances remain different evidence from a measured latency distribution.

## Key numbers

- Ordinary assignment changes: up to 10 minutes (^f1).
- Managed-identity group path: approximate 24-hour cache, hours for change (^f2).
- Management-group DataActions: several hours (^f3).
- PowerShell list refresh: around 10 minutes (^f4), an observation delay.

## Methods and limits

Selected official troubleshooting sections; no experimental methods, n, percentiles, observed maxima or adversarial conditions. The publication does not establish that refreshing the defender's own token invalidates an attacker's retained token. See [[Managed identities FAQ - Azure token caching and deletion]] for identity-deletion semantics.
