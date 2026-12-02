---
type: source
kind: webpage
title: "Continuous access evaluation for workload identities"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation-workload"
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

# Continuous access evaluation for workload identities

**Provenance.** Read prerequisites, event flow, resource coverage and limitations; page update reported as 2026-04-23 by the parallel reader.

**Who is behind it.** Microsoft documents its own implementation; introductory immediacy language has no measured latency distribution here.

## Facts

- Coverage is "Only single-tenant service principals registered in your tenant" (Supported identities), excluding third-party SaaS/multitenant apps. As of 2026-10-12; original documentation. ^f1
- "Managed identities aren't supported." (same section). Same date; original exclusion. ^f2
- Access enforcement is limited to "Microsoft Graph" (Resource providers); workload CAE tokens last up to 24 hours (How CAE works). Same date; original scope. ^f3

## Views

Microsoft recommends clients opt in with cp1 and handle claims challenges; disable/delete/high-risk events permit resource-side denial before expiry. Prescriptive, no workload-wide shutdown claim. ^v1

## Summary

The issuer and participating resource share revocation state. A supporting resource rejects an affected unexpired token with a 401 challenge. This reaches beyond passive token expiry within a specific identity/resource boundary.

## Key numbers

Workload CAE token lifetime up to 24 hours (How CAE works); validity ceiling, not revocation delay.

## Methods and limits

Documentation only; excludes many agent identity/resource types and says nothing about stopping previously submitted jobs.

## 2026-10-14 additional reading — timing and managed-identity exclusions

Parent re-read the complete prerequisites, event flow, supported scenarios and limitations in Microsoft's current page, footer updated 2026-04-23. Graph-only enforcement, single-tenant service principals, cp1 opt-in and exclusion of managed identities remain explicit. The supported events include service-principal disablement, deletion and high-risk detection. The introductory immediacy language supplies no numeric propagation deadline, measured quantile or experiment population. The up-to-twenty-four-hour CAE lifetime is not a measured revocation delay.

[[Managed identities FAQ - Azure token caching and deletion]] covers a separate workload population: existing managed-identity tokens can survive identity deletion, and the underlying service caches tokens for around twenty-four hours per resource URI. [[Troubleshoot Azure RBAC - propagation and listing caches]] distinguishes ordinary role removal from group-derived and management-group data-plane slow paths. [[Five Questions Five Drills - Foundry agent revocation test]] reports a sixty-second role-removal run, with an implementation-availability caveat. None establishes workload CAE's latency distribution. Cross-source scope analysis by codex-1.

