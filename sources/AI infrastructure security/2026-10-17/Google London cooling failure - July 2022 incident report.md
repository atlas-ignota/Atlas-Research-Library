---
type: "source"
kind: "report"
title: "Multiple Cloud products experiencing elevated error rates, latencies or service unavailability in europe-west2"
author: ["Google Cloud"]
issued: "2022-07-29"
publisher: "Google Cloud Service Health"
link: "https://status.cloud.google.com/incidents/fmEL9i2fArADKawkZAa2"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Datacentre outages and downstream service restoration"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Multiple Cloud products experiencing elevated error rates, latencies or service unavailability in europe-west2

**Provenance.** Operator’s final July 29 incident report for July 19–20, 2022, found through the London cooling-outage lead. Read final summary, root cause, prevention and service details; earlier updates are versions of the same incident record, not independent corroboration.

**Who is behind it.** Google Cloud investigating its own infrastructure and response. Direct operational visibility but reputational incentives; no independent engineering audit or detailed cooler-component failure analysis is published in this report.

## Facts

- Google attributes the failure to “a simultaneous failure of multiple, redundant cooling systems combined with the extraordinarily high outside temperatures” (Root Cause). As of the July 29, 2022 report; operator’s original investigation. The incident began July 19 at 06:33 US/Pacific (Summary). This was an accidental failure, not a reported attack. ^f1
- “We powered down this part of the zone to prevent an even longer outage or damage to machines” (Root Cause). As of July 2022; original operator action. The report establishes shutdown/service interruption, not a destroyed-server count. ^f2
- Cooling repair completed July 19 at 14:13 US/Pacific: “The cooling system was repaired at 14:13 US/Pacific” (Cooling System Impact Duration). The stated 4h08 interval starts at the 10:05 shutdown, not the 06:33 first alert. As of July 2022; original timeline. ^f3
- Google says “Cloud services were restored to operation by Wednesday, 20 July 2022 at 04:28 US/Pacific” (Cloud Service Restoration Duration), 18h23 after shutdown. Long Tail Duration reports full mitigation July 20 at 21:20, 35h15 after shutdown. As of the final report; these summary endpoints conflict with some later detailed per-service timestamps, flagged below. ^f4
- Google “inadvertently modified traffic routing for internal services to avoid all three zones” (Regional Impact), corrected July 19 at 12:35 US/Pacific. As of July 2022; original investigation. This response error contributed regional impact beyond the failed building. ^f5
- The report says 42% of regional preemptible VMs were terminated at 08:06, and the building shutdown terminated “approximately 35% of the VMs in the europe-west2-a zone” at 10:07 (Google Compute Engine). As of July 2022; original operator measurements with different denominators. ^f6

## Views

- Google committed to re-testing failover automation, reducing thermal loads without full shutdown, improving recovery procedures/tooling and auditing cooling equipment globally (Remediation and Prevention). These are announced actions, not evidence of completed remediation or effectiveness. ^v1

## Summary

The incident combined a physical cooling failure during extreme heat, deliberate protective shutdown, and service/control-plane recovery problems. Multiple redundant cooling systems could not maintain safe temperatures in a building hosting part of europe-west2-a. Workload reductions preceded a building shutdown; a routing error also temporarily excluded healthy zones, increasing regional impact. Cooling was repaired before application and VM recovery finished.

Google’s headline restoration intervals measure different endpoints from the first service impact. Its 4h08 cooling-impact duration is shutdown-to-repair; 18h23 reaches broad cloud-service restoration; 35h15 reaches the summary’s long-tail endpoint. Detailed product sections sometimes extend into July 21 and contain arithmetic/date discrepancies. The report should therefore support a staged chronology rather than one universal downtime number.

This is strong direct evidence that a cooling problem can interrupt substantial cloud computing without touching server software. It does not demonstrate an attacker, describe destruction of customer servers, or establish that a software control vulnerability caused the mechanical failures. Protective shutdown was explicitly intended to avoid damage.

## Key numbers

- Shutdown July 19 10:05 → cooling repaired 14:13: 4h08 (Cooling System Impact Duration).
- Shutdown → broad restoration July 20 04:28: 18h23; summary long tail → July 20 21:20: 35h15.
- 42% of region’s preemptible VMs; approximately 35% of zone-a VMs in the shut building (Compute Engine).

## Methods and limits

- Final operator retrospective, preserving versions on one status page; no independent replication.
- GCE details give manual reconciliation July 21 02:32 and deletion-request resolution 15:50, beyond summary closure. Its standalone mitigation timestamp also conflicts with the majority-VM restoration date. Dataproc queued operations extend to July 21 16:45.
- Some detailed durations do not match endpoints (for example Datastore’s approximate 12:30–19:30 versus stated 9h25). Do not repair these silently or treat the summary closure as a universal endpoint.
