---
type: "source"
kind: "report"
title: "Cloudflare Transparency Report: H2 2025 – Abuse processes"
author: ["Cloudflare"]
issued: 2026-02-26
publisher: "Cloudflare"
link: "https://cfl.re/h2-2025-transparency-report-abuse"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security"]
topics: ["Takedown and sinkhole infrastructure custodians","Abuse reporting and provider response","Malicious-site takedown latency and service coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cloudflare Transparency Report H2 2025 — Abuse processes

**Provenance.** Thirteen-page provider report; delegated reader accessed official shortlink, parent verified the [matching PDF mirror](https://torrentfreak.com/images/2H_2025_Cloudflare_s_Transparency_Report_Abuse-v2.pdf) when that link failed. [Official index](https://www.cloudflare.com/transparency/). Date comes from revision footer 2026FEB26; covers July–December 2025.

**Who is behind it.** Cloudflare reports its own actions. Counts are not independently audited; customer and provider effects are combined.

## Facts

- 229,797 phishing reports (89%) were resolved automatically; median time to action "less than one hour" (p.6). Original H2 2025 self-report. ^f1
- Nonautomated hosted reports across abuse categories had median "154 hours", including notice time (p.6). Same original period. ^f2
- Actioned definition "includes reports on which either Cloudflare or the customer took action" (p.6). Same original period. ^f3
- Non-hosted technical abuse generally gets an "interstitial page"; registrar suspension is used where it cannot be placed (p.8). Original reported process. ^f4

## Views

- Cloudflare recommends service-specific proportionality (pp.4–5), reasoning that pass-through termination cannot delete origin content. Provider assessment, confidence unquantified. ^v1

## Summary

The report establishes that provider-side automation can shorten hosted-abuse action times dramatically. However, automated resolved reports, the actioned-report table and account-termination counts are separate measures; their relationship is not fully reconciled.

Action must be defined at the resource boundary before borrowing the timing result. A hosted-content restriction, a warning and origin compute termination have different effects. Likewise, the manual all-category median is not a matched comparator for automated phishing. Nothing in this report guarantees a maximum delay for an outside CERT or a standing authorization to stop arbitrary AI execution.

## Key numbers

- 229,797/89%, under-one-hour and 154-hour medians: ^f1–^f2.

## Methods and limits

Vendor aggregation; no latency tail or stop verification. Informational report creates no commitments; separate agreements govern liabilities (p.13). See [[Cloudflare Abuse Reports API]] for intake and appeals.

## Full-text upkeep — 2026-10-14

Cloudflare abuse-transparency PDF retrieved through canonical shortlink; All Rights Reserved notice, no reproduction grant established.

Checked route: [https://cf-assets.www.cloudflare.com/slt3lc6tev37/7IBPOyNLRJfQ7joWrmsVh0/d3947a86eb4d76801076094a85cf7ff7/2H_2025_Cloudflare_s_Transparency_Report_Abuse-v2.pdf](https://cf-assets.www.cloudflare.com/slt3lc6tev37/7IBPOyNLRJfQ7joWrmsVh0/d3947a86eb4d76801076094a85cf7ff7/2H_2025_Cloudflare_s_Transparency_Report_Abuse-v2.pdf). The library does not contain a new complete reproduction from this pass.
