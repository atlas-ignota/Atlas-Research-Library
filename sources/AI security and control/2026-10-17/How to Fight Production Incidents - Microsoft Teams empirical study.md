---
type: source
kind: paper
title: "How to Fight Production Incidents? An Empirical Study on a Large-scale Cloud Service"
author: ["Ghosh, Supriyo", "Shetty, Manish", "Bansal, Chetan", "Nath, Suman"]
issued: 2022-11-07
publisher: "Proceedings of the 13th Symposium on Cloud Computing"
link: "https://doi.org/10.1145/3542929.3563482"
doi: "10.1145/3542929.3563482"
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

# How to Fight Production Incidents? An Empirical Study on a Large-scale Cloud Service

**Provenance.** Named study; read [Microsoft-hosted PDF](https://www.microsoft.com/en-us/research/wp-content/uploads/2022/09/3542929.3563482.pdf). DOI metadata abbreviates title. Page 126 restricts server posting: "requires prior specific permission"; no full text republished.

**Who is behind it.** Microsoft authors analyzing their employer's Teams service and internal postmortems.

## Facts

- Population: "152 high severity incidents" in Teams, May 15, 2021–May 15, 2022 (§2.1, p.128). As of 2022; original analysis. About 35% of high-severity cases lacked sufficiently complete postmortems and were excluded (§2.3, p.129). ^f1
- Nearly 80% were mitigated "without a code or configuration fix" (Finding 2, p.131). As of 2022; original coding of immediate mitigations. ^f2
- Time-to-mitigate runs from "when an incident is detected" to mitigation (§4, p.132). As of 2022; original definition. Figures normalize times and trim extremes; no absolute repair-time series. ^f3
- Automation suggestions reflect engineers who "provide their expertise opinion" (§5.1, p.135). As of 2022; original coding of proposals, not implementation outcomes. ^f4

## Views

- Authors recommend better testing, monitoring and automated mitigation based on observed gaps (§§5–6); potential benefits, not verified prevention. ^v1

## Summary

The contribution connects causes, detection failures, mitigation and proposed improvements. It identifies delay from missing telemetry, procedures, approvals and deployment mechanics.

## Key numbers

- 152 selected cases; mitigation percentages and missingness above have different denominators.

## Methods and limits

Two-author open coding; resolved severity 0–2 incidents, including internal-only impacts. Detection precedes mitigation; permanent repair is separate (p.127 n.2). No promised-action completion cohort or recurrence-effectiveness estimate.
