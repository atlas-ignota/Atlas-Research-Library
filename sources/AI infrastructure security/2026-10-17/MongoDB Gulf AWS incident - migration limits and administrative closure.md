---
type: "source"
kind: "webpage"
title: "Impaired Cluster Operations – AWS me-central-1 (United Arab Emirates) and AWS me-south-1 (Bahrain)"
author: ["MongoDB"]
issued: "2026-03-01"
publisher: "MongoDB Cloud Status"
link: "https://status.mongodb.com/incidents/7g5qmxgkc2y4"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Datacentre outages and downstream service restoration"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Impaired Cluster Operations – AWS me-central-1 (United Arab Emirates) and AWS me-south-1 (Bahrain)

**Provenance.** First-party MongoDB Atlas incident thread, March 1–September 3, 2026, read in helper-extracted original status-page text. Found through outage indexes, then checked at MongoDB; indexes are not evidence here.

**Who is behind it.** MongoDB is an affected AWS customer and managed-database provider, reporting customer-service constraints while repeating AWS's infrastructure account. It has direct product visibility but commercial incentives to reassure customers. No independent damage inspection or affected-cluster count.

## Facts
- On April 1, 16:02 UTC, Bahrain workloads were "currently not operational, cannot be modified" and unable to migrate or support backup/restore. The same update says "There are currently no recovery options available for data that is only present in the AWS me-south-1 region." As of that update; original MongoDB product-impact account, not proof of physical destruction of every storage device. ^f1
- The June 3, 15:46 UTC update repeats those Bahrain limits and UAE impairment. It cites AWS's April 30 forecast that recovery would take months; the physical-recovery estimate is repeated AWS evidence, not independent MongoDB measurement. ^f2
- On September 3, 16:47 UTC, MongoDB marked the issue resolved but wrote "the issue actually remains ongoing" and explained the change was to improve status-page experience. Original status-administration statement; it supplies no workload/service restoration endpoint. ^f3

## Views
- MongoDB strongly recommends moving accessible UAE clusters to other regions rather than waiting, and extending backup-snapshot expiration as needed. It makes the destination conditional on latency/data-residency needs; this is remediation guidance, not evidence that Bahrain-only data can be moved. ^v1

## Summary
This customer account adds operational detail missing from generic reports of a cloud outage. Losing access meant more than failed normal requests: Bahrain customers could not modify deployments or perform the normal migration and backup/restore actions required to leave the region. The provider could assist only where the underlying data or recovery route remained accessible. UAE guidance to migrate and extend snapshot retention must therefore be read separately from the explicit Bahrain-only recovery gap.

The thread continued for months and ultimately closed for administrative reasons. Its September resolved label is not a restoration measurement. June remained the latest detailed workload-impact update in this thread; later AWS assessments are a separate source. No database row-loss count, completed restore duration, customer denominator or model-weight claim is reported.

## Key numbers
- April 1, 16:02 UTC: explicit Bahrain operational/migration/backup limits (f1).
- September 3, 16:47 UTC: administrative closure while ongoing (f3).

## Methods and limits
First-party product-status updates; infrastructure damage claims depend on AWS. No complete tenant-level outcomes or permanent data-loss audit.
