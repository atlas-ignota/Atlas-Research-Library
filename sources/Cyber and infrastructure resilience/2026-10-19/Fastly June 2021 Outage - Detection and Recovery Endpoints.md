---
type: "source"
kind: "post"
title: "Summary of June 8 outage"
author: ["Rockwell, Nick"]
issued: "2021-06-08"
publisher: "Fastly"
link: "https://www.fastly.com/blog/summary-of-june-8-outage"
accessed: "2026-10-19"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Summary of June 8 outage

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Fastly June 2021 Outage - Detection and Recovery Endpoints.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: Original HTML article.

**Who is behind it.** Fastly operator's first-party summary; current byline describes Nick Rockwell as EVP Strategy and Operations, which may reflect present site metadata rather than his historical role. Vendor incentive to reassure customers.

## Facts

- Fastly reports 95% of its network operating normally within 49 minutes; this is not completed bug-fix deployment. Exact excerpt: "Within 49 minutes, 95% of our network was operating as normal." (Opening paragraph). As of 2021-06-08 incident/update. Original operator report. ^f1
- The UTC timeline dates the beginning of bug-fix deployment to 17:25. Exact excerpt: "17:25 Bug fix deployment began" (What happened?, UTC timeline). As of 2021-06-08. Original operator timeline. ^f2

## Views

- Fastly commits to examining the testing gap and improving remediation. This incident summary reports recovery endpoints but does not establish completed validation of permanent corrective action. ^v1

## Summary

Fastly attributes the outage to a latent software bug activated by a valid customer configuration change. Its headline network-normalization percentage, timeline service-recovery language and bug-fix rollout are different endpoints. In particular, the short recovery interval does not mean permanent patch deployment finished in that interval. The network percentage has no specified request or customer denominator and should remain labeled accordingly. This is the operator’s own account of a shared-infrastructure incident, with incentives to reassure customers. The import read the original article and timeline without comparing raw logs, the status record or later remediation evidence. It supplies a concrete historical case of failure after a valid configuration change, not an AI-specific failure rate or a general estimate of infrastructure reliability.

## Key numbers

- Fastly reports detection within one minute and95% of its network operating normally within49 minutes; this is not completed bug-fix deployment. (see [[#^f1]]).
- Timeline dates incident mitigation12:35UTC and permanent bug-fix deployment beginning17:25UTC. (see [[#^f2]]).

## Methods and limits

Read entire original article including timeline, short-term actions and conclusion; no status-record comparison, logs or subsequent remediation verification.

## Source and versions

- https://www.fastly.com/blog/summary-of-june-8-outage
