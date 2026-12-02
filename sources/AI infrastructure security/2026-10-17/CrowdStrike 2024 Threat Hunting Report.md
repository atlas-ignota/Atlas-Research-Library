---
type: source
kind: report
title: "CrowdStrike 2024 Threat Hunting Report"
author: ["CrowdStrike"]
issued: 2024
publisher: "CrowdStrike"
link: "https://go.crowdstrike.com/rs/281-OBQ-266/images/CrowdStrike%202024%20Threat%20Hunting%20Report.pdf"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Insider threats and access controls at AI organisations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CrowdStrike 2024 Threat Hunting Report

**Provenance.** Original vendor report, official PDF fetched and checked; read reporting scope pp.5–7 and insider case study pp.18–20. Scope is July 1, 2023–June 30, 2024.

**Who is behind it.** A security vendor reporting its own investigations and customer visibility, while selling detection and response services. The sample is not representative of all employers, and overlap with government cases and other vendors is unquantified. The report heavily promotes Falcon/OverWatch and attributes discovery to its platform.

## Facts

- Its largest figure combines attempts and jobs: more than 100 unique companies where people applied or worked. "applying to or actively working" (p.20; also pp.4–5). As of 2024-06-30; original vendor investigation count; mixed outcome denominator. ^f1

- Services first responded in April 2024 to cases involving workers hired in early 2023. These are cohort-level, coarse dates. "hired in early 2023" (p.19). As of 2024-06-30; original vendor case account. ^f2

- One case seeded discovery of over 30 additional affected customers in two days. This is hunt expansion speed, not employment-to-detection latency. "within two days" (p.19). As of 2024-06-30; original vendor investigation account. ^f3

- Hunters correlated remote-management activity, network connections and identity behavior, then sought victim corroboration. "corroborated" (p.20). As of 2024-06-30; original vendor investigation account. ^f4

- Some cases involved attempted Git, SharePoint or OneDrive transfers; the broader narrative also reports limited completed sensitive-data exfiltration. "exfiltrated sensitive information" (p.18; attempted-transfer description p.19). As of 2024-06-30; original vendor observation; no victim count or volume disclosed. ^f5

## Views

- CrowdStrike judges these insiders mainly financially motivated and argues correlated endpoint/identity hunting exposed activity that conventional controls missed. Its platform superiority is a commercial claim, not a measured comparator result here. ^v1

## Summary

The case study is unusually specific about how a placement campaign was investigated. Investigators used information from one employer to find remote-management tools coupled with suspicious network connections at other customers, enriched that evidence with identity and role-behavior data, and asked likely victims to validate it. This is cross-customer investigative expansion rather than independent discovery at each company.

The central count needs its original qualification: it includes both applicants and active employees across more than 100 unique companies. It does not establish that all of those companies hired workers. One early group was hired in early 2023 and became the subject of Services responses beginning April 2024, but no per-company dated pair supports a precise tenure distribution. The report also claims notifications within days of hiring in some other cases; without underlying dates these remain unmeasured vendor claims. The two-day figure specifically measures finding additional customers after an initial case. Employee-level credentials and corporate VPN access were used with remote-management tools. Some transfers were attempts; completed exfiltration is reported separately in a limited number of incidents. The report gives neither that number nor the stolen contents or volumes.

## Key numbers

- More than 100 unique companies, combining applications and employment (p.20).
- Over 30 additional affected customers found in two days (p.19).
- Window July 1, 2023–June 30, 2024 (pp.5,7).

## Methods and limits

- Vendor visibility, no released case roster, global hiring denominator or independently validated attribution/detection accuracy. Counts can overlap DOJ and other CrowdStrike reports; do not sum. Copyright notice reserves rights; no full reproduction made.
