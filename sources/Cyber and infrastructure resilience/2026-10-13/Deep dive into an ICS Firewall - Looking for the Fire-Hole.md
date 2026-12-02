---
type: "source"
accessed: 2026-10-15
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix","Industrial compensating controls and exploit-rejection tests"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Deep dive into an ICS Firewall: Looking for the Fire-Hole"
author: ["Lenoir, Julien","Camredon, Benoît"]
issued: "2018-08-08"
publisher: "Airbus Security Lab / Black Hat USA 2018"
link: "https://airbus-seclab.github.io/tofino/BLACKHAT2018-ICS_Firewall_lenoir_camredon.pdf"
tier: 1
---

# Deep dive into an ICS Firewall

**Provenance.** Original Airbus evaluators' Black Hat slides; read scope, DPI findings and conclusion. PDF has 67 pages including animated builds.

**Who is behind it.** Embedded/IT security evaluators at Airbus, independent of the firewall manufacturer. Funding arrangement unspecified.

## Facts
- Work consumed "50 man-days" across two evaluators (slide 2/PDF p.3). Original assessment reported August 2018. ^f1
- Modbus inspection admitted "un-allowed function codes" (slide 36/PDF p.48); chained OPC flaws defeated filtering under specified configuration (slides 40–42). Original lab findings, CVE-2017-11401/11402. ^f2
- Researchers report fixes "released in November 2017" in firmware 03.2.00 (slide 2). Original disclosure account, not an operator installation record. ^f3

## Views
- Lenoir and Camredon recommend deep implementation evaluation before trusting security products (conclusion); no quantified general failure rate. ^v1

## Summary
The assessment establishes that industrial protocol allowlisting can itself have exploitable implementation defects. Library inference: defense availability must include the intermediary's version and configuration. Testing only ordinary disallowed commands would miss malformed-stream behavior. These historical findings justify adversarial control testing; they do not establish that current Tofino firmware or industrial firewalls generally remain vulnerable.

## Key numbers
- Fifty evaluator-days; November 2017 reported repair (slide 2).

## Methods and limits
Purchased-appliance analysis, reverse engineering and software-only tests. No production incident, population coverage or field mitigation deployment clock.

## Full-text upkeep — 2026-10-14

Author/presenter-hosted PDF retrieved; no permissive reproduction license established.

Checked route: [https://airbus-seclab.github.io/tofino/BLACKHAT2018-ICS_Firewall_lenoir_camredon.pdf](https://airbus-seclab.github.io/tofino/BLACKHAT2018-ICS_Firewall_lenoir_camredon.pdf). The library does not contain a new complete reproduction from this pass.
