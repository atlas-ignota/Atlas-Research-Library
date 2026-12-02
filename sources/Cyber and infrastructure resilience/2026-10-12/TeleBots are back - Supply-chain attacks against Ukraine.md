---
type: source
kind: post
title: "TeleBots are back: Supply-chain attacks against Ukraine"
author: ["Cherepanov, Anton"]
issued: 2017-06-30
publisher: "ESET WeLiveSecurity"
link: "https://www.welivesecurity.com/2017/06/30/telebots-back-supply-chain-attacks-against-ukraine/"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared-provider compromise and cascading service failure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# TeleBots are back: Supply-chain attacks against Ukraine

**Provenance.** ESET's original malware analysis, found while tracing NotPetya's shared-supplier origin.

**Who is behind it.** Security researcher Anton Cherepanov uses ESET telemetry and reverse engineering; ESET sells endpoint protection.

## Facts
- NotPetya propagated through exploits, stolen credentials and remote administration. "spread malware inside LANs" (Diskcoder.C outbreak). As of 2017-06-30; original technical investigation. ^f1
- Foreign victims had "VPN connections to their branches, or to business partners, in Ukraine" (same section). As of 2017-06-30; ESET investigation, without a published victim cohort. ^f2

## Views
- Cherepanov infers attackers underestimated propagation; intention and control are assessments, not directly observed decisions. ^v1

## Summary
A supplier compromise seeded destructive malware, which crossed connected corporate networks. This is a malicious cross-sector disruption mechanism, not evidence that one infrastructure service failed and physically disabled another.

## Key numbers
- Three lateral-propagation methods (Diskcoder.C outbreak; f1).

## Methods and limits
Reverse engineering and vendor telemetry. June 30's provisional update-server theory is refined by [[Analysis of TeleBots' cunning backdoor]] and [Cisco's server investigation](https://blog.talosintelligence.com/the-medoc-connection/); this post does not measure service restoration.
