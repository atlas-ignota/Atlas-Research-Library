---
type: source
kind: report
title: "Summary of the Amazon S3 Service Disruption in the Northern Virginia (US-EAST-1) Region"
author: ["Amazon Web Services"]
publisher: "Amazon Web Services"
link: "https://aws.amazon.com/message/41926/"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Summary of the Amazon S3 Service Disruption in the Northern Virginia (US-EAST-1) Region

**Provenance.** Original AWS operational account, found through the question and primary-site search. Full substantive report read. It dates the incident February 28, 2017 but shows no verified publication date; issued is omitted.

**Who is behind it.** AWS operated the affected service and had access to internal telemetry and tooling. First-party postmortem with reputational and commercial interests; no raw logs or independent investigation supplied.

## Facts

- At 9:37 AM PST on February 28, 2017, an “authorized S3 team member using an established playbook” issued a capacity-removal command. An incorrect input removed more servers than intended and affected index and placement subsystems (opening paragraph). Original operator account; historical event, read October 17, 2026. The report does not identify the human approval procedure. ^f1
- Partial GET/LIST/DELETE service returned by “12:26PM PST” (recovery paragraph). Original account for February 28, 2017; this is a partial-capacity endpoint. ^f2
- Those APIs were normal by “1:18PM PST” (recovery paragraph). Original account for February 28, 2017; placement and PUT recovery were still distinct. ^f3
- Placement finished recovery at “1:54PM PST” and AWS then described S3 as operating normally (recovery paragraph). Original account for February 28, 2017; dependent services had backlogs and recovered later. ^f4
- AWS changed the tool to remove capacity more slowly and preserve the “minimum required capacity level” (remediation paragraph). Original post-incident change claim; implementation effectiveness and long-term recurrence were not tested here. ^f5

## Views

- AWS attributes the initiating error’s scale to an operational tool permitting too much capacity removal too quickly, and slower-than-expected recovery to growth and the infrequency of complete subsystem restarts. It advocates stronger tool checks and smaller failure cells (recovery and remediation paragraphs). These are the operator’s causal assessment and remediation rationale. ^v1

## Summary

The S3 team was investigating a billing-system slowdown when an authorized operator’s maintenance command removed excessive capacity. The affected servers also supported regional object-index and placement functions, forcing restarts of systems used by S3 APIs. Restoring index capacity and restoring placement capacity were separate stages; normal operation of dependent AWS services came later because some had accumulated backlogs.

AWS says the operational tool was modified to slow removal and prevent crossing minimum subsystem capacity. It also reprioritized partitioning work and audited other operational tools. The account illustrates the difference between permission to invoke an operation and a guardrail limiting how broadly that operation can act. It does not say that a second human was required, absent, bypassed or overruled. No data-loss finding or breakglass-use series is reported. It should therefore be indexed as an authorized-command outage with inadequate scope protection, without converting it into an observed failure rate for dual control.

## Key numbers

- February 28, 2017: 09:37 PST initiating command; 12:26 partial index APIs; 13:18 those APIs normal; 13:54 placement/S3 normal (^f1–^f4). These are separate endpoints, not one restoration time for every dependent service.

## Methods and limits

Retrospective provider narrative; no command transcript, approval record, exception logs, recurrence assessment or independent verification. Incident date is not substituted for publication date.
