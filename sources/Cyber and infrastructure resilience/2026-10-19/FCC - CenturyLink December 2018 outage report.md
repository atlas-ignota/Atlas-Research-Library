---
type: source
kind: report
title: "December 27, 2018 CenturyLink Network Outage Report"
author: ["Federal Communications Commission"]
issued: 2019-08-19
publisher: "Federal Communications Commission"
link: "https://docs.fcc.gov/public/attachments/DOC-359134A1.pdf"
report-number: "DOC-359134A1"
accessed: 2026-10-19
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["911 outages, provider reliability duties and enforcement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# December 27, 2018 CenturyLink Network Outage Report

**Provenance.** Original FCC PSHSB investigation, dated August 19, 2019 on its cover. Found through transport-network outage searches; read introduction, architecture/root cause, recovery, selected 911 impact narratives, remediation and next steps. Related enforcement: [[FCC - CenturyLink December 2018 outage settlement 2020]].

**Who is behind it.** Federal regulator using NORS reports and discussions with providers, vendor Infinera and public-safety entities. Counts are provider estimates. Some source NORS data are confidential; this is the public report. Failure-generation mechanics were still unresolved, and remediation reporting is not independent replication.

## Facts

- The transport outage lasted "almost 37 hours" (§1, p.3). Around 22 million customers in 39 states were affected, including approximately 17 million in 29 states lacking reliable 911 access (§1). Original FCC operator-based account of December 27–28, 2018; exposure is distinct from calls that actually failed. ^f1
- At least "886 calls to 911 were not delivered" (§1, p.3), with n.1 attributing 11 to CenturyLink, 75 to West Safety Services and approximately 800 to General Dynamics Information Technology. Original regulator aggregation of provider reports; the total combines an approximate component and is not a unique-emergency count. ^f2
- A Denver switching module generated "four malformed management packets" (§10, p.6). Their broadcast destination, valid header/checksum, absence of expiration and size greater than 64 bytes let them pass filters and circulate indefinitely (§§10–13, p.7). CenturyLink/Infinera "do not know how or why" the packets originated (§10, p.7). Original investigation; unknown trigger is preserved. ^f3
- The enabled proprietary management channel was neither configured nor used by CenturyLink (§9, p.6); repeated forwarding created a "never-ending feedback loop" (§13, p.7). Original FCC mechanism: congestion disrupted internal synchronization and service, not a demonstrated malicious attack. ^f4
- Removing the originating module at "9:02 p.m. on December 27" did not end propagation (§15, p.8). Remote visibility returned at "11:30 a.m. on December 28"; all nodes were restored by "11:36 p.m."; the backbone was judged stable December 29 at "12:01 p.m." (§16, p.8). All times are EST per n.24. Original recovery chronology; node restoration, remote visibility, customer recovery and backbone stability are separate endpoints. ^f5
- Remediation included disabling the channel, updating the vendor manual and monitoring changes (§§38–39, p.14). The vendor had been "unable to replicate the malformed packet creation" (§38). Original August 2019 report of actions and remaining uncertainty; not a demonstrated complete test of recurrence risk. ^f6

## Views

- FCC recommends disabling unused features, filtering for expected traffic, auditing utilization alarms and preparing repair procedures for loss of normal monitoring (§40, p.15). It reasons these practices could have prevented the outage or reduced its effects; no measured counterfactual effect is provided. ^v1

## Summary

This report concerns a long-haul transport failure whose effects crossed several providers and emergency-call networks. Four malformed packets generated at one optical-network node propagated over an enabled management channel, were accepted as valid and were repeatedly rebroadcast. Their traffic consumed processing capacity and prevented the nodes from maintaining internal synchronization. The origin of the packet corruption remained unknown.

The incident demonstrates why removal of the initiating hardware and restoration of service are different endpoints. Removing the module did not remove already circulating packets. Engineers had to suppress acknowledgments, disable the management channel and restore internal synchronization. They also lost normal remote access during congestion and used on-site inspection to trace the problem. The report separately dates recovery of monitoring visibility, restoration of all nodes and later backbone stability; individual customer services could recover later still.

The headline figures are almost 37 hours of transport disruption, approximately 17 million customers without reliable 911 access and at least 886 undelivered 911 calls reported by three providers. Those figures describe different units and populations. The later $500,000 CenturyLink settlement addresses its handling of eleven forwarded Arizona calls, rather than purporting to price all downstream harm. The report's best-practice recommendations and provider-reported remediation should remain distinct from observed verification of improved outage rates.

## Key numbers

- Almost 37 hours; approximately 17 million customers in 29 states with unreliable 911 access (§1).
- At least 886 undelivered calls = 11 CenturyLink + 75 West + approximately 800 General Dynamics (§1,n.1).
- Four malformed packets; filter threshold 64 bytes (§§9–10).

## Methods and limits

Public regulator narrative assembled from provider reports and interviews. No single duration applies to all customer or 911 impairments. The source's flattened impact table is not used to reassign values to rows/columns; narrative findings support the recorded numbers. Investigation could not reproduce packet creation or establish its precise initial cause.
