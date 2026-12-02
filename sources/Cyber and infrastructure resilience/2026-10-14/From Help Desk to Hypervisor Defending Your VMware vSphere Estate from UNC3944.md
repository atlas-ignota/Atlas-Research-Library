---
type: "source"
kind: "post"
title: "From Help Desk to Hypervisor: Defending Your VMware vSphere Estate from UNC3944"
author: ["Mandiant"]
issued: "2025-07-23"
publisher: "Google Cloud Blog"
link: "https://cloud.google.com/blog/topics/threat-intelligence/defending-vsphere-from-unc3944/"
accessed: "2026-10-14"
tier: 3
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Shared-provider compromise and cascading service failure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# From Help Desk to Hypervisor: Defending Your VMware vSphere Estate from UNC3944

## Provenance

Imported from `dot escher 2026-10-14/From Help Desk to Hypervisor - Independent Recovery and vSphere Control.md`. Two quoted fact blocks were checked against [Google Cloud Blog, 2025-07-23](https://cloud.google.com/blog/topics/threat-intelligence/defending-vsphere-from-unc3944/). The importer read the cited passages.

## Who is behind it

Mandiant/Google investigators report direct incident experience and sell security services. Cases are anonymized; the article is defensive guidance rather than an independently audited effectiveness study.

## Facts

- Mandiant describes attackers using compromised backup administration to "delete all backup jobs, snapshots, and repositories" (Phase 4). Original investigator account, published 2025-07-23; not a population-wide incidence estimate. ^f1

- The guide says ESXi audit records are "not enabled by default" (ESXi Host Audit Logs). Original technical guidance as of 2025-07-23; not a test of every current installation. ^f2

## Views

Mandiant recommends separate backup credentials/security domains and immutable repositories (Phase 4), reasoning that compromised production identity should not grant backup deletion power. Recommendations are strong at the mechanism level; comparative recovery times are not supplied. ^v1
