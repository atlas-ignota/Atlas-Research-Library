---
type: "source"
kind: "webpage"
title: "AWS Health Dashboard: UAE and Bahrain Region Availability, March–September 2026"
author: ["Amazon Web Services"]
issued: "2026-03-01"
publisher: "Amazon Web Services"
link: "https://health.aws.amazon.com/health/status"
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

# AWS Health Dashboard: UAE and Bahrain Region Availability, March–September 2026

**Provenance.** AWS's own evolving public incident record, found from contemporary strike reports and read in the dashboard's [underlying JSON](https://status.aws.amazon.com/data.json), accessed October 17. The ordinary dashboard fetch returned a JavaScript shell. The data endpoint supplied 24 UAE and 14 Bahrain updates, with epoch timestamps and event identifiers. This note covers both regional threads as one dashboard work; later updates are versions of that continuing record. No separate Gulf post-event summary was found in AWS's public [PES index](https://aws.amazon.com/premiumsupport/technology/pes/).

**Who is behind it.** AWS operates the damaged infrastructure and reports its own recovery. It has first-party operational access and commercial/reputational incentives. The record supplies no independent damage survey, customer denominator or equipment inventory. Its attribution is to drone strikes during the conflict; it does not identify a perpetrator in the quoted joint update.

## Facts
- **Initial UAE strike:** the March 1, 17:41:11 UTC update reports "At around 4:30 AM PST" that mec1-az2 was hit by objects, "creating sparks and fire". This is approximately March 1, 12:30 UTC, using the stated PST offset. Original AWS account; neither all sites nor the later Bahrain strike is timed by this sentence. ^f1
- **Emergency power loss:** the same update says "The fire department shut off power to the facility and generators". Separately, the March 2, 10:53:20 UTC update dates mec1-az2 power-off to "approximately 4:00 AM PST on Sunday, March 1" (12:00 UTC). Preserve this half-hour inconsistency with f1; do not infer a precise causal sequence from the two approximate times. Original AWS statements. ^f2
- **Zone/service escalation:** March 2, 06:46:00 UTC reports mec1-az3 impairment in addition to az2. At 10:53:20 UTC AWS says "As the second AZ became impaired, S3 error rates increased" and reports high ingest/egress failure rates. Original provider record; S3/API availability is separate from powered-off compute or proven storage loss. ^f3
- **Physical damage confirmation:** March 3, 00:19:48 UTC (March 2, 16:19:48 PST) says "two of our facilities were directly struck" in the UAE; Bahrain suffered a nearby drone strike. The update records "structural damage", disrupted power and "additional water damage" from some fire-suppression activities. Original AWS account; damage quantities, individual server survival and exact Bahrain strike time are absent. ^f4
- **Cooling and repair:** March 2, 14:22:03 UTC says recovery requires "repair of facilities, cooling and power systems". This describes recovery dependencies, not a separately timed measurement that every cooling system failed. Original AWS account. ^f5
- **Bahrain early outage:** first investigation was March 2, 05:56:27 UTC. At 10:41 UTC AWS says "Power has not yet been restored to the affected Availability Zone" (mes1-az2), while some services had shifted traffic and recovered operations. Original record; partial API recovery is not restoration of the affected EC2 instances/EBS volumes. ^f6
- **Months-long endpoints:** April 30, 07:07:11 UTC calls Bahrain "currently unavailable"; the 07:25:54 UTC UAE update says "unable to reliably support customer applications", while some workloads still function. Each forecasts recovery over several months. Original provider updates; neither is a restoration date. ^f7
- **UAE unrecoverable access:** September 15, 10:27:10 UTC says "unable to restore access to the resources and data hosted exclusively in the mec1-az2 Availability Zone". Recovery of other zonal/regional resources continues. Original AWS assessment; exclusive-location qualifier matters. No byte count or forensic proof of every medium's physical destruction. ^f8
- **Bahrain unrecoverable access:** September 15, 10:22:28 UTC says "unable to restore access to the resources and data hosted exclusively in this Region". Damage spanned multiple zones and exceeded regional/multi-AZ service design. The update says the first zone was damaged in March and disruption of a second zone made the region unavailable in April. Original AWS assessment; the March nearby strike alone must not be assigned all later regional loss. ^f9

## Views
- AWS recommends external-region backups/migration in its March 3 joint update and says software mitigations can restore some service access before physical repairs finish. This is provider incident guidance, not evidence that every workload could migrate. ^v1
- September updates say most customers re-established operations elsewhere, using backups or accessible copies. AWS gives no sample or success denominator; successful customer recovery does not imply recovery of the original affected resources. ^v2

## Summary
The record tracks an incident that grew from a localized UAE power/connectivity report into damage across two UAE zones and one Bahrain zone, followed by later additional Bahrain disruption. Fire suppression and emergency power isolation contributed to service failure alongside direct physical damage. The surviving UAE zone did not guarantee regional service availability because regional services and control-plane APIs depended on impaired infrastructure. AWS pursued software changes, traffic rerouting and customer evacuation alongside physical repair.

Early messages estimated hours or a day; April updates described months. September assessments establish a stronger endpoint than the early outage reports: AWS could not restore access to resources/data held only in one UAE zone or, in Bahrain, only within the region. They do not quantify destroyed devices, lost bytes, training jobs, GPU capacity or model-weight copies, and provide no evidence of looting or weight exfiltration. Cross-region backups and migration supported continuity for many customers, but those copies are distinct from recovery of the damaged original resources.

No complete regional restoration is documented in the captured threads. Bahrain's September message promises another update in early 2027; the UAE message discusses replacing infrastructure and further updates in coming months. Private Personal Health Dashboard communications are not included.

## Key numbers
- Two directly struck UAE facilities; one nearby-strike-affected Bahrain facility in the March joint update (f4).
- UAE: two of three zones significantly impaired at that update; az1 operating with some dependent-service effects.
- September loss boundary: exclusively az2 in UAE versus exclusively regional data/resources in Bahrain (f8–f9).

## Methods and limits
- Selected operational claims and full evolving public threads; timestamps converted from JSON epochs to UTC. The early approximate PST times conflict (f1–f2). No inference of a precise Bahrain strike time.
- Outage, backup-based customer recovery, unrecoverable provider access and physical destruction are different findings. No independent damage assessment or complete post-event root-cause report was located.
