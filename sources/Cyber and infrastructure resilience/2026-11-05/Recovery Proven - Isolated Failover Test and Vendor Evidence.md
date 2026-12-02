---
type: "source"
kind: "article"
title: "Recovery, proven: a full failover test in 49 minutes"
author:
  - "CoffeeSprout"
issued: "2026-08-07"
publisher: "CoffeeSprout"
link: "https://www.coffeesprout.nl/en/recovery-proven.html"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 3
areas:
  - "Cyber and infrastructure resilience"
topics: ["Incident-response exercises and verified corrective action"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://www.coffeesprout.nl/en/recovery-proven.html"
---

# Recovery, proven: a full failover test in 49 minutes

## Provenance
Complete provider case-study webpage read via helper, dated 7August 2026. Found through dot draft. Underlying runbook/test reports and linked PDF not inspected. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
CoffeeSprout markets its own managed infrastructure/recovery service. Client and external auditor unnamed; raw test evidence unavailable in inspected article. Treat results as vendor-reported, not independently verified.

## Facts
- The vendor reports three different restore checks in one day in response to a client's external audit. Exact excerpt: "three restore tests in a single day" (Opening paragraph).  As of 7August 2026 case study. Original vendor report about its own test; not three repeated full failovers. ^f1
- The vendor reports a 90-second database restore with row-level equality, and a point-in-time marker written 6 seconds after the recovery target absent from the restored database. Exact excerpt: "demonstrably absent" (The tests).  As of 7August 2026 case study. Vendor-reported outcomes; no dataset size or raw validation supplied. ^f2
- The reported full failover restored 7 VMs at another datacenter in 49 minutes on an isolated network, with 9 database clusters healthy and production untouched; stated target RTO4 hours and database RPO≤5 minutes. Exact excerpt: "live environment never touched" (The tests; The result).  As of 7August 2026 case study. Vendor-reported isolated recovery test, not observed live production cutover. ^f3

## Views
- CoffeeSprout: The provider argues backup claims should be proven by restoration and advertises restore testing as part of its service. (How it works; closing sales paragraph). ^v1
