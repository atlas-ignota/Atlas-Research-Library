---
type: "source"
accessed: "2026-10-15"
areas: ["Cyber and infrastructure resilience"]
topics: ["Supply and qualification of independent grid protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Using Fault Tree Analysis to Evaluate Protection Scheme Redundancy"
author: ["Sandoval, Ramón","Ventura Santana, César A.","Altuve Ferrer, Héctor J.","Schwartz, Ronald A.","Costello, David A.","Tziouvaras, Demetrios A.","Sánchez Escobedo, David"]
issued: "2010"
publisher: "37th Annual Western Protective Relay Conference; Comisión Federal de Electricidad; Schweitzer Engineering Laboratories"
report-number: "TP6461-01; revised 20101018"
link: "https://static.selinc.com/assets/Literature/Publications/Technical%20Papers/6461_UsingFaultTree_HA_20101018_Web.pdf"
tier: 2
---

# Using Fault Tree Analysis to Evaluate Protection Scheme Redundancy

## Provenance
CFE/SEL WPRC paper, revised October 2010. Read introduction, redundancy discussion, transformer/generator schemes, cost tables and reliability-index appendix. No DOI located. Same work: [SEL download](https://selinc.com/api/download/8509/?lang=en). Retrieved original: downloads/ddf84edad0bfee96.pdf.

## Who is behind it
Two Mexican utility engineers and five SEL specialists; substantial practical expertise and a commercial interest in economical digital redundancy. The analysis estimates ordinary-failure reliability, not adversarial performance.

## Facts
- Cost scope includes relays, engineering, panel work and field wiring: "Panel wiring and testing" (§V.D, p.10; §VI.D, p.15). Original model, 2010. ^f1
- Tables III/V report the totals and increments below; exact row label: "Incremental cost" (pp.11/15). Runs are 300 m for transformers and 150 m for generators. Original estimates, 2010; not paid project costs. ^f2
- Full redundancy may also require "a dc power system or a set of instrument transformers" (p.16), whose additional cost is not in the quoted generator increment. Original cost caveat, 2010. ^f3
- The appendix says "We assume" for several failure indices, including higher settings-error exposure for different manufacturers and rare common hardware/firmware failures (pp.18–19). Original modeling choices, 2010. ^f4

## Views
- Authors favor dual digital redundancy and commissioning review on their assumed reliability/cost inputs (pp.15–16). No uncertainty interval. ^v1
- Library inference: the favorable same-vendor result cannot price or validate deliberate shared-toolchain compromise. Separate DC, instrument inputs, installation outages and qualification remain explicit cost questions. ^v2

## Summary
Useful historical incremental-cost structure; unsuitable as a current hostile-control-qualified channel quotation.

## Key numbers
All dollar figures are the paper's 2010 estimates; no inflation conversion performed (f1–f3).

| Asset | Basic total | Dual total | Dual increment | 2-out-of-3 total | Voting increment |
|---|---:|---:|---:|---:|---:|
| Transformer, Table III p.11 | $20,950 | $34,430 | $13,480 | $42,060 | $21,110 |
| Generator, Table V p.15 | $18,530 | $31,770 | $13,240 | $40,360 | $21,830 |

## Methods and limits
Fault-tree comparisons combine field-based and estimated indices. Wiring-distance and equipment assumptions matter. The 55% same-vendor statistic on p.2 repeats Newton-Evans' 2006–2008 study, which was not read; see the original 2016 release separately rather than treating this as a second survey.
