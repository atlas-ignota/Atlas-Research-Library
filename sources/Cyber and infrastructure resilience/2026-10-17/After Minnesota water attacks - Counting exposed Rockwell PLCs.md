---
type: source
kind: post
title: "After the Minnesota Water System Cyberattacks: Why Every Count of Exposed Rockwell PLCs Differs"
author: ["Cheek, Adrian"]
issued: 2026-08-04
publisher: "Flare"
link: "https://flare.io/learn/resources/blog/minnesota-water-system-cyberattackscount-exposed-rockwell-plcs-differs"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Exposed industrial devices and owner notification","Industrial remote access and isolation boundaries"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# After the Minnesota Water System Cyberattacks: Why Every Count of Exposed Rockwell PLCs Differs

**Provenance.** Original analysis, found through cellular-gateway/July-water searches. Read English main article and methods; the French translation is another presentation of this work.

**Who is behind it.** Flare's senior cybercrime researcher uses public Shodan/Censys indices. Commercial threat-intelligence vendor; no authenticated utility investigations underpin these counts.

## Facts

- Among 4,131 Rockwell-identity hosts, Flare reports "968 run Sierra Wireless ACEmanager" and "535 run Cradlepoint" (The Exposed Host Is Usually a Modem). July 5–August 4, 2026 collection window; exact facet snapshot unspecified. These are gateway fingerprints within a PLC-selected population, not worldwide vendor totals. Original analysis of third-party scan indices. ^f1
- Flare states "No host was probed, authenticated to or exploited" (Methodology and Limitations). Firmware, credentials and downstream process were not established. As of August 4, 2026; original methodological disclosure. ^f2

## Views

- Cheek recommends checking both gateway and controller, repeatedly, because intermittent reachability and forwarding complicate inventories. His gateway finding receives high confidence; ownership and installation estimates receive moderate confidence (Key Judgments). ^v1

## Summary

Gateway administration and forwarded EtherNet/IP can share one public address. Counts therefore need an explicit unit. Flare compares scanning engines, removes suspected decoys and discusses carrier geolocation.

## Key numbers

4,131 matched hosts; Sierra 968; Cradlepoint 535 (gateway subsection). These do not identify compromised July utilities.

## Methods and limits

Censys figures are reproduced, not independently re-derived. Adjacency grouping is nonrandom and may merge unrelated carrier customers. The article alternates contiguous grouping with an eight-address rule; neither establishes actual sites. Carrier geography does not establish plant location. No exposure decline is independently verified as remediation.
