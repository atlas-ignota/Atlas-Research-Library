---
type: source
kind: webpage
title: "Security"
author: ["Google Cloud"]
publisher: "Google Cloud documentation"
link: "https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/security?hl=en"
accessed: 2026-10-17
license: "CC BY 4.0; code samples Apache 2.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model-weight and datacentre security engineering"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Security

**Provenance.** Read GDC air-gapped security strategy, operator roles, upgrades, observability and emergency access. English edition retrieved with hl=en; an unsuffixed helper fetch returned Italian. The page shows an update date of 2026-10-13, not an original publication date.

**Who is behind it.** Google technical documentation describing its platform security. No customer-specific configuration or independent audit is presented.

## Facts

- General platform infrastructure operation can be performed by Google, a contracted third party or the customer (Security strategy). The IO "has no access to customer data"; customer platform administrators grant data access. As of displayed 2026-10-13 update; original vendor documentation. This general role permission is not a Gemini-specific operating entitlement. ^f1
- For offline maintenance, "the Infrastructure Operator processes all updates to customer systems" (Upgrade and update system). Google signs/publishes binaries; the IO downloads, validates, imports and deploys them. Same edition; original documented workflow, including software, firmware and malware signatures. ^f2
- Observability logs platform, services and workloads into a local time-series database exposed through UI/APIs (Log and monitor): "ingests and aggregates logs". Listed audit events include authorization, token revocation, administrative/control-plane changes and security events. Same edition; vendor design description, no actual log sample. ^f3
- For emergency access, a customer administrator must "explicitly grant access" to the infrastructure operator. Break-glass credentials are auditable, with multiparty approval in the SSH example (Break glass access). Same edition; original vendor procedure. ^f4

## Views

- Google presents separation of infrastructure and data authority, encryption and auditable emergency access as mechanisms for sovereignty and security. No quantitative misuse-monitoring guarantee is offered. ^v1

## Summary

The document supplies a concrete operational model for air-gapped infrastructure rather than model-content safety. Infrastructure operation is a role that may be filled by Google, a third party or a customer; customer platform administrators control access to customer data. Emergency troubleshooting can cross that boundary only through explicit customer-granted access and auditable credentials.

Updates are imported, not assumed to arrive over a live internet connection. Google signs and publishes binaries, and the infrastructure operator validates and transfers them into the environment before deploying them. The page applies this workflow to the platform's software, firmware and related security definitions. It does not separately specify how Gemini model versions are accepted or retired.

The local observability system aggregates platform, service and workload logs. Its event examples establish security and administrative auditability, including revocation-related events, but do not establish that prompt/response bodies are logged, that Google can inspect classified traffic, or that a model-content abuse classifier is running. General SIEM and endpoint security are different from misuse monitoring.

Gemini's model API has a narrower Google-operated contractual restriction, documented in the dedicated service terms. Reading the general infrastructure roles alone would misidentify who operates that model service.

## Key numbers

No classifier accuracy, model-content retention period or offline revocation deadline is stated.

## Methods and limits

Vendor architecture and procedures; no tenant experiment, named agency deployment or independent model-safety assessment. Platform security roles do not by themselves establish rights over Gemini weights.
