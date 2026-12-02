---
type: source
kind: post
title: "etcd 3.4.3"
author: ["Kingsbury, Kyle"]
issued: "2020-01-30"
publisher: "Jepsen"
link: "https://jepsen.io/analyses/etcd-3.4.3"
license: "Copyright Jepsen, LLC; no reuse license stated"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://jepsen.io/analyses/etcd-3.4.3"
imported-from: "inbox/dot escher 2026-10-15/Jepsen etcd 3.4.3 - Lease Ownership and Downstream Exclusion.md"
---

# etcd 3.4.3

## Provenance

Candidate from dot escher 2026-10-15/Jepsen etcd 3.4.3 - Lease Ownership and Downstream Exclusion.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary article header/funder; §3.2 lock tests and bug table, §4 discussion, §4.1 recommendations and §4.2 limits.

Read text: [primary edition](https://jepsen.io/analyses/etcd-3.4.3). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-2.json).

## Who is behind it

CNCF funded Kingsbury's evaluation; etcd maintainers assisted.

## Facts

- External in-memory collection loses about 18% acknowledged application updates under mutex protection. "~18% of acknowledged updates" (§3.2). As of 2020-01-30. Original study or issuing organization’s own account. Two-second leases, five concurrent clients, process pauses every five seconds; not lost committed etcd transactions. ^f1

- Transaction that checks lock key version isolates a single read-modify-write update inside etcd. "safely isolated read-modify-write operations" (§3.2). As of 2020-01-30. Original study or issuing organization’s own account. Single lock-guarded write; multi-operation atomicity is not guaranteed. ^f2

- Waiting client can lose lease before lock returns, and server failed to recheck it; fix listed as Master. "Master" (§3.2 bug table). As of 2020-01-30. Original study or issuing organization’s own account. Publication-time status only; no check of current etcd releases. ^f3

## Views

- Kyle Kingsbury: Use resource-side fencing or transactional state checks for safety; locks alone are insufficient. Expired-lease and delayed-operation mechanisms plus observed lost updates. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

The Jepsen evaluation finds strong behavior for tested etcd key-value transactions while exposing misuse and a lease-check bug in locking. A remote resource must itself enforce ordering; lock ownership at the coordinator is insufficient. The lost-update demonstration concerns an external collection.

## Key numbers

- External in-memory collection loses about 18% acknowledged application updates under mutex protection. (§3.2).

## Methods and limits

Fault injection and five concurrent clients in collection test; selective coordination workload tests. Experimental tests prove observed bugs, not absence of others. Disk corruption and Byzantine faults untested. CNCF funded work, maintainers assisted.
