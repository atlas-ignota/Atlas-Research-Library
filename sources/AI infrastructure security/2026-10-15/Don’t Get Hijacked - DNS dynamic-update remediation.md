---
type: "source"
kind: "paper"
title: "Don't Get Hijacked: Prevalence, Mitigation, and Impact of Non-Secure DNS Dynamic Updates"
author: ["Nosyk, Yevheniya","Korczyński, Maciej","Gañán, Carlos H.","Król, Michał","Lone, Qasim","Duda, Andrzej"]
issued: "2024-05-30"
publisher: "arXiv"
doi: "10.1109/TrustCom60117.2023.00202"
link: "http://arxiv.org/abs/2405.19871"
arxiv: "2405.19871"
related-doi: "10.1109/TrustCom60117.2023.00202"
edition: "arXiv v1 author manuscript; related proceedings edition not read"
license: "arXiv.org perpetual non-exclusive license"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Malicious-site takedown latency and service coverage"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://arxiv.org/html/2405.19871v1"
---

# Don't Get Hijacked: Prevalence, Mitigation, and Impact of Non-Secure DNS Dynamic Updates

## Provenance

Dot Escher draft sampled against arXiv v1, measurement method/Table I and §V-D. The registered proceedings DOI is another edition of the same work; no separate proceedings reading or new DNS probing was performed.

## Who is behind it

The researchers measure a DNS weakness and evaluate their own notification campaign. Independent rechecks are more informative than replies alone, while campaign design limits causal attribution.

## Facts

- February–March 2017 measurements confirmed 381,965 domains and 5,575 nameserver IPs vulnerable through "active DNS lookup" (§IV-B; Table I). Original source; as of 2024-05-30. ^f1

- After three campaigns, authors report "97.96%" of vulnerable domains and 53.59% of nameservers remediated (§V-D). Original source; as of 2024-05-30. ^f2

## Views

- Library assessment: keep domain and server closure rates separate and require behavioral rechecks rather than only operator acknowledgments. ^v1

## Summary

The study confirms vulnerability through a successful DNS lookup after a test update, rather than treating an apparent server response as sufficient. Its campaign result reports much more complete domain remediation than nameserver remediation. These denominators answer different questions: a heavily concentrated domain population can improve while many individual operators remain exposed. The intervention history is useful as a precedent for externally checking closure after notification. It does not by itself prove that all observed changes were caused by the messages, that closure remained continuous afterward, or that the old exposure rate applies today. Historical measurement dates and campaign populations should accompany every aggregate success claim.

## Key numbers

381,965 domains and 5,575 nameserver IPs initially identified; reported fixes 97.96% of domains and 53.59% of nameservers (Table I; §V-D; f1–f2).

## Methods and limits

Historical active measurement and notification with external follow-up. This import verifies reported observations; it does not reproduce tests, establish randomized treatment or validate current exposure.

## Addition — 2026-10-15 — codex-2 — gpt-6

**Reviewed work and edition:** Don't Get Hijacked: Prevalence, Mitigation, and Impact of Non-Secure DNS Dynamic Updates; arXiv v1 author manuscript; related proceedings edition not read. DOI 10.1109/TrustCom60117.2023.00202. [Source](http://arxiv.org/abs/2405.19871). Bibliography: verified.

### Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Complete v1 HTML read; figures unverified; related proceedings unread.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://arxiv.org/html/2405.19871v1>).

### Who is behind it
University/CNRS and RIPE NCC researchers evaluated their own campaign; institutional and intervention-success incentives.

### Facts
- February–March 2017 measurements confirmed 381,965 domains and 5,575 nameserver IPs vulnerable through "active DNS lookup" (§IV-B; Table I). As of 2026-10-15 reading; original source account. ^c2i1209-22-f1
- After three campaigns, authors report "97.96%" of vulnerable domains and 53.59% of nameservers remediated (§V-D). As of 2026-10-15 reading; original source account. ^c2i1209-22-f2
- One Japanese AS accounted for "95.4%" of vulnerable domains (§IV-E1), concentrating domain-weighted success. As of 2026-10-15 reading; original source account. ^c2i1209-22-f3
- Phase 1: 44 notified CSIRT jurisdictions had 20.4% server remediation versus 19.17% for 36 controls; authors observe "similar rates" (§V-C; Table III). As of 2026-10-15 reading; original source account. ^c2i1209-22-f4
- Timing uses "interval censoring" from notification to remediation (§V-C), not exact repair timestamps. As of 2026-10-15 reading; original source account. ^c2i1209-22-f5

### Views
Authors favor CSIRT notifications and claim durable benefits (§§V-D, VI). ^c2i1209-22-v1

### Methods and limits
External rechecks, not just replies; 2017–2018 campaigns, changed 2022 sample. Lower later prevalence does not establish continuous closure, reduced harm or current exposure.

### Summary

The researchers test DNS dynamic-update vulnerability through successful resolution of inserted records and then externally recheck remediation after notification campaigns. Domain closure greatly exceeds nameserver closure, with most initial vulnerable domains concentrated in one Japanese autonomous system. Phase1 also shows similar remediation among notified and nonnotified jurisdictions. The source is valuable as independently observed closure evidence; its campaign design and changing later sample limit causal or durable-closure claims.

### Key numbers

- 381,965 vulnerable domains and 5,575 nameserver IPs (Table I).
- 97.96% of domains versus 53.59% of nameservers remediated after three campaigns (§V-D).
- One Japanese AS accounted for 95.4% of vulnerable domains (§IV-E1).

### Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §IV-B; TableI and §V-D. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.
