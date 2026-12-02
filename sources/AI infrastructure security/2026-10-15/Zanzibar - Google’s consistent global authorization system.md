---
type: "source"
kind: "paper"
title: "Zanzibar: Google’s Consistent, Global Authorization System"
author: ["Pang, Ruoming","Cáceres, Ramón","Burrows, Mike","Chen, Zhifeng","Dave, Pratik","Germer, Nathan","Golynski, Alexander","Graney, Kevin","Kang, Nina","Kissner, Lea","Korn, Jeffrey L.","Parmar, Abhishek","Richards, Christina D.","Wang, Mengzhi"]
issued: "2019-07"
publisher: "USENIX Association"
container-title: "2019 USENIX Annual Technical Conference (USENIX ATC 19)"
page: "33–46"
isbn: "978-1-939133-03-8"
link: "https://www.usenix.org/conference/atc19/presentation/pang"
edition: "Final USENIX ATC 2019 individual-paper PDF"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://www.usenix.org/conference/atc19/presentation/pang"
---

# Zanzibar: Google’s Consistent, Global Authorization System

## Provenance

Dot Escher draft sampled against the final USENIX ATC 2019 PDF, §2.2 and §§4.1–4.3. Table 2 was checked in page-specific layout extraction to preserve row/column alignment. No code or live service was tested.

## Who is behind it

Google’s developers describe their production authorization system; the byline also lists Humu and Carbon affiliations. It is operator-reported performance rather than an independent service audit.

## Facts

- With "cooperation from Zanzibar clients", freshness tokens bind authorization snapshots to content updates, preventing old access rules from exposing new content after removal (§2.2, pp.35–36). Original source; as of 2019-07. ^f1

- Seven December 2018 days measured "server side using live traffic": mean p95 checks were 9.46 ms for older-token Safe requests versus 60.0 ms for Recent requests (§§4.1–4.2, Table 2, p.42). Original source; as of 2019-07. ^f2

## Views

- Library assessment: freshness requires cooperating applications and a clear consistency contract. Production latency and selected availability measurements do not alone certify immediate universal revocation. ^v1

## Summary

Zanzibar binds authorization checks to content changes through client-held freshness tokens. The cooperation requirement is substantive: clients store the token atomically with content changes and supply it to later checks. The latency table distinguishes older-token requests that can often be served locally from recent-token requests more likely to need cross-region coordination. This shows a concrete cost of stronger freshness requirements rather than a single universal authorization latency. The paper also defines availability over qualified requests and measures it with replay probers, separating that statistic from raw client traffic. These are useful implemented contracts for access withdrawal, but the ten-second categorization is not an end-to-end revocation deadline.

## Key numbers

Mean p95 Check: Safe 9.46 ms and Recent 60.0 ms, with SD 0.3 and 2.1 ms respectively (Table 2, p.42; f2).

## Methods and limits

Seven days of live server-side latency in December 2018. Table 2 reports means/SDs of latency percentiles. Qualified-RPC availability excludes malformed, over-quota and short-deadline requests and is measured with replay probers (§4.3).
