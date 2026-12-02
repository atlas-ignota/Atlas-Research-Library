---
type: "source"
kind: "dataset"
title: "Bitcoin Mining Map: Methodology"
author: ["Cambridge Centre for Alternative Finance"]
publisher: "Cambridge Centre for Alternative Finance"
link: "https://ccaf.io/cbnsi/cbeci/mining_map/methodology"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Undeclared compute discovery and mining enforcement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Bitcoin Mining Map: Methodology

**Provenance.** Original CBECI map methodology, reached from the May 2022 update; page and native HTML table read. No issue date shown.

**Who is behind it.** Cambridge university centre relying on cooperating commercial pools. Operator-level information remains with pools.

## Facts

- The input is "IP addresses" of pool-connected miners; CCAF has no underlying addresses (Data collection). Original methods, accessed 2026-10-16. ^f1
- Table 1's Average share of total hashrate column reports 38% for August–November 2021 and 33% for December 2021–January 2022; these measure sample coverage (Data aggregation). "three mining pools" supplied the latest period. Original; native table row/column alignment checked. ^f2
- The method assumes "a representative sample" of geographic hashpower (Assumption 2). Original methodological premise; not empirically established detection recall. ^f3

## Views

- CCAF favors pool aggregation over a fragile bottom-up facility list, acknowledging proxies and geographic selection bias (Discussion). ^v1

## Summary

Pools aggregate geographic distributions, submit them through an API, and Cambridge extrapolates globally. The companion [[Bitcoin mining - an unsurprising resurgence - Cambridge 2022]] applies this method.

## Key numbers

Sample coverage, f2.

## Methods and limits

IP location and pool representativeness are assumptions. Network latency discourages distant proxies but does not prevent them. No physical-facility ground-truth census or shutdown verification.
