---
type: source
kind: post
title: "Code Orange: Fail Small — our resilience plan following recent incidents"
author: ["Knecht, Dane"]
issued: 2025-12-19
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/fail-small-resilience-plan/"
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

# Code Orange: Fail Small — our resilience plan following recent incidents

**Provenance.** Provider plan found through Cloudflare’s Code Orange index; complete article read in fetch-source text.

**Who is behind it.** Cloudflare CTO Dane Knecht proposes changes to his own platform; customer-trust and vendor interests.

## Facts
- The plan targets configuration rollout, failure handling and emergency access: “three main areas” (opening). As of 2025-12-19; original provider programme description. ^f1
- Quicksilver reaches “90% of servers” within seconds; unlike binaries, configuration lacked graduated release gates (configuration section). Same date; provider account. ^f2

## Views
- Knecht promises health-mediated configuration deployment, reviewed failure defaults, and emergency access by end-Q1 2026 (“When will we be done?”). He proposes automatic rollback and more frequent access exercises; outcomes remain prospective. ^v1

## Summary
Cloudflare attributes both recent outages to rapid configuration propagation. The programme adds staged, monitored releases; reviews interfaces to stop one product’s failures spreading; and removes authentication/recovery cycles. Knecht describes these as incremental work, with continuing dependency reviews.

## Key numbers
- End-Q1 2026: programme target, not completion evidence.
- 90%: server-propagation population (f2).

## Methods and limits
Engineering plan; no published test results or completion register.
