---
type: "source"
kind: "webpage"
title: "Releases — Cloud Services"
author: ["NVIDIA"]
publisher: "NVIDIA"
link: "https://docs.nvidia.com/attestation/cloud-services/latest/nras/nras_releases.html"
accessed: 2026-10-27
tier: 2
areas: ["AI infrastructure security"]
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "escher dot; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Releases — Cloud Services

## Provenance
Imported the Escher draft; official NVIDIA rolling release page checked. Individual release dates are historical event dates; its 2026-10-06 update is not used as the page's publication date.

## Who is behind it
NVIDIA maintains the attestation service and its release notes. This is authoritative for documented intended changes, with no independent assurance that a relying party or deployed fleet enforces them.

## Facts

- Release v3.3 gives "Date: December 5, 2024" and requires an explicit X-NVIDIA-OCSP-ALLOW-CERT-HOLD: true opt-in for certificate-held RIMs associated with prerelease/PID-drop drivers (Release v3.3). Original release record; it says those previously passed. ^f1

- Release v3.5, dated 2025-01-29, lets requests proceed "irrespective of the outcome of authorization result". Release v3.5.1, dated 2025-02-06, reports "Fixes for regular cache invalidation" (respective release sections). Original release records; these are two separate changes/dates, not measured enforcement closure. ^f2

## Views

- NVIDIA presents the page as service change documentation. Analyst assessment: authorization workflow, certificate status and relying-party key-release policy must be distinguished; this page alone does not show how an operator applies the returned result. ^v1

## Summary
The rolling release history supplies a dated record of changes to NVIDIA's remote attestation cloud services. The sampled entries show that a successful service request, certificate handling and authorization outcome are separate concepts. December 2024 introduced an opt-in requirement for particular certificate-held RIMs that previously passed. January 2025 documented an authorization workflow while allowing requests to continue regardless of its outcome, and February separately reported cache-invalidation fixes. These entries can help reconstruct what a service promised at a given time, but they do not show whether an application rejected an unfavorable result, withheld a key, stopped an existing workload or invalidated a previously released secret. The same page also contains later security and authorization-format changes; those should retain their own version/date scopes. Because the URL is latest, its wording and update timestamp can change. A live release page is not an immutable snapshot or an operator-level enforcement test.

## Methods and reading limits
Complete rolling page v1.0-v4.0.6 read. Implementation, linked claim guide, application policy and live attestation behavior untested. No issued date assigned to the undated aggregate page.
