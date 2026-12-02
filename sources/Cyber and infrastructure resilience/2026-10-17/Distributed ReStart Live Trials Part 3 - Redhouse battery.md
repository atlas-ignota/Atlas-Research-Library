---
type: "source"
kind: "report"
title: "Power Engineering and Trials: Demonstration of Black Start from DERs (Live Trials Report), Part 3"
author: ["National Grid Electricity System Operator","SP Energy Networks","TNEI"]
issued: "2023-10"
publisher: "National Grid ESO"
link: "https://www.neso.energy/document/289876/download"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Planned islanding and microgrid resilience"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Power Engineering and Trials: Demonstration of Black Start from DERs (Live Trials Report), Part 3

## Provenance
Official 95-page report, found through NESO's Redhouse project page. Read trial setup, battery-only tests, failure analysis and controller results; printed pagination. Full-text reproduction awaits a reusable edition.

## Who is behind it
Ofgem-funded project partners assess their own system; SMA and GE supplied inverter/controller expertise.

## Facts
Original June 2023 field-test evidence:
- Battery rating: "8 MW, 8 MWh", 11.6 MVA (p.7). ^f1
- Battery-only load-bank pickup reached "4 MW"; greater capability was inferred, not measured (pp.21–23). ^f2
- Battery-only energisation of a 90 MVA transformer plus 10.6 km 132 kV line achieved "three successful energisations" with controlled switching (pp.7,68–69). ^f3
- Inverter protection shut down after "112 ms"; SMA increased its protection delay before successful retries (p.44). ^f4
- DRZC's "black start" command started four inverters; controller connections included assets and measurement devices (pp.74–76). ^f5
- Load-bank response to a generator trip took "0.86 s" (p.79), not whole-grid restoration. ^f6
- "no customers were affected": customer loads were backfed outside the test island (p.11). ^f7
- "another diesel generator" supplied battery-site auxiliaries (p.9); battery-only network energisation does not establish fuel-free auxiliaries. ^f8

## Views
Project partners recommend controlled point-on-wave switching for reliable repetition (p.73). ^v1

## Summary
Demonstrated network energisation and staged automation; auxiliary supply, protection settings and embedded controls remained dependencies.

## Key numbers
Ratings, measured pickup and response clocks are separated in f1–f6.

## Methods and limits
No end-to-end blackout restoration clock, communications-denial test or firmware-integrity validation reported.
