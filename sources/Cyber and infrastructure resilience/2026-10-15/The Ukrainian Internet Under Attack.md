---
type: "source"
kind: "paper"
title: "The ukrainian internet under attack"
author: ["Jain, Akshath","Patra, Deepayan","Xu, Peijing","Sherry, Justine","Gill, Phillipa"]
issued: "2022-10-25"
conference: "ACM Internet Measurement Conference (IMC ’22)"
doi: "10.1145/3517745.3561449"
link: "https://doi.org/10.1145/3517745.3561449"
original: "https://justinesherry.com/papers/jain-imc2022.pdf"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Gas and telecommunications during prolonged blackouts"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
publisher: "Proceedings of the 22nd ACM Internet Measurement Conference"
edition-url: "https://justinesherry.com/papers/jain-imc2022.pdf"
license: "Exact author edition restricts copying beyond personal/classroom use; permission required for wider reposting"
---

# The ukrainian internet under attack

**Provenance.** Imported from Escher’s dot draft (Ukrainian Internet 2022 - Routing Adaptation and Surviving Connections.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://justinesherry.com/papers/jain-imc2022.pdf); remaining draft material was retained under the two-fact import rule, without independent replication. Full text is unavailable for this edition: its first-page copying notice states "For all other uses, contact the owner/author(s).". No full-text reproduction made.

## Who is behind it

CMU and Google network researchers; measurement expertise, with a platform-affiliated coauthor.

## Facts

- January 1–April 18, 2022 supplies 54-day prewar/wartime windows around February 24, plus matching 2021 baselines (§3, pp. 2–3: "54 days"). Table 2 selects 1,000 highest-test-count connections separately per period: mean IP paths rise 3.281→4.284, versus 2.175→2.172 in 2021 (p. 5: "top-1000"). As of 2026-10-15; original source account/analysis. ^f1
- A persistent subset requires ≥10 tests in each period. More paths correlate with lower throughput and higher loss (Appendix D, p. 11: "at least ten tests"); this is association, not demonstrated causation. As of 2026-10-15; original source account/analysis. ^f2

## Views

Authors interpret alternative routing as resilience (§5.1). This supports adaptation among observed connections, not physically independent backups, restored quality or population-wide availability. ^v1

## Summary

Using user-initiated NDT tests before and during the opening 54 days of the 2022 invasion, the study examines performance degradation alongside changing IP routes. Route diversity rises among tested endpoint pairs, but excluded disconnected users and observational associations limit claims about independent backups, restored quality or population-wide availability.

## Key numbers

54-day comparison windows; top-1,000 connection mean IP paths 3.281 → 4.284 in 2022 versus 2.175 → 2.172 in 2021 (Table 2; f1).

## Methods and limits

User-initiated NDT speed tests observe only functioning connections (§3: “currently functional”). Self-selection, displacement and geolocation complicate comparison. IP-sequence counts are imperfect failure proxies; router aliases remain unresolved. Different cohort definitions must not be merged. Selected main-text and Appendix D passages checked; graphs not visually inspected. No recovery-time or current-network inference.
