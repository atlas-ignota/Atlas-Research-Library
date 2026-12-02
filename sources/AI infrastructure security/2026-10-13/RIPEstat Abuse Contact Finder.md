---
type: source
kind: webpage
title: "Abuse Contact Finder"
author: ["RIPE NCC"]
publisher: "RIPE NCC"
link: "https://stat-ui.stat.ripe.net/docs/data-api/api-endpoints/abuse-contact-finder"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Infrastructure attribution, contacts and physical dependencies","Abuse reporting and provider response"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Abuse Contact Finder

**Provenance.** Primary documentation for RIPEstat's lookup endpoint, read while following the library's industrial-owner tracing route.

**Who is behind it.** RIPE NCC operates the service and the regional number registry. This describes its interface rather than an independent accuracy evaluation.

## Facts

- The required resource accepts a "prefix, single IP address or ASN" (Parameters). As of access; original service documentation. ^f1
- Outputs include dedicated abuse email addresses and the authoritative regional registry (Data Output): "List of dedicated abuse contacts". As of access; original documentation. ^f2
- RIPE explicitly warns that the information can be "incorrect or not available" (opening paragraph). As of access; original warning, with no measured error rate. ^f3

## Views

- No quantified reliability claim or response-time recommendation was read.
