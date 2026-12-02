---
type: "source"
kind: "webpage"
title: "802.1AEdk: MAC Privacy protection"
author: ["IEEE 802.1 Working Group"]
publisher: "IEEE 802.1"
link: "https://1.ieee802.org/security/802-1aedk/"
report-number: "IEEE Std 802.1AEdk-2023 (project description)"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Datacentre transport encryption and interception boundaries"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# 802.1AEdk: MAC Privacy protection

**Provenance.** Read working-group project page; it identifies the adopted IEEE Std 802.1AEdk-2023 and editor Don Fedyk. This note covers the public explanation, not the normative standard, whose linked viewer was not readable.

**Who is behind it.** Standards working group explaining its own amendment; authoritative on intended scope, not on cloud deployment or measured resistance.

## Facts
- The amendment complements MACsec by "reducing the ability of external observers" to find correlations between frame sizes/timing/frequency and users' identities or activity (opening). Read October 17, 2026; original standards-project description. ^f1
- It consolidates frames and padding, "hiding the users’ MAC addresses and original frame sizes" (second paragraph). Same date/status; original description. ^f2

- The page identifies standard 802.1AEdk-2023 and records its project as "approved February 14th, 2020." (Project history). Read October 17, 2026; original project metadata. ^f3

## Views
- IEEE describes a tradeoff between privacy, efficiency and delay, controlled by consolidated-frame sizing and scheduling (second paragraph); no quantitative security guarantee. ^v1

## Summary
Payload confidentiality alone is not a complete traffic-analysis defense. The amendment adds encapsulation and transmission controls for metadata privacy. That design motivation is evidence of a distinct protection goal; it does not establish an attack that recovers arbitrary weight plaintext or prove a particular cloud deploys the amendment.

## Key numbers
- Standard designation 802.1AEdk-2023; project approval February 14, 2020 (Project history).

## Methods and limits
Project page only; implementation effectiveness, interoperability and deployment coverage not assessed.
