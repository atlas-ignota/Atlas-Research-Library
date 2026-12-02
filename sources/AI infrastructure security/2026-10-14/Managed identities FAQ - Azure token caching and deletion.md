---
type: source
kind: webpage
title: "Managed identities for Azure resources frequently asked questions"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/managed-identities-faq"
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

# Managed identities FAQ — Azure token caching and deletion

**Provenance.** Original Microsoft FAQ found by parallel revocation research; parent fetched and read the administration/concepts/limitations text, especially the two token questions. Footer updated 2026-09-02; no initial publication date used.

**Who is behind it.** Microsoft documents its own identity service. It is authoritative on intended caching and deletion semantics, but supplies no empirical latency distribution or audited guarantee.

## Facts

- Tokens issued before managed-identity deletion "will still be valid until their original expiry" (What happens to tokens after a managed identity is deleted?). As of 2026-09-02 update; original provider documentation. Deletion blocks new token requests from previously associated resources. ^f1
- The same section says "Azure RBAC" can continue accepting those tokens until expiry, whereas some endpoints check directory existence and reject earlier. Same as-of date; original endpoint-dependent behavior. ^f2
- Managed-identity back ends cache per resource URI for "around 24 hours" (Are managed identities tokens cached?). Same as-of date; original approximate cache duration, not a token-revocation percentile. ^f3
- Permissions can take hours to change and token refresh cannot be forced before expiry: "it isn't possible to force" refresh (same question). Same as-of date; original limitation. ^f4

## Views

- Microsoft points readers to its managed-identity authorization limitations. It gives no claim that identity deletion terminates already running workloads or that all resource providers reject an existing token simultaneously. ^v1

## Summary

This FAQ explains two different reasons workload authority can persist. First, a token can remain valid after its managed identity has been deleted. Removing the identity stops later issuance, but the recipient resource decides whether an earlier token still authorizes a request. Some resources consult the directory and notice the missing object; Azure RBAC may continue accepting the token until expiration. A successful identity-delete response therefore does not establish resource-side denial.

Second, managed-identity infrastructure caches tokens separately from application processes. The provider describes a cache indexed by resource URI with an approximate one-day duration. Permission changes can consequently take hours to appear, and application developers cannot force an early refresh. This is particularly relevant to group-mediated permission changes, described more specifically in [[Troubleshoot Azure RBAC - propagation and listing caches]].

**Library interpretation:** the day-scale cache allowance is a concrete slow path to include in testing, but it is not an observed p99 or universal twenty-four-hour cutoff. It must also be kept separate from the up-to-twenty-four-hour CAE tokens described in [[Continuous access evaluation for workload identities - Microsoft Entra ID]]: that mechanism excludes managed identities. For an actual stop exercise, record the token's remaining expiry, the resource URI, directory checks, and whether the action revokes a role, changes group membership or deletes the identity.

## Key numbers

- Approximate per-resource-URI managed-identity cache: 24 hours (^f3).
- Permission changes: several hours possible; no forced refresh (^f4).
- Residual validity after deletion: the existing token's original expiry, with endpoint-specific checks (^f1–^f2).

## Methods and limits

Documentation, no experiments. “Around” is approximate and does not establish a maximum. The page does not give one universal lifetime for every managed-identity token or a stopping-time bound for downstream work. Microsoft Learn's extraction includes an authorization banner, but the substantive FAQ and footer were present and read.
