---
type: "source"
kind: "paper"
title: "Systemic failures and organizational risk management in algorithmic trading: Normal accidents and high reliability in financial markets"
author: ["Min, Bo Hee","Borch, Christian"]
issued: "2021-10-06"
publisher: "Social Studies of Science"
link: "http://dx.doi.org/10.1177/03063127211048515"
doi: "10.1177/03063127211048515"
accessed: "2026-10-17"
license: "https://creativecommons.org/licenses/by-nc/4.0/"
tier: 1
areas: ["AI security and control"]
topics: ["Financial trading controls, override and independent verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Systemic failures and organizational risk management in algorithmic trading: Normal accidents and high reliability in financial markets

**Provenance.** Original qualitative study, found in searches for observed kill-switch use. DOI verified with bib; title matches. Final publisher PDF retrieved from Copenhagen Business School after PMC returned a bot challenge: https://research-api.cbs.dk/ws/portalfiles/portal/95026850/boo_hee_min_et_al_systemic_failures_and_organizational_risk_publishersversion.pdf . Online publication 6 October 2021; issue edition is 52(2), April 2022, pp.277–302.

**Who is behind it.** Copenhagen Business School researchers; ERC grant 725706 disclosed (p.294). The study triangulates interviews, fieldwork and documents, but relies on selected firms’ accounts. Authors explicitly acknowledge favorable self-presentation incentives (pp.292–293).

## Facts

- After lost network monitoring in February 2017, Tyler Capital’s response through killing trading occurred "within 30 minutes" of awareness (p.290). Original case study based on interviews and incident documents; this measures organizational response, not exchange cancellation latency. ^f1
- The discussion describes "almost 30 minutes to activate the kill switch" (pp.292–293). The colocated system kept trading while remote management/monitoring connectivity was lost; the head of trading evaluated manual CME monitoring before withdrawal (pp.289–290). Original published case, 2017. ^f2
- Focal research comprised "23 formal, semi-structured interviews" with 18 staff, three visits and 324 pages of internal documents (p.284), within a wider 189-interview project. Original methods disclosure, data collected from 2017 onward; internal documents themselves were not accessed in this session. ^f3

## Views

- Min and Borch argue that high-reliability practices can reduce local technology risk, yet simultaneous precautionary withdrawal can worsen system-wide liquidity instability (pp.292–294). Their mechanism combines organizational reliability with complex market interdependence; it is qualitative analysis, not a causal estimate of kill-switch regulation. ^v1

## Summary

The study analyzes tightly coupled automated markets using accident and organizational-reliability research. Its Tyler Capital case shows how functioning trading can continue after the firm loses adequate monitoring: a network outage affected remote observation rather than colocated execution. Staff followed an incident process, considered fallback monitoring and eventually stopped trading. The almost-30-minute response is therefore a decision/escalation interval, despite the presence of a kill switch. The account supplies unusual naturalistic evidence, but cannot establish typical firm behavior or a hardware/software response benchmark.

## Key numbers

Almost 30-minute human response (pp.290,292–293); 23 focal interviews/18 staff/324 document pages (p.284); 189 interviews in broader project (p.277).

## Methods and limits

Selected qualitative case with self-presentation incentives; not a regulator test, mandate evaluation or catastrophic runaway. No command-to-exchange acknowledgement/all-cancelled timing.
