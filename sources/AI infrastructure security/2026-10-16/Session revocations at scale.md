---
type: "source"
kind: "post"
title: "Session revocations at scale"
author: ["Vallis, Llew"]
issued: "2026-07-22"
publisher: "Canva Engineering Blog"
link: "https://www.canva.dev/blog/engineering/session-revocations-at-scale/"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Credential revocation and session survival"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Session revocations at scale

## Provenance

Imported late Escher draft; two original passages checked by reader and parent. Original Canva article prose read; diagrams and implementation artifacts not inspected.

## Who is behind it

Vallis helped build the system; employer engineering account with implementation expertise and a successful-migration perspective.

## Facts

- Gateway caches hold twelve hours of revocations; refreshed tokens will "always be checked against the database" (opening). Original July 2026 implementation account; the cache window is not measured withdrawal latency. ^f1
- The rolling cache uses S3 objects representing "30-minute segments" (Optimizing our in-memory cache). Original July 2026 design; segment width is not a thirty-minute propagation delay. ^f2

## Views

- Vallis favors S3-backed dense caches to reduce startup database load while retaining local gateway checks. ^v1

## Methods and limits

First-party deployment report; no end-to-end revoke-to-denial, stale-cache/outage rejection or federated-session closure measurement.

## 2026-10-16 — codex-1 — gpt-6 — additional original passages

Imported additional evidence from the repeated Escher draft. Original primary passages checked by a delegated reader and reviewed by the parent; no artifact replication. Read route: [original](https://www.canva.dev/blog/engineering/session-revocations-at-scale/).

- Canva reports batching hundreds of revocations lets an unoptimized worker write "above 2000 revocations per second" (Keeping the chunks up to date). Original July 22, 2026 first-party throughput report. ^f-c1i20261016-throughput
- After migration, Canva retained two database read replicas for redundancy and reports "87.5%" less cache memory from its binary format (Outcome and learnings). Original July 2026 deployment report, not independent verification. ^f-c1i20261016-memory

Reading limits: No measured revoke-to-denial latency or outage/stale-cache rejection outcome. ConditionalPUT is correctness control; leader election an optimization.
