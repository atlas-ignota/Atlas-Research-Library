---
type: "source"
kind: "post"
title: "Cryptominers’ Anatomy: Shutting Down Mining Botnets"
author: ["Dahan, Maor"]
issued: "2025-06-24"
publisher: "Akamai"
link: "https://www.akamai.com/blog/security-research/cryptominers-anatomy-shutting-down-mining-botnets"
original: "https://www.akamai.com/blog/security-research/cryptominers-anatomy-shutting-down-mining-botnets"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Undeclared compute discovery and mining enforcement"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cryptominers’ Anatomy: Shutting Down Mining Botnets

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-19/Cryptominers' Anatomy - Shutting Down Mining Botnets.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://www.akamai.com/blog/security-research/cryptominers-anatomy-shutting-down-mining-botnets); this is a source reading, without experimental replication.

## Who is behind it

Akamai security researcher Maor Dahan reports the vendor team's own mining-disruption experiments. Operational observations are first-hand; service-marketing incentives and the absence of independent replication limit broader claims.

## Facts

- Akamai reports one targeted mining proxy dropping from 3.3 million hashes/second to zero. Campaign-wide estimated annual revenue separately drops 76%, from almost US$50,000 to US$12,000. Exact excerpt: "3.3 million hashes per second all the way down to zero" (3.3 million to zero). As of 2025-06-24 report. Original vendor intervention account; numbers stated in prose, figures not inspected. ^f1
- In a different tested campaign, hashrate recovered after the intervention stopped; temporary suppression rather than permanent cleanup. Exact excerpt: "the campaign's hashrate recovered" (Wider net, shallower catch). As of 2025-06-24 report. Original vendor intervention account. ^f2

## Views

- Akamai argues mining-topology interventions can disrupt monetization and possibly force changes or abandonment; abandonment remains prospective. ^v1

## Summary

Akamai reports experiments disrupting active malicious cryptomining campaigns. A mining proxy’s hashrate falls from 3.3 million hashes per second to zero. At campaign level, estimated annual revenue falls 76%, from almost US$50,000 to US$12,000; the campaign is not wholly eliminated. A separate case explicitly recovers its hashrate after intervention stops. These outcomes distinguish lost mining throughput or revenue from durable endpoint cleanup. The article combines observed outcomes with prospective claims that disruption might force attackers to alter or abandon campaigns. It is a vendor’s own intervention report, without independent replication; selected figures were not inspected. Pool-visible hashrate does not establish host process termination or rogue-model containment.

## Methods and limits

Original byline/date and selected outcome sections; source body converted, figures not inspected.

No intervention executed, tool run or attack endpoint contacted. Fulltext conversion strips site clutter and duplicate escaped JSON/HTML, retaining the complete visible article body and figure captions. Figures and video were not inspected.

**Full-text handling.** Retained the freely published source under the library reproduction default; no restrictive notice was found in the checked edition.

## Source and versions

- https://www.akamai.com/blog/security-research/cryptominers-anatomy-shutting-down-mining-botnets
