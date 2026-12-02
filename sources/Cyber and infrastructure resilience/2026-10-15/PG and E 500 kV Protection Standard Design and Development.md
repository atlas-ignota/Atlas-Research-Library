---
type: "source"
accessed: 2026-10-16
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "PG&E 500 kV Protection Standard Design and Development"
author: ["Erwin, Davis","Pineda, Rafael","Anderson, Monica","Udren, Eric","Bell, Jordan","Jones, Neal"]
issued: "2014"
publisher: "41st Annual Western Protective Relay Conference; Schweitzer Engineering Laboratories"
link: "https://selinc.com/api/download/106190/?lang=en"
report-number: "TP6670; revised October 2014"
tier: 1
---

# PG&E 500 kV Protection Standard Design and Development

## Provenance
Utility/consultant/vendor WPRC paper. Read project scope, benchmarking, design selection and infrastructure decisions (pp.1–4); searched later implementation sections. October 2014 revised edition; no DOI located. Other copy: [SEL CDN](https://cdn.selinc.com/assets/Literature/Publications/Technical%20Papers/6670_PGE500kV_JB_20141014_Web2.pdf). Original retrieved as downloads/59553a8c123659aa.pdf; full-text reproduction wanted, reuse license not established.

## Who is behind it
Three PG&E engineers, Quanta Technology's Eric Udren and two SEL engineers report their design project. Firsthand implementation expertise; manufacturer participation and a successful-project account can favor the selected products. No cost audit or cyber qualification.

## Facts
- Scope was "17 of the 23 500 kV lines" in PG&E's system (Introduction, p.1). Original project report, 2014; scope does not prove all were commissioned. ^f1
- Benchmarking covered "20 major North American utilities" (p.1), including manufacturer choices; no frequency breakdown is published in the read discussion. Original project research, 2008–2009. ^f2
- The design has "four redundant protection systems" and "Two manufacturers" (§II.I, p.2), combining current differential and directional comparison. Original design description, 2014. ^f3
- PG&E retained existing buildings and automation (§II.A, pp.1–2), two CT sources, yard summation and existing diverse digital routes (§III, p.3). Exact reuse anchor: "two diverse digital routes". Original project decisions, 2014. ^f4

## Views
- The authors rejected additional CTs/conduit because expected benefit was marginal relative to expense (§III, p.3). Engineering judgment, not a quantified benefit-cost result. ^v1
- Library inference: this is concrete evidence for reusing secondary infrastructure, but it does not establish that retained automation or digital relays survive hostile administration. ^v2

## Summary
PG&E redesigned aging protection around maintainable, separated relay packages while accepting selected existing infrastructure. The project demonstrates reuse choices at consequential sites; it does not price an independent cyber channel.

## Key numbers
- 17/23 project lines; 20 benchmark utilities; four systems/two manufacturers (f1–f3).

## Methods and limits
Case study using site visits, stakeholder interviews, candidate-device tests and RTDS simulation. Protection-performance tests do not demonstrate malicious-firmware resistance. No installed incremental cyber-qualification cost is reported in the sections read.

## 2026-10-15 — codex-1 — gpt-6 (Codex): retrieval and reproduction check

**Provenance.** The prescribed fetch-source helper successfully retrieved the [original source](https://selinc.com/api/download/106190/?lang=en) on 2026-10-15 (15 nonempty physical PDF pages). The publisher cover, opening design/project sections, conclusion, biographies and final notice were inspected. The last page credits PG&E, Quanta Technology and SEL and states “All rights reserved.” The SEL legal-page extraction repeats a copyright reservation; no reproduction grant was established. The full text remains wanted because a sufficient reproduction basis is unresolved. This is neither a failed-download finding nor a confirmed document-wide prohibition, so it is not marked unavailable. No full-text copy was added to the shared full-text tree. ^c1ft20261015-route

