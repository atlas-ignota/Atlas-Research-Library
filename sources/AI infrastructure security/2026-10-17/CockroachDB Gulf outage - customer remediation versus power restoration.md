---
type: "source"
kind: "webpage"
title: "Cluster unavailability and degraded cluster operations in AWS me-central..."
author: ["Cockroach Labs"]
issued: "2026-03-01"
publisher: "CockroachDB Cloud Status"
link: "https://status.cockroachlabs.cloud/incidents/fhx8k1nh1kz7"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Datacentre outages and downstream service restoration"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cluster unavailability and degraded cluster operations in AWS me-central...

**Provenance.** Original CockroachDB Cloud status thread, March 1–11, read in helper text. The title is visibly truncated on the source page; the full incident body identifies UAE and Bahrain.

**Who is behind it.** An affected AWS customer/managed-database vendor. Its own cluster observations are first-party; the physical explanation repeats AWS. No affected-customer count or independent facility inspection.

## Facts
- March 2, 17:50 UTC says UAE clusters "are currently unavailable" with two AWS zones out, while one Bahrain-zone outage caused degraded cluster performance. As of update; original product-impact account. ^f1
- March 11, 19:51 UTC says AWS had "not yet fully restored power" and Cockroach had engaged all directly impacted customers with remediation guidance, including cross-region restoration where applicable. Original customer-support account; no proof every cluster was restored. ^f2
- The same closing update says "Cluster creation in the affected regions remains restricted pending full AWS recovery." Original product restriction, despite incident resolution from Cockroach's perspective. ^f3

## Views
- Cockroach recommends single-region customers prepare disaster-recovery plans and alternative-region backups. Its March 11 closure reflects provision/completion of remediation steps, without a quantified infrastructure-restoration confidence or deadline. ^v1

## Summary
The thread distinguishes database unavailability in the UAE from degraded Bahrain performance during the initial event. It also distinguishes AWS API recovery reports from Cockroach's own validation: on March 2, 01:51 UTC, AWS reported progress but Cockroach still observed impact. Early fire and power-shutdown descriptions are repeated provider information.

By March 11 the company had supplied remediation or guidance to all directly affected customers and closed its incident. It expressly retained a restriction on creating new clusters and said power restoration was incomplete. This supports a customer-response endpoint, not a claim that damaged facilities, original resources or all tenant data had recovered. No destroyed-server count, permanent data-loss measurement or later April Bahrain outcome appears in this March thread.

## Key numbers
Two UAE zones and one Bahrain zone in the March 2 account (f1); March 11, 19:51 UTC support-based closure (f2–f3).

## Methods and limits
Timestamped first-party status narrative; physical cause rests on AWS. The March closure predates later Gulf damage and cannot measure its final outcome.
