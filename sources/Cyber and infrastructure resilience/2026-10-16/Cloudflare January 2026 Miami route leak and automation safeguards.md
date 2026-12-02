---
type: source
kind: post
title: "Route leak incident on January 22, 2026"
author: ["Herdes, Bryton","Strickx, Tom"]
issued: 2026-01-23
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/route-leak-incident-january-22-2026/"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Route leak incident on January 22, 2026

**Provenance.** Complete provider review read in fetch-source text, found through Cloudflare’s postmortem index.

**Who is behind it.** Cloudflare networking authors explain their employer’s routing automation; operator access, reputational interest.

## Facts
- An automated policy change removed a prefix restriction and exported internal IPv6 routes to Miami peers/providers: “only affected IPv6 traffic” (opening; configuration error). As of 2026-01-23; original. ^f1
- The leak ran 20:25–20:50 UTC; peak discarded non-customer traffic was “around 12Gbps” (timeline; impact). Same date; provider measurements. ^f2
- Cloudflare calls the mechanism “very similar to the outage we experienced in 2020” (configuration error), linking its [2020 review](https://blog.cloudflare.com/cloudflare-outage-on-july-17-2020/). Same date; provider’s recurrence comparison; earlier work not reread here. ^f3

## Views
- Authors propose automation patches, explicit export rejections, CI/CD checks for empty policies and better detection; vendor BGP-role implementation validation remains preparatory (Follow-ups). ^v1

## Summary
A deliberately narrow maintenance change produced a permissive route policy. The review describes containment and validation work but does not report that the 2025 Code Orange configuration safeguards were deployed or tested.

## Key numbers
- 25 minutes; approximately 12 Gbps (f2).

## Methods and limits
Provider chronology and routing examples; distinct from the Bot Management file failure.
