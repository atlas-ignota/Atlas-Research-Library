---
type: source
kind: paper
title: "Why Does the Cloud Stop Computing? Lessons from Hundreds of Service Outages"
author: ["Gunawi, Haryadi S.", "Hao, Mingzhe", "Suminto, Riza O.", "Laksono, Agung", "Satria, Anang D.", "Adityatama, Jeffry", "Eliazar, Kurnia J."]
issued: 2016-10-05
publisher: "Proceedings of the Seventh ACM Symposium on Cloud Computing"
link: "https://doi.org/10.1145/2987550.2987583"
doi: "10.1145/2987550.2987583"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Safety investigation recommendations and verified follow-through"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Why Does the Cloud Stop Computing? Lessons from Hundreds of Service Outages

**Provenance.** Named in the assignment; read the [authors' PDF](https://ucare.cs.uchicago.edu/pdf/socc16-cos.pdf), recovered through their [official repository](https://raw.githubusercontent.com/ucare-uchicago/ucare-html/main/pdf/socc16-cos.pdf). DOI verified; its metadata omits the subtitle. Page 1 says server posting "requires prior speciﬁc permission"; no full text republished.

**Who is behind it.** University of Chicago/Surya systems researchers; NSF funding and Google, NetApp, Huawei and EMC donations (§10).

## Facts

- Population: "597 unplanned outages" across 32 services, from 1,247 reports, during "2009 to 2015" (abstract, p.1). As of 2016; original cross-report analysis, mixing provider accounts and journalism. ^f1
- Reporting coverage: "69%" include downtime (§3.2, p.4); only "40%" reveal causes and "24%" fixes (§7, p.11). As of 2016; original coding. ^f2
- The measured outcome is service downtime; "ﬁx procedures" distinguish manual restoration from built-in recovery (Table 2, p.3). As of 2016; original definitions. ^f3

## Views

- Authors argue redundancy requires reliable detection, failover code and working backups (§§1.1,4); qualitative explanation, without causal estimation. ^v1

## Summary

Public reports reveal recovery-chain failures, cascading load and dependency outages across diverse services. Reported fixes concern restoration, not longitudinal verification of promised preventive changes.

## Key numbers

- Population and missingness: see Facts; no action-completion or recurrence-prevention rate reported.

## Methods and limits

Monthly service/outage searches, first 30 hits, multiple-author coding (§2). Visibility and disclosure bias preclude provider rankings. No separate detection, mitigation or permanent-repair clock; no linked promise-to-implementation follow-up.
