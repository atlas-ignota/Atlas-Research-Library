---
type: source
kind: post
title: "BGP leaks and cryptocurrencies"
author: ["Poinsignon, Louis"]
issued: 2018-04-24
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/bgp-leaks-and-crypto-currencies/"
accessed: 2026-10-19
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["BGP routing security and RPKI deployment"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# BGP leaks and cryptocurrencies

**Provenance.** Cloudflare's same-day collector and DNS account, found through the Route53/MyEtherWallet incident. Read the incident and affected-region sections. Its broad leak terminology includes a malicious origin hijack.

**Who is behind it.** Affected resolver operator and security vendor; also promotes its DNSSEC and HTTPS services. A later paragraph's AS10279 conflicts with the shown AS10297 routing records.

## Facts
- Its own window was "Between approximately 11:05:00 UTC and 12:55:00 UTC today" (What happened today?). As of 2018-04-24; original observation: about **110 minutes, calculated**. An embedded Internet Intelligence tweet instead ends 13:03; do not silently substitute that observer's endpoint. ^f1
- Five Amazon Route53 /24s were originated by AS10297; redirected servers "only responded to queries for myetherwallet.com" (same section). As of the incident; original collector/DNS account. Other queries to captured servers failed. ^f2

## Views
- Poinsignon recommends layered DNS and TLS protections alongside routing filters; no single measure is presented as sufficient. ^v1

## Summary
The hijack captured authoritative DNS, poisoning some recursive resolvers and redirecting wallet users. Cloudflare names eleven affected resolver locations; users could inherit poisoned answers without their own network accepting the bogus route.

## Key numbers
- Five /24s; approximately 110-minute collector window (f1–f2).

## Methods and limits
No global traffic fraction is measured. The repeated tweet's approximately 118-minute window and claims of theft are not independent measurements by Cloudflare. Do not label all Amazon service traffic affected.
