---
type: source
kind: post
title: "Automated remediation: Benefits and customization for security operations"
author: ["Silberman, Peter"]
issued: 2024-02-08
publisher: "Expel"
link: "https://expel.com/blog/automated-remediation-benefits-and-customization/"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Revoking and stopping AI agent workloads","Rogue AI incident response planning","Autonomous replication and persistence of AI agents","Cyber intrusion discovery and response-time measurements"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Automated remediation: Benefits and customization for security operations

**Provenance.** Read primary product post with a parallel reader. Page updated 2026-10-06; the aggregate evidence explicitly concerns Q2 2022. Linked quarterly-report landing page was read, download not obtained. Full text: Automated remediation - Benefits and customization for security operations - Full text.

**Who is behind it.** Expel's managed detection/response service; product advocacy and favorable case selection. Observes its own operational action completion, rather than independently testing agent containment.

## Facts

- Median nonautomated remediation-action completion was "two hours", versus "15 minutes" automated (Cost savings through automated remediation). As of Q2 2022; repeats Expel's linked Quarterly Threat Report; 3,378 manual actions, not an automated sample count. ^f1
- One incident took "5.5 minutes" "from the alert hitting the queue to containing the host and stopping the ransomware." (Raspberry Robin/Evil Corp incident). Date unresolved beyond relative June wording; original service-case account, not fleet-wide eradication. ^f2

## Views

- Silberman recommends customer-specific response authorization, including choices over which accounts/hosts may be disabled (Customer control is essential). Product recommendation grounded in operational constraints. ^v1

## Summary

The post reports a shorter median action-completion interval with automation and one alert-to-host-containment example. It also states that roughly 30% of incidents require multiple remediation actions. It gives no common initial-compromise timestamp or verified descendant-removal interval.

**Library interpretation.** These results prevent using days-long discovery medians to conclude that every defender action takes days. After an actionable alert reaches a staffed service with integration and authority, a bounded action may finish within minutes. That is relevant to replication sequences measured over tens of minutes, but it is only one part of the response.

The comparison needs matching starting points. A laboratory chain can begin with prepared compute and accessible artifacts; the service's timer can begin after detection. Subtracting one duration from the other would hide the preparation and warning conditions. An effective exercise should instead start both clocks at the same controlled event and observe every intermediate milestone.

The action unit also matters. Isolating one endpoint, removing a malicious message and disabling a user differ in scope. Several such actions may be required, and their completion need not imply that an unknown copy has stopped. Use the operational figures to set plausible prepared-response comparators, then measure whether those actions cover all authorities and resources the evaluated agent actually acquired.

## Key numbers

- Q2 2022: 3,378 manual actions; ~30% of incidents had multiple actions.
- Median action completion: 120 versus 15 minutes.
- Single case: 5.5 minutes alert queue to host containment.

## Methods and limits

Vendor self-report; dated aggregate and one selected case. Automated sample size, tails and independent audit unavailable. Response endpoint is narrower than provider-wide or autonomous-population eradication.
