---
type: "source"
kind: "webpage"
title: "Yandex Cloud Platform Component Status: October 2026 incidents 2092 and 2136"
author: ["Yandex Cloud"]
publisher: "Yandex Cloud"
link: "https://status.yandex.cloud/en/incidents/2136"
accessed: "2026-10-19"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Datacentre outages and downstream service restoration"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Yandex Cloud Platform Component Status: October 2026 incidents 2092 and 2136

**Provenance.** Primary operator status record. Read the complete 13 updates for incident [2092](https://status.yandex.cloud/en/incidents/2092) and 15 for [2136](https://status.yandex.cloud/en/incidents/2136), from window.__DATA__.appData.incidents.items in helper-fetched HTML; ordinary text extraction returned only a title. Checked the Russian version too. Continuing incidents and language versions are kept in this single note. Retrieved October 19; latest update in both languages is October 16. Quotes below are the source's English text, not translations. The initial research pass deferred full reproduction; see the dated full-text pass below.

**Who is behind it.** Yandex reports its own infrastructure and recovery, with first-party access and a commercial interest. No independent customer denominator, damage survey or data inventory accompanies it. Comments can be edited: createdAt is not proof the currently displayed wording existed then.

## Facts

- **Power impairment:** incident 2092 starts October 7, 22:31:24.876 UTC, or October 8, 01:31:24.876 MSK. Its initial comment reports "Power outages" in ru-central1-b (comment 2786; created 22:31:55.295 UTC, edited October 8, 01:52:50.518 UTC). Original provider account, as retrieved October 19; this is an incident onset, not an independently measured impact time. ^f1
- **First reported load shift:** October 8, 05:26:16.428 UTC says work to move load to other zones was complete, where services were "operating normally" (2809; edited 05:26:28.153 UTC). The failed zone remained unavailable and new-resource creation restricted. Original provider statement. Calculated lag from f1 to posting: 6 h 54 min 51.552 s; this bounds a provider announcement, not every customer's recovery. ^f2
- **Physical cause:** October 8, 12:19:19.606 UTC identifies fire following the Sasovo UAV attack and says the site was "completely shut down" (2823; edited 12:19:20.629 UTC). Original operator attribution; no separate cooling-failure time, server-destruction count or storage-loss assessment. ^f3
- **Recovery controls:** October 9, 12:42:17.292 UTC says regional Kubernetes "management components" could be transferred and fault-tolerant database hosts removed from the failed zone (2837; edited 12:42:20.351 UTC). Original provider record; permitted operations differ from completed application recovery. ^f4
- **Capacity constraints:** October 10, 06:00:09.141 UTC announces "manual management" of quotas (2842; edited 06:00:09.713 UTC). Original provider policy; available recovery capacity was not unlimited. ^f5
- **Continued zonal outage:** the October 10, 17:13:52.935 UTC update says ru-central1-b "remains unavailable" (2846; edited 17:13:53.259 UTC). Original provider statement, distinct from f2's load-shift announcement. ^f6
- **Vladimir escalation:** incident 2136 starts October 11, 01:00 UTC (04:00 MSK). Comment 2880 confirms infrastructure damage and full Vladimir site suspension; it calls the surviving configuration "unstable" (created 03:08:12.761 UTC, edited 09:26:19.849 UTC). Original operator statement, as retrieved October 19. Exact strike time and affected media are not established. ^f7
- **Partial failover:** the update describing status at 06:10 MSK says "most HA database clusters" had switched over; some were read-only or unavailable; compute was partial and S3 reads available with write problems (2882; created 03:11:31.784 UTC, edited 10:51:52.897 UTC). Original provider claim. The claimed status point is 2 h 10 min after the incident start; the edited record cannot independently verify that clock. ^f8
- **Later service state:** comment 2885 reports S3 reads and writes available with possible slowness, while compute and AI/security remained partial and some Kubernetes clusters problematic (created October 11, 08:14:23.667 UTC; edited 12:15:38.741 UTC). Its short anchor is "possible slowdown". Original provider account; preserve both timestamps instead of dating full recovery to the first one. ^f9
- **Still limited:** the latest comment says "limited mode" (2897; October 16, 17:19:01.260 UTC, edited 17:21:11.954 UTC). At October 19 retrieval 2136 remained open, with endDate null. Incident 2092 was labelled resolved with endDate null despite its last update saying the zone was unavailable. These are original administrative fields, not restoration evidence. ^f10

## Views

- After Vladimir, Yandex repeatedly recommends external recovery platforms; it also suspends extra quotas and warns of unstable support and delayed status information. This is emergency guidance, not proof customers migrated. Earlier 2092 named Selectel, K2Cloud and VK Cloud as migration partners. ^v1

## Summary

The operator record distinguishes initial load redistribution from prolonged zonal unavailability, then documents a further site loss and degraded regional services. Surviving copies and database failovers preserved some access, while control operations, write availability, replacement capacity and support remained constrained. It provides no evidence that all affected customer states recovered, or that any particular model-weight copy was destroyed.

## Key numbers

- Two continuing incidents; 13 and 15 updates read respectively. Current service associations are 84 and 82, respectively; these are incident-linked product entries, not independent counts of simultaneously failed products or customers.
- The calculated 6 h 54 min announcement interval and claimed 2 h 10 min status interval have different evidential bases (f2, f8).

## Methods and limits

Read the actual provider JSON, not a news summary. Updates sometimes changed hours or days after creation: the initial 2136 comment was created October 11 but edited October 12 to discuss that later day's situation. Neither a resolved badge nor a current service count certifies historical availability. No public final postmortem or matched customer telemetry was present in these threads.
