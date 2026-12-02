---
type: "source"
kind: "webpage"
title: "Connectivity disruption for AWS Bahrain (me-south-1)"
author: ["Elastic"]
issued: "2026-03-02"
publisher: "Elastic Cloud (Public) Status"
link: "https://status.elastic.co/incidents/hw9jszl5379g"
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

# Connectivity disruption for AWS Bahrain (me-south-1)

**Provenance.** Elastic's original incident thread, March 2–September 21, read in helper-extracted page text; found through outage indexes and checked at the original.

**Who is behind it.** AWS customer and managed-search provider with direct visibility of its deployments. Physical-cause and AWS repair-timeline statements depend on its supplier. No independent site assessment or customer/data-loss denominator.

## Facts
- March 2, 06:23 UTC reports "connectivity and power issues affecting AWS Bahrain". Original product incident report, with localized-power explanation repeated from AWS; not a precise strike time. ^f1
- April 2, 00:00 UTC says Bahrain was removed from available region selection and "unavailable for the creation of new deployments". Original product policy/availability endpoint. ^f2
- September 21, 15:21 UTC says "Existing deployments remain inaccessible due to the AWS infrastructure disruption" and no AWS recovery timeline was available. Original customer-service observation; inaccessibility alone does not establish permanent physical destruction. ^f3

## Views
- Elastic tells customers to assume Bahrain remains unavailable for the foreseeable future and seek individual recovery help. This is planning guidance, not a quantified restoration forecast. ^v1

## Summary
Elastic's record documents a durable downstream service impact: customers could neither create new Bahrain deployments nor reach existing ones. The first March notice describes connectivity and power, rather than claiming a direct hit on Elastic-owned equipment. The thread identifies a further potential disruption on March 24 at 09:29 UTC and continues updating through September. It should therefore not be treated as an unchanged, single-strike incident with one known outage duration.

The record provides no completed-restoration endpoint. The restriction on new deployments and inaccessible existing deployments are distinct observations. It does not state a tenant-level data-loss total, prove whether any surviving backup could restore an individual deployment elsewhere or identify affected AI weights.

## Key numbers
March 2, 06:23 UTC first notice; April 2, 00:00 UTC region-selection removal notice; September 21, 15:21 UTC continuing inaccessibility (f1–f3).

## Methods and limits
First-party service-status thread, with repeated AWS infrastructure/timeline claims. No forensic storage findings.
