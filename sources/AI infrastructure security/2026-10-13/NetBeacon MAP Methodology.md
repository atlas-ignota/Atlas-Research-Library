---
type: "source"
kind: "report"
title: "NetBeacon Measurement and Analytics Platform (MAP): Methodology"
author: ["Maroofi, Sourena","Korczyński, Maciej"]
publisher: "KOR Labs; NetBeacon Institute"
link: "https://netbeacon.org/wp-content/uploads/2026/02/NetBeaconMAP-Methodology.pdf"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Abuse reporting and provider response","Malicious-site takedown latency and service coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# NetBeacon MAP Methodology

**Provenance.** Ten-page PDF linked by NetBeacon's current MAP page; authors from its cover. Upload path suggests February 2026 but no issue date is printed.

**Who is behind it.** KOR Labs researchers; the [MAP page](https://netbeacon.org/map/) identifies Korczyński at Grenoble Alpes University and PIR analytics collaboration. These are the platform's own methods, without an independent replication read.

## Facts

- Persistence starts at blocklisting and includes content-only cleanup: "even if only the malicious content has been removed" (§1.4, p.5). Original method, checked 2026-10-13. ^f1
- Unresolved cases are capped: "set the uptime to one month" (§1.4, p.5). Same current method, original. ^f2
- Some cloaking cases are "excluded from the uptime analysis" (§1.4, p.6). Same method, original. ^f3

- Sampling begins at 5/15/30 minutes, then widens; after 48 hours it runs "once every 12 hours" (§1.4, p.5). Original current method, checked 2026-10-13. ^f4

## Views

- Authors recommend hosting-level remediation for compromised domains to limit collateral damage (§1.6, pp.6–7); confidence not quantified. ^v1

## Summary

Four URL feeds supply phishing and malware observations. IP-only URLs and special subdomain/shortener services are excluded. The system checks HTTP content, DNS and registration data frequently at first, then less often, over one month. Registrar medians reduce sensitivity to false positives.

A measurement protocol defines what a speed claim can mean. Here it is persistence after blocklisting, with content cleanup sufficient, rather than time from an authenticated request to a known operator decision. The timeout and evasion handling also require separate treatment of residual uncertainty before estimating a containment tail.

## Key numbers

- Scans begin at 5/15/30 minutes; after 48 hours, every 12 hours (§1.4, p.5).

## Methods and limits

No notifier-specific causal estimate. Capping unresolved durations hides longer persistence; exclusion of evasive sites can improve apparent speed. Those are methodological implications, not measured biases.
