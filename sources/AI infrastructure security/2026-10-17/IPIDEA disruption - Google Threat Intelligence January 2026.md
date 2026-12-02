---
type: source
kind: report
title: "No Place Like Home Network: Disrupting the World's Largest Residential Proxy Network"
author: ["Google Threat Intelligence Group"]
issued: 2026-01-28
publisher: "Google Cloud"
link: "https://cloud.google.com/blog/topics/threat-intelligence/disrupting-largest-residential-proxy-network"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Residential proxy networks and measurement limits"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# No Place Like Home Network: Disrupting the World's Largest Residential Proxy Network

**Provenance.** Original GTIG technical report found through current residential-proxy research. Read the complete narrative, SDK/C2 analysis, intervention account and limits; indicator lists were skimmed. The January 30 Google consumer explainer is a summary of this operation, not independent evidence.

**Who is behind it.** Google is investigator, plaintiff, Android platform operator and security-intelligence vendor. Partners include Spur, Lumen and Cloudflare. Its assessment of impact grades its own operation; raw counting and judicial execution records are not supplied in this article. The title's largest-network language is qualified in the body.

## Facts

- GTIG reports observing "over 550 individual threat groups" using IPIDEA-tracked exits in one seven-day period in January 2026 (Dizzying Array). These are its tracked threat groups, not unique customers, payment accounts or a census of all network users. IP overlap and resale complicate attribution. ^f1
- Google attributes 13 ostensibly separate proxy/VPN brands and four SDK families to the same actors (The IPIDEA Proxy Network): "behind IPIDEA". Original analysis; the group includes IPIDEA, Luna Proxy, 922 Proxy, IP2World and PY Proxy, with shared sourcing and infrastructure. ^f2
- Its static/dynamic analysis found "approximately 7,400 Tier Two servers" at writing (Tier Two Nodes). These are control/tasking infrastructure servers, **not residential exits or devices**. The count changes daily. ^f3
- Application analysis found 3,075 Windows PE hashes and "over 600 applications" across Android download sources with the relevant infrastructure/code links (Trojanized Windows Binaries/Android Application Analysis). File hashes/app artifacts are not a deduplicated device population. ^f4
- Google took legal action against C2/marketing domains and partnered with Cloudflare on domain resolution (Our Actions): "disrupt IPIDEA’s domain resolution". As reported January 28, 2026; no uniform global cutoff/cleanup timestamp or complete removal count is published. ^f5
- On **certified Android devices with Google Play services**, Play Protect warns, removes known SDK-bearing apps and blocks future installs (Protecting Devices): "certified Android devices". Explicit platform scope; not a demonstrated remedy for all uncertified TVs, Windows hosts, iOS devices or malware persistence mechanisms. ^f6

## Views

- GTIG assesses that the action reduced available devices by millions and seriously degraded operations (Introduction/Call to Action). This is an impact estimate, not a measured worldwide device total or a follow-up proof of permanent service destruction. ^v1
- It argues that ethical-sourcing claims require auditable consent and that shared pools may transmit disruption effects across brands. Its own findings emphasize overlap; they do not justify equating every shared IP with a single proven business owner. ^v2

## Summary

Google traces a proxy supply chain from monetization SDKs through brands and shared C2. Developers are paid for embedding software that enrolls user devices, sometimes without clear disclosure. The analysis describes one set of approximately 7,400 tasking servers behind apparently independent SDK families and multiple retail brands, making brand counts a poor proxy for independent supply.

The operation combines legal action on domains, DNS disruption, platform enforcement and partner intelligence sharing. These act on different layers and have different coverage: marketing removal affects enrollment and purchases, C2 disruption affects task delivery, and Play Protect can remove recognized software within a defined Android ecosystem. None by itself establishes removal of every implanted payload.

The report's 550-group observation speaks to breadth of tracked abuse but does not identify the payer for each session. Its “millions” impact estimate also lacks the sampling/time-series detail needed to turn it into a concurrent exit count or a durable recovery clock. The later Bitsight measurement provides an independent, though collection-limited, post-disruption view and should be read alongside this self-assessed operation report.

## Key numbers

- Over 550 tracked threat groups in one January week; approximately 7,400 Tier Two servers at writing (f1/f3).
- 3,075 Windows hashes; over 600 Android app artifacts (f4).

## Methods and limits

Static/dynamic code analysis and proprietary threat telemetry plus self-reported enforcement. No all-device inventory, published recall for SDK discovery, named payer denominator or guaranteed stop for every reseller. The article includes illustrative protocol tokens; none are copied into this note.
