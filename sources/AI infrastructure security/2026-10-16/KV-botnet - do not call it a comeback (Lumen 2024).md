---
type: "source"
kind: "post"
title: "KV-botnet: don’t call it a comeback"
author: ["Lumen Black Lotus Labs"]
issued: "2024-02-07"
publisher: "Lumen Technologies"
link: "https://www.lumen.com/blog/en-us/kv-botnet-dont-call-comeback"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Court-authorized remote malware removal","Durability and rebound after botnet takedowns"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# KV-botnet: don’t call it a comeback

**Provenance.** Original external network-telemetry follow-up, found through the DOJ KV announcement and read from a valid fetched article. Earlier URL https://blog.lumen.com/kv-botnet-dont-call-it-a-comeback/ redirects here. Page credits analysis to Danny Adamitis, Steve Rudd and Michael Horka, technical editing Ryan English; publication February 7, 2024.

**Who is behind it.** Carrier security team with backbone telemetry. It shared intelligence and null-routed attacker infrastructure, praises FBI action and markets services. External to FBI testing, but an operational participant rather than an uninterested auditor.

## Facts

- In December 8–11 activity, 3,045 public IPs received exploit-server connections; 630 had payload-server interactions on multiple December days, called 20.69% reinfection in the report (KV cluster activity). Exact action anchor: "interactions with the payload server". Original network observation as of February 7, 2024; no matched proof these were FBI-cleaned then reinfected devices. ^f1
- Lumen reports no new observed KV C2 activation during January and continued null-routing; it calls the main KV cluster "no longer effectively active" (KV cluster activity). Original telemetry and assessment as of February 7, 2024; not endpoint-removal counts. ^f2
- JDY proxy communications fell from roughly 1,500 to 650 by mid-January after a roughly fifteen-day pause, but that secondary cluster "still remains operational" (JDY section/conclusion). Original telemetry/assessment as of February 7, 2024; broader/different population from US warrant targets. ^f3

## Views

- Lumen attributes disruption to the combined FBI action and persistent carrier null-routing. It infers attacker efforts to recover infrastructure; confidence is not quantified. ^v1

## Summary

Lumen provides valuable evidence outside the government's own laboratory and announcements. It observed attacker exploitation and infrastructure changes around the operation and continued to block replacement servers. The main KV activity cluster appeared inert by its January observation endpoint; a secondary cluster retained activity at lower observed scale.

These are network-outcome observations rather than a filesystem or service audit on the target routers. The report's 20.69% reinfection calculation uses repeated payload-server interactions; there is no public mapping to devices positively cleaned by the FBI. It cannot be used as the government's failure rate. Likewise, the approximately 1,500-to-650 JDY decline is neither a confirmed-clean numerator nor the correct denominator for the US deletion targets.

The work shows active recovery efforts and continuing provider labor around an authorized intervention. It does not isolate how much of the traffic change came from malware deletion, carrier filtering, adversary movement or loss of observation. That makes it evidence of the need for sustained monitoring and partner action, with bounded support for the durability of disruption. It supplies no independent assurance that every legitimate VPN, file or routing service on each cleaned host was preserved.

## Key numbers

- 3,045 contacted IPs; 630 repeated payload interactions, 20.69% under authors' method (^f1).
- Roughly 1,500→650 JDY communicating bots and fifteen-day pause (^f3).
- No confirmed-clean matched cohort or collateral-error rate.

## Methods and limits

Carrier telemetry and external device classification, with causal inferences from timing. Numbers used here appear in prose, not reconstructed from chart geometry. Cluster, time-window and IP/host distinctions are essential.
