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
kind: "webpage"
title: "Treck IP stacks contain multiple vulnerabilities"
author: ["Sarvepalli, Vijay"]
issued: "2020-06-16"
publisher: "CERT Coordination Center, Carnegie Mellon University"
link: "https://www.kb.cert.org/vuls/id/257161/"
report-number: "VU#257161"
tier: 1
---

# Treck IP stacks contain multiple vulnerabilities

**Provenance.** CERT/CC coordinated-disclosure record, revision 48 dated September 20, 2022; read overview, solution and vendor entries.

**Who is behind it.** CERT/CC coordinates disclosure; vulnerability discovery is credited to JSOF. Vendor statements are attributed separately.

## Facts
- Disclosure is dated "Original Release Date: 2020-06-16" (header). Original coordination record; current page is revised. ^f1
- The solution section supplies an "IP-in-IP tunnel with fragments" alert example (Detect anomalous IP traffic). As of the read 2022 revision; original mitigation guidance informed by JSOF. ^f2

## Views
- CERT recommends environment-dependent filtering/normalization of fragments, tunneling, source routes, DNS and unused protocol features. It distinguishes blocking from Suricata detection; no confidence or field effectiveness rate supplied. ^v1

## Summary
Ripple20 illustrates controls that can operate without replacing device firmware. Library inference: a recommendation's publication date should not become a plant's protection date. Rules that remove required fragmentation or tunneling could interrupt operations. For timing research, recover the original revision or commit history before assigning every present-day mitigation to June 2020.

## Key numbers
- June 16, 2020 disclosure; September 20, 2022 last revision (header).

## Methods and limits
Coordinated advisory, not a control trial. Its evolving text cannot establish first availability of each recommendation or full vulnerability coverage.

## Full-text upkeep — 2026-10-14

CERT/CC page retrieved. SEI's linked legal/IP pages require permission for web-content reproduction unless an existing grant applies; no grant appears in this page. This is a reuse-basis limit, not failed download.

Checked route: [https://www.kb.cert.org/vuls/id/257161/](https://www.kb.cert.org/vuls/id/257161/). The library does not contain a new complete reproduction from this pass.
