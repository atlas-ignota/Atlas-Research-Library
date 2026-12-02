---
type: "source"
kind: "webpage"
title: "Securing workload identities"
author: ["Microsoft"]
issued: "2025-08-06"
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/entra/id-protection/concept-workload-identity-risk"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Machine-identity abuse detection and cloud monitoring"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Securing workload identities

**Provenance.** Original Microsoft product documentation, found by workload-identity detector searches and read through fetch-source. The page displays last updated August 6, 2025; that is the version date above. Despite a generic authorization banner, the fetched file contains the full article and detection table.

**Who is behind it.** Microsoft defines the scope of its own Entra ID Protection product and premium licensing. Authoritative for advertised support, commercially interested in effectiveness; this is no independent performance evaluation.

## Facts

- Product scope includes single-tenant apps, non-Microsoft SaaS and multitenant apps, but "Managed Identities aren't currently in scope" (Note). As read October 16, 2026; original provider specification. This is a major boundary for Azure workloads, not a claim of all machine-identity coverage. ^f1
- Every listed workload risk detection is classified "Offline" (Workload identity risk detections table): threat intelligence, suspicious sign-ins, administrator-confirmed compromise, leaked credentials, malicious/suspicious applications, anomalous service-principal activity and suspicious API traffic. As read October 16, 2026; original coverage catalogue, not eight independently evaluated detectors. ^f2
- Suspicious sign-ins learns a service principal's baseline; the paragraph gives "between 2 and 60 days" while describing learning and later unfamiliar properties (same table). Features include IP/ASN, resource, user agent, hosting status, country and credential type. It warns: "Sign-ins that are initiated after an authorized configuration change might trigger this detection." As read October 16, 2026; original vendor design/false-positive caveat, not measured false-alarm frequency or TTD. ^f3
- Risk-based Conditional Access has narrower scope: "Policy can be applied to single-tenant service principals registered in your tenant"; SaaS, multitenant apps and managed identities are excluded (Enforce access controls). As read October 16, 2026; original provider specification. Detectability and automated blocking scope differ. ^f4

## Views

- Microsoft argues workload identities are harder to manage because they cannot perform MFA and often have weak lifecycle/secret management. It recommends validating flagged activity, confirming compromise and rotating credentials (opening; investigation/remediation sections). No numerical confidence or efficacy estimate. ^v1

## Summary

The documentation establishes an actual provider monitoring surface for application identities. Its behavioural features look for deviations in service-principal sign-ins, directory administration and Graph API use; additional risk comes from threat intelligence, matching leaked credentials and application-policy violations. A manual administrator-confirmed compromise also appears in the risk-detection table, so a risk entry does not necessarily demonstrate autonomous discovery.

Coverage is conditional on identity type. In particular, managed identities are excluded, even though they are common cloud workload authority. Conversely, app-risk detection covers some SaaS and multitenant applications which the described Conditional Access mechanism cannot itself block. Premium licensing changes detail and remediation availability, rather than the page asserting that unlicensed tenants receive no detections.

The suspicious-sign-in paragraph describes a learning period and properties evaluated after that baseline exists. Treating its two-to-sixty-day wording as observed detection delay would misstate the source. Likewise, a warning that legitimate configuration changes can trigger flags establishes a plausible false-positive mechanism, not a measured rate. Nothing here supplies a malicious/benign test population, labelled attacks or a workload-specific distribution of time to an alert.

## Detection measures and limits

Provider Microsoft detects/flags; customer administrators investigate, and can also create the manual confirmation signal. Ground truth: no published evaluation; leaked credentials are checked for validity, and other detections are described as product logic. Detection rate, false-alarm rate and measured attack-to-alert latency: all unreported. All listed detections are offline. [[Entra workload credential exposure simulation - eight-hour provider expectation]] gives a separate test recipe for exposure, not abuse. [[Entra agent identity protection - advertised offline detections]] describes the distinct agent identity surface.
