---
type: "source"
kind: "post"
title: "An Update on Last Week's Customer Shutdown Incident"
author: ["Cooks, Barry"]
issued: "2019-06-04"
publisher: "DigitalOcean"
link: "https://www.digitalocean.com/blog/an-update-on-last-weeks-customer-shutdown-incident"
original: "https://www.digitalocean.com/blog/an-update-on-last-weeks-customer-shutdown-incident"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Cloud-provider safeguards and enforcement coverage"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# An Update on Last Week's Customer Shutdown Incident

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-19/An Update on Last Week's Customer Shutdown Incident.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://www.digitalocean.com/blog/an-update-on-last-weeks-customer-shutdown-incident); this is a source reading, without experimental replication.

## Who is behind it

DigitalOcean CTO Barry Cooks reports his company's incident. The operator has relevant internal knowledge and reputational incentives; no independent telemetry or remediation review was examined.

## Facts

- Second automated action locked account and powered down workloads May 30, 2019 at 09:49 UTC; prior unlock omitted a safety exemption flag. Exact excerpt: "Account is locked and powered down" (Timeline of Events, 2019-05-30 09:49 UTC). As of 2019-06-04 report. Original operator postmortem. ^f1
- Social escalation led to restoration of account and powered-on resources May 31, 2019 at 19:21 UTC. Exact excerpt: "account being unlocked/powered back on" (Timeline of Events, 2019-05-31 19:21 UTC). As of 2019-06-04 report. Original operator postmortem. ^f2

## Views

- DigitalOcean acknowledges technology, process and personnel failures; Future Measures describes considered changes, not independent closure. ^v1

## Summary

DigitalOcean’s CTO describes a mining-abuse false positive that locked a legitimate customer’s account and powered down resources. CPU loads, instance-provisioning behavior and account signals drove the action. After an initial unlock, staff omitted the safety flag approving CPU-intensive activity, allowing automation to act again. The second lock and power-down occurred May 30, 2019 at 09:49 UTC; restoration is recorded May 31 at 19:21 UTC. Appeal handling contributed to the duration. The postmortem acknowledges failures in automation, procedures and staff judgment, then lists possible preventative changes. It demonstrates provider stopping authority and false-enforcement costs, but does not measure adversarial containment speed, GPU enforcement or subsequent remediation effectiveness.

## Methods and limits

Complete article body, timeline, key findings, Future Measures; byline CTO/date verified.

Provider account with operational knowledge and reputational incentives. No independent runtime telemetry or current-posture test. June 5 01:20 UTC clarification is an update, not original issue date.

**Full-text handling.** Retained the freely published source under the library reproduction default; no restrictive notice was found in the checked edition.

## Source and versions

- https://www.digitalocean.com/blog/an-update-on-last-weeks-customer-shutdown-incident
