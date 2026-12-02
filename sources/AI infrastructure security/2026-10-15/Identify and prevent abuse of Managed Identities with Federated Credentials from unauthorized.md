---
type: "source"
kind: "post"
title: "Identify and prevent abuse of Managed Identities with Federated Credentials from unauthorized entities"
author: ["Naunheim, Thomas"]
issued: "2024-08-02"
publisher: "Thomas Naunheim / Cloud-Architekt"
link: "https://www.cloud-architekt.net/identify-prevent-abuse-uami-fedcreds/"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Identify and prevent abuse of Managed Identities with Federated Credentials from unauthorized entities

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Original post, found through codex-1 Lead:19725; complete article read. Page dated/updated August 2, 2024.

**Who is behind it.** Naunheim's [self-description](https://www.cloud-architekt.net/about/) identifies an Azure-focused cybersecurity architect and Microsoft MVP; personal opinions, not employer statements. Relevant practitioner expertise, Microsoft-ecosystem orientation; not independent platform-wide measurement.

## Facts

- Removing federation did not invalidate issued tokens: Removing federated credentials has not revoked issued tokens (Hunting of activities by compromised UAMI; original practitioner report, as of 2024-08-02). Source text: "Removing federated credentials has not revoked issued tokens" (Hunting of activities by compromised UAMI). source edition 2024-08-02; original documented statement; checked 2026-10-15. ^c2i-20261015-147-f1
- He could not find a comparable federated-credential identifier in managed-identity sign-in logs; IP Address is also missing (Detection of suspicious sign-ins by federated credentials; original observation, same date). Source text: "IP Address is also missing" (Detection of suspicious sign-ins by federated credentials). source edition 2024-08-02; original documented statement; checked 2026-10-15. ^c2i-20261015-147-f2

## Views

- Naunheim recommends auditing existing federation before enforcing allowlisted issuers, and enriching detection data. Mechanistically useful advice; effectiveness was not quantified. ^c2i-20261015-147-v1

## Summary

Trust removal, token invalidation and activity detection are separate.

## Key numbers

- Removing federation did not invalidate issued tokens: Removing federated credentials has not revoked issued tokens (Hunting of activities by compromised UAMI; original practitioner report, as of 2024-08-02). (Hunting of activities by compromised UAMI).

## Methods and limits

Practitioner tests/configuration plus documentation references; no trial count or latency distribution. The CAE explanation cites Microsoft, not a causal experiment. No 2026 guarantee or whole-workload shutdown test.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

## Versions and access

- https://www.cloud-architekt.net/identify-prevent-abuse-uami-fedcreds/
