---
type: "source"
kind: "report"
title: "Multiple Services | UK South (London) | CN-764094"
author: ["Oracle Cloud Infrastructure"]
issued: "2022-07-19"
publisher: "Oracle"
link: "https://ocistatus.oraclecloud.com/#/incidents/ocid1.oraclecloudincident.oc1.phx.amaaaaaavwew44aa7zoskanlspjh4ll6wxhwxrbkbed4d4cnupxexzqzvlyq"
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

# Multiple Services | UK South (London) | CN-764094

**Provenance.** Original OCI operational-status incident and all nine updates read through Oracle’s public JSON API. The ordinary frontend is JavaScript-only; its public configuration/app bundle revealed the API route. First post July 19, final resolved post July 20, 2022. This recovers the operator record rather than relying on a news quotation.

**Who is behind it.** Oracle Cloud Infrastructure, reporting its own failure and recovery. Direct operational source, with reputational incentives and no independent engineering audit. Root-cause detail is brief.

## Facts

- The resolved post attributes the failure to “two cooler units in the data center” operating “above their design limits” (July 20, 2022 11:03:23.174Z, rootCause). As of the final update; original operator assessment after unseasonably high temperatures. Accidental failure, not a reported attack. ^f1
- Rising temperature caused “a subset of Compute infrastructure to go into protective shut down” (same rootCause field). As of July 20; original operator account of service interruption. ^f2
- The first post says infrastructure was “powered down to prevent uncontrolled hardware failures” (July 19 15:41:59.680Z). A later post says “prevent additional hardware failures” (16:38:04.387Z). As of those preliminary updates; original wording. Failed cooling equipment is established, but no destroyed-server inventory, damage amount or permanent customer-data loss is supplied. ^f3
- Cooling was back before final recovery: “All impacted cooling infrastructure” had been restored (July 20 00:20:01.702Z), while that post still reported Compute-hypervisor issues. At 03:57:44.507Z, VMs had been “manually brought online by service engineers”, but some Integration Cloud resources remained affected. As of each update; original staged recovery. ^f4
- The final post says “all services and their associated resources have been restored” (July 20 11:03:23.174Z). It records incidentStartTime “2022-07-19T13:10:00.000Z” and incidentEndTime “2022-07-20T11:00:00.000Z”: 21h50 calculated from the source fields. The 11:03 posting time is not the incident endpoint. ^f5

## Views

- Oracle describes protective shutdown as intended to limit long-term customer impact (initial posts). It supplies no quantified comparison with leaving systems powered and no independent verification of physical losses. ^v1

## Summary

Oracle’s London record describes cooler failures during exceptional heat, protective compute shutdown and a recovery sequence that outlasted the cooling repairs. Two units exceeded design operating limits. Early notices described shutting down infrastructure to avoid uncontrolled or additional hardware failures; the final root-cause field says part of Compute entered protective shutdown. These statements warrant preserving uncertainty about hardware effects rather than claiming either a fleet of destroyed servers or a verified absence of all damage.

All cooling infrastructure was reported operational at 00:20 UTC on July 20. Individual services and Compute hypervisors still needed work; a later update documented manual VM recovery and residual Integration impact. The final resolved post closed an incident window from July 19 13:10 to July 20 11:00 UTC. Thus mechanical cooling restoration, VM restart, residual service recovery and posting time are four separate endpoints.

## Key numbers

- Two failed cooler units (final rootCause).
- Recorded incident window 21h50, calculated from final UTC start/end fields.
- Nine public updates, July 19–20, retained in the full text.

## Methods and limits

- Original status API, not a retrospective independent investigation. Some early claims were refined by later posts.
- No fine-grained per-customer duration, destroyed-equipment inventory or detailed thermal/mechanical root-cause report.
