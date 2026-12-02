---
type: "source"
kind: "webpage"
title: "Secretary Duffy Announces Completion of Another Major Milestone for Operations at Newark Liberty Airport"
author: ["Federal Aviation Administration"]
issued: "2025-07-03"
publisher: "Federal Aviation Administration"
link: "https://www.faa.gov/newsroom/secretary-duffy-announces-completion-another-major-milestone-operations-newark-liberty"
accessed: "2026-10-19"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Air traffic service outages and contingency readiness"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Secretary Duffy Announces Completion of Another Major Milestone for Operations at Newark Liberty Airport

**Provenance.** Official FAA completion announcement, found from the Newark incident archive and read in full. It documents actual fiber-network transition separately from planned local radar-processing changes.

**Who is behind it.** Operator/administration announcement quoting Transportation Secretary Sean Duffy and acting FAA administrator Chris Rocheleau. It strongly promotes the administration and assigns blame to its predecessor. Treat implementation dates as agency claims; assertions that the new network guarantees resilience are not independently demonstrated here.

## Facts

- The transition took place the morning of **3 July 2025**: "the FAA successfully transitioned to a brand-new fiber optic communications network between New York and the Philadelphia Terminal Radar Approach Control (TRACON)" (What we did). As of 3 July 2025; original agency completion claim. ^f1
- The new design used diverse paths: "new fiber optic connections on two separate communications paths" (What we did). As of 3 July; original operator architecture statement, without route maps, proof of independent common-risk exposure or test results. ^f2
- Laying and commissioning are separate: "The fiber was successfully laid in June, and testing of the network was conducted over the last month" (main body). As of 3 July 2025; original agency schedule account; fiber installation alone is not the service-transition date. ^f3
- Temporary redundancy was actually deployed: "The FAA deployed a temporary satellite system to the Philadelphia TRACON to provide redundancy while the agency was building out the upgraded network" (Additional Background). It remained in place at publication. As of 3 July 2025; original operator statement, with no deployment day, measured failover duration or throughput. ^f4
- A local STARS hub remained prospective: "The FAA aims to complete this work by the end of this summer" (Additional Background). Its purpose was to remove dependence on New York's data feed. As of 3 July 2025; implementation target, not commissioning evidence. A September 25 release still describes the work as establishing a hub; neither establishes an actual completion date. ^f5
- Capacity restrictions were still in force: "34 each per hour through October 25, 2025" for Newark arrival/departure rates, with 28 each during specified later weekend runway work (Related). As of 3 July; original FAA statement, not a return to unrestricted capacity when fiber service started. ^f6

## Views

- FAA says the two paths will let equipment continue if one path is disrupted (What we did); Rocheleau expects fewer cancellations and delays. These are agency/supplier-design and outcome expectations, not a measured improvement estimate or proof all common-mode failures were eliminated. ^v1

## Summary

This release supplies an actual implementation endpoint missing from the earlier remediation plans. Fiber had been laid in June and tested before the July 3 service transition. The FAA describes two communications paths and a temporary satellite system that remained available. The record is consequently stronger evidence of implemented redundancy than the May announcement of workstreams.

It also describes unfinished work: a local STARS hub was still targeted for the end of summer, while controller training continued and arrival/departure caps remained in place. The network transition is therefore a technical change, not an unrestricted-capacity restoration date. The page does not publish resilience test results or demonstrate that the two paths have no shared physical dependencies.

## Key numbers

- June 2025 installation/testing; morning of 3 July service transition.
- Two fiber communication paths; temporary satellite redundancy retained.
- 34 arrivals and 34 departures/hour still limited at publication.

## Methods and limits

Public operator release with promotional language. A separately read DOT follow-up dated 11 August 2026 says 90% of Newark copper wiring had been replaced and mentions a software patch; it unveils surface-movement radar, which is a different function from the local STARS hub. Neither release obtained here proves that hub's accepted commissioning date. See log for the August release link and reading disposition.
