---
type: "source"
kind: "paper"
title: "Large-Scale Detection of Non-Technical Losses in Imbalanced Data Sets"
author: ["Glauner, Patrick O.","Boechat, Andre","Dolberg, Lautaro","State, Radu","Bettinger, Franck","Rangoni, Yves","Duarte, Diogo"]
issued: "2016-02-26"
publisher: "arXiv"
arxiv: "1602.08350"
link: "http://arxiv.org/abs/1602.08350"
tier: 2
accessed: "2026-10-16"
areas: ["AI infrastructure security"]
topics: ["Undeclared compute discovery and mining enforcement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Large-Scale Detection of Non-Technical Losses in Imbalanced Data Sets

**Provenance.** Read arXiv v2 §§III–V and surrounding methods; submitted 2016, revision 25 July 2017. Bib verified. [University record](https://orbilu.uni.lu/handle/10993/28370) identifies the ISGT2016 conference version; one work, not independent evidence.

**Who is behind it.** University of Luxembourg and CHOICE Technologies authors compare methods including their vendor's product.

## Facts

- Brazilian utility data comprise approximately 700,000 customers, 31 million monthly readings, January 2011–January 2015, and 400,000 inspections (§III-A,p.2): "~400K inspection data". Original study, v2 read 2026-10-16. ^f1
- Experiments resample approximately 100,000 inspection records across 17 fraud proportions; only complete pre-inspection histories qualify (§III-A;IV-B,pp.2–3): "17 different NTL proportion levels". Original experimental design. ^f2
- The reported AUC can be computed from "a single point", as (recall+specificity)/2 (§IV-A,p.3). Original metric definition; this convention equals balanced accuracy, not ordinary classification accuracy. ^f3

## Views

- Authors favor adding features and correcting inspection selection; they say consumption-only classifiers remain limited (§IV-E,p.5). Qualitative conclusion from their utility dataset, not mining-specific. ^v1

## Summary

Expert rules, optimized fuzzy logic and linear SVMs exhibit different error tradeoffs despite similar summary scores. Methods are being prepared for deployment; this is retrospective evaluation.

## Key numbers

Dataset and resampling: f1–f2. [[The Challenge of Non-Technical Loss Detection Using AI - Glauner 2017]] reports rounded scores.

## Methods and limits

Selected inspected customers; monthly readings, not high-frequency smart meters. Exact Table I/II rates were not visually verified and are not adopted. No mine discoveries, MW denominator, duration or prospective recovery yield.
