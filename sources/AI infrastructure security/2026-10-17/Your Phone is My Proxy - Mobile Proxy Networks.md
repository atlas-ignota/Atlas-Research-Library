---
type: source
kind: paper
title: "Your Phone is My Proxy: Detecting and Understanding Mobile Proxy Networks"
author: ["Mi, Xianghang","Tang, Siyuan","Li, Zhengyi","Liao, Xiaojing","Qian, Feng","Wang, XiaoFeng"]
issued: 2021
publisher: "Proceedings 2021 Network and Distributed System Security Symposium"
link: "http://dx.doi.org/10.14722/ndss.2021.24008"
doi: "10.14722/ndss.2021.24008"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Residential proxy networks and measurement limits"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "NDSS permits noncommercial reproduction with notice and full citation"
---

# Your Phone is My Proxy: Detecting and Understanding Mobile Proxy Networks

**Provenance.** Followed from Resident Evil and later detection papers; read the author-hosted [conference PDF](https://xianghang.me/files/ndss21_mobile_proxy.pdf), main methods and findings, especially §§II–VI. Bibliography verified with bib. The authors' [repository](https://github.com/mixianghang/mpaas) is companion material, not a separate experiment.

**Who is behind it.** Security/network researchers at Buffalo, Indiana and Minnesota. They disclose three approved IRB applications and exchanges with Google and proxy providers. Vendor responses are reported claims; the lab's 50-person consent survey and emulated app execution have limited external validity.

## Facts

- Across nine services, researchers captured "8,188,438 IPs" through 42 million successful probes: 7,181,557 IPv4 and 1,006,881 IPv6 (§III-B/V-B, pp. 4/12). **Cumulative distinct addresses**, collected during provider-specific windows from April 23 to August 10, 2019 (Table II); not eight million devices online together. ^f1
- IPinfo labeled "624,989 IPv4 addresses" as cellular, 8.70% of sampled IPv4 (§III-B, pp. 4–5). IPv6 cellular coverage was missing; cellular does not imply a uniquely identified phone. ^f2
- Proxy SDKs appeared in 1,701 APKs; 1,387 of these represented 963 apps previously distributed on Google Play, with "at least 300M installations" (§IV-A, p. 8; abstract). As of 2019; cumulative store installs are not active relay nodes, distinct users or concurrent devices. ^f3
- Among **1,404 APKs with VirusTotal reports**, 680 were flagged by at least five engines, "48.43%" (§IV-A, p. 9). The denominator is analyzed APKs; the abstract's wording can be read as all 1,701 and should not be used for that denominator. ^f4
- Providers advertised developer commissions rising from $30,000 to "$50K/1M users every month" from June to September 2019 (§II-B, p. 4). Offers are payment schedules, not audited payouts. Customers fund proxy services; providers pay app developers for distribution, often without paying device owners directly. ^f5
- In a survey of 50 people, "only 10%" initially recognized the consent dialogs' relaying purpose; after explanation, 72% found it not at all clear (§IV-B, pp. 9–10). Original small-sample usability measurement, not global user awareness. ^f6
- Only "0.44%" of sampled cellular proxy addresses had a malicious indication in queried VirusTotal reports (§V-B, p. 12). Historical blacklist coverage, not proof the remaining traffic was benign. ^f7
- The protocol leaves HTTPS content unreadable to relay intermediaries if certificate validation holds, but destination setup and parts of handshakes remain visible (Figure 5/§V-A, p. 11): "Visible to Proxy Gateway & Peer" is the figure’s first-stage label. Original protocol analysis; no purchaser-identification test. ^f8

## Views

- The authors infer advertising fraud from impression/click endpoints with many connections but little associated media traffic (§V-A); this is stronger than a destination category alone but does not identify paying customers. ^v1
- They recommend app-store detection of proxy SDKs, clear consent, partner vetting and provider-side traffic controls (§VI). Luminati reported redesigning consent and stricter partner vetting; Oxylabs reported stopping third-party SDK offers. Those responses were not verified as complete ecosystem cleanup. ^v2

## Summary

The paper moves from the public exit address to the software supply chain. Providers recruit app developers with recurring commissions, developers ship proxy SDKs inside apps, and device owners supply a gateway-mediated relay. The study discovers SDKs through infrastructure and program analysis, instruments apps, and distinguishes actual relay traffic from unrelated app activity. This addresses an attribution weakness in the earlier PUP-log work.

The size measures refer to different populations: observed addresses, cellular-labeled IPv4 addresses, APK versions, apps and store installations. They cannot be added or substituted. The consent survey suggests that an installed SDK may coexist with poorly understood agreement text, while one additional SDK relayed without consent. Traffic analysis can reveal visited destinations and relay architecture despite HTTPS; it generally cannot reveal the upstream subscriber identity from a peer's view. The paper does not measure post-takedown return. Provider policy changes and app delisting are incomplete endpoints because side-loading, old versions and alternative recruitment channels remain outside their evidence.

## Key numbers

- 8,188,438 cumulative addresses, including 624,989 cellular-labeled IPv4 (f1–f2).
- 1,701 APKs; 963 Play apps; at least 300 million cumulative installs (f3).
- 680/1,404 analyzed APKs flagged by at least five engines; 50-person consent survey (f4/f6).

## Methods and limits

Selected purchased services, budget-limited trials, emulation, geography-sensitive demand and imperfect OS/IP classification. NAT can make active fingerprints identify the router. VirusTotal positives and app delisting are not verified infection counts. The widely repeated 48.43% requires its analyzed-APK denominator.
