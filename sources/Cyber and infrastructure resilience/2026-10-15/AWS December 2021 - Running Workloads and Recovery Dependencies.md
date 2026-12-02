---
type: "source"
kind: "post"
title: "Summary of the AWS Service Event in the Northern Virginia (US-EAST-1) Region"
author: ["Amazon Web Services"]
issued: "2021-12-10"
publisher: "Amazon Web Services"
link: "https://aws.amazon.com/message/12721/"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Service restoration and backup readiness after infrastructure failures"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
reviewed-url: "https://aws.amazon.com/message/12721/"
---

# Summary of the AWS Service Event in the Northern Virginia (US-EAST-1) Region

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Full summary read; December 7, 2021 incident.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://aws.amazon.com/message/12721/>).

## Who is behind it
AWS’s operator account: operational knowledge with commercial incentives.

## Facts
- Internal-network congestion impaired "real-time monitoring" and deployments, slowing remediation (Issue Summary). As of 2026-10-15 reading; original source account. ^c2i1209-08-f1
- Existing containers kept running; terminated or failed container instances "could not be restarted" while EC2 control-plane APIs were impaired (AWS Service Impact). As of 2026-10-15 reading; original source account. ^c2i1209-08-f2
- Network devices recovered at 14:22 PST, but EventBridge delivery latency remained elevated until 18:40 processing the "backlog of events" (Issue Summary; AWS Service Impact). As of 2026-10-15 reading; original source account. ^c2i1209-08-f3
- Dashboard tooling failed to switch appropriately to its "standby region"; updates were posted by 08:22 PST (Event Communication). As of 2026-10-15 reading; original source account. ^c2i1209-08-f4

## Views
AWS expressed confidence that implemented mitigations would prevent recurrence (Issue Summary). Reported deployment establishes action, not validated prevention. Client fixes and communication-system redesign remained prospective. ^c2i1209-08-v1

## Methods and limits
Regional retrospective without raw telemetry or customer-impact denominators. Running workloads, network restoration, service recovery and backlog clearance are distinct endpoints. Individual interventions’ recovery-time contributions are not independently established. Times are event-day PST, not a global outage duration.

## Summary

AWS's account of the December 7, 2021 regional event documents distinct dependencies for running workloads, replacing failed workloads, observing failures and communicating status. Internal-network congestion simultaneously impaired APIs, monitoring and support functions. Existing container instances continued, while restart and launch paths were affected. Clearing the network problem did not clear every backlog immediately. The source offers operational detail from the provider but lacks raw telemetry and customer-level impact denominators.

## Key numbers

- EventBridge delivery reenabled 14:35 PST; elevated latency until 18:40 (AWS Service Impact).
- Dashboard updates available by 08:22 PST (Event Communication).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at Issue Summary and AWS Service Impact, container-services paragraph. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

