---
type: "source"
kind: "paper"
title: "DDoS Hide & Seek: On the Effectiveness of a Booter Services Takedown"
author: ["Kopp, Daniel","Wichtlhuber, Matthias","Poese, Ingmar","Santanna, Jair","Hohlfeld, Oliver","Dietzel, Christoph"]
issued: "2019-09-16"
publisher: "arXiv"
link: "http://arxiv.org/abs/1909.07455"
doi: "10.1145/3355369.3355590"
arxiv: "1909.07455"
accessed: "2026-10-15"
license: "unknown"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Durability and rebound after botnet takedowns"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
related-doi: "10.1145/3355369.3355590"
edition: "Seven-page arXiv v1 accepted manuscript; accepted for ACM Internet Measurement Conference 2019, not the final proceedings edition"
csl-type: "preprint"
reviewed-url: "https://arxiv.org/pdf/1909.07455"
---

# DDoS Hide & Seek: On the Effectiveness of a Booter Services Takedown

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Full seven-page arXiv v1 accepted manuscript read, not the final proceedings edition.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://arxiv.org/pdf/1909.07455v1>).

## Who is behind it
DE-CIX, BENOCS and university researchers; public research funding.

## Facts
- Authors examined "three vantage points" around the December 19, 2018 seizure of 15 booter domains: one exchange and two providers (§§2,5, pp.1–2,4). As of 2026-10-15 reading; original source account. ^c2i1209-21-f1
- A replacement domain entered Alexa's ranking "just three days" after seizure; previously registered accounts still worked (§5.1, p.5). As of 2026-10-15 reading; original source account. ^c2i1209-21-f2
- Some reflector-directed traffic declined, but there was no "significant reduction" in victim-directed traffic or systems attacked (§5.2, pp.5–6). As of 2026-10-15 reading; original source account. ^c2i1209-21-f3

## Methods and limits
Traffic heuristics and 30/40-day before/after tests are observational. Unequal datasets, missing transit and uncertain service attribution constrain inference. Neither causal effectiveness nor infrastructure shutdown is established.

## Views
Authors conclude front-end seizure is insufficient (§6, p.6). Their observations support separating website disappearance from cessation, but statistical nonsignificance does not establish zero effect or universal futility. ^c2i1209-21-v1

## Summary

The study examines traffic around the FBI seizure of fifteen booter domains, combining three network vantage points and characteristics learned from purchased self-attacks. It finds reductions in requests to some reflection infrastructure but no significant corresponding decline in victim-directed attacks. One seized service quickly returned under another domain with existing credentials intact. The evidence distinguishes disappearing web front ends from operational cessation, while not proving a universal zero effect of takedowns.

## Key numbers

- 3 traffic vantage points; 15 booter domains seized on December 19, 2018 (§§2,5).
- Replacement domain entered Alexa rankings after 3 days (§5.1).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §2, p. 1 and §5.1, p. 5. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

