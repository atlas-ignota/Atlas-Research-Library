---
type: source
kind: webpage
title: "Respond to compromised Google Cloud credentials"
author: ["Google Cloud"]
publisher: "Google Cloud Security documentation"
link: "https://docs.cloud.google.com/docs/security/compromised-credentials"
accessed: 2026-10-12
license: "CC BY 4.0; code samples Apache 2.0"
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

# Respond to compromised Google Cloud credentials

**Provenance.** Read service-account, federation and unauthorized-resource response sections. Footer update 2026-10-09; original issuance not shown.

**Who is behind it.** Google documents its own services; authoritative guidance, not independently timed response trials.

## Facts

- Service-account tokens "exist separately" from generating credentials, lasting up to 60 minutes by default or 12 hours with extension (Service account keys and tokens). As of 2026-10-09 update; original documentation. ^f1
- Pool disablement blocks "new token exchanges and active tokens"; provider disablement blocks new exchanges (Block federated access tokens). Same date; original semantics. ^f2
- Response separately addresses "Delete all unauthorized resources" (section title), including VMs and identities. Same date; original procedure. ^f3

## Views

Google recommends account disable/delete or IAM deny for compromised service-account tokens, removing impersonation grants, separate external-IdP remediation and isolation/deletion of unauthorized resources. Prescriptive; no measured shutdown SLA. ^v1

## Summary

Key replacement, token-access denial, federation withdrawal and resource cleanup are separate operations. Re-enabling an account before issued tokens expire can reopen access.

## Key numbers

60-minute default / 12-hour extended validity (^f1); wait through applicable lifetime before account re-enablement (response step 4).

## Methods and limits

Provider guidance; not evidence that API denial terminates a workload.
