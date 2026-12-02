---
type: source
kind: paper
title: "A Day Late and a Dollar Short: The Case for Research on Cloud Billing Systems"
author: ["Jellinek, Robert","Zhai, Yan","Ristenpart, Thomas","Swift, Michael"]
issued: 2014
publisher: "USENIX Association; HotCloud 14"
link: "https://www.usenix.org/conference/hotcloud14/workshop-program/presentation/jellinek"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Cloud budget controls and spending-stop latency"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# A Day Late and a Dollar Short: The Case for Research on Cloud Billing Systems

**Provenance.** Original university measurement paper; author PDF and USENIX bibliographic page read. PDF page locations verified through the parsed USENIX edition.

**Who is behind it.** University of Wisconsin researchers measuring commercial clouds, without a billing-monitoring product pitch.

## Facts

- EC2 tests used "19 EC2 accounts" with 122 m1.small and 150 t1.micro launches (§2, PDF p.2). As of 2014 publication; original experiment. ^f1
- Mean console visibility lag was "6:23 hours after instance start" versus CSV 7:36 hours (§2, PDF p.2). Original measurement; clocks begin at launch, not task completion. ^f2
- Across 13 GCE tests, mean lag was 2.2 days and the maximum "9.1 days" (§2 Discussion, PDF p.3). Original historical measurement. ^f3

## Views

- Authors argue that unpredictable/incomplete updates undermine programmatic billing-based decisions (§2). ^v1

## Summary

Controlled instance launches and repeated billing observations expose differing latencies between a provider's own interfaces. The study finds batching and cases requiring multiple updates to reflect all usage. It supplies historical empirical evidence rather than today's product guarantees.

## Methods and limits

Small provider-specific tests; GCE/Rackspace experimental details omitted for space. No AWS Budgets action, AI workload or measured budget-to-stop interval.
