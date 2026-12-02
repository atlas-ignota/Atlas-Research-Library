---
type: source
kind: post
title: "Cloudflare outage on December 5, 2025"
author: ["Knecht, Dane"]
issued: 2025-12-05
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/5-december-2025-outage/"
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

# Cloudflare outage on December 5, 2025

**Provenance.** Complete provider incident review read in fetch-source text, including its clarification of the internal WAF tool.

**Who is behind it.** Cloudflare CTO Dane Knecht describes his employer’s incident and unfinished repairs; authoritative operator account, reputational interest.

## Facts
- Disabling an internal WAF test tool through global configuration exposed an FL1 Lua nil-object bug; that path “does not perform gradual rollouts” (What happened). As of 2025-12-05; original. ^f1
- Impact covered “approximately 28% of all HTTP traffic” from 08:47–09:12 UTC; FL2 and China-network traffic were unaffected (opening; What happened). Same date; provider measurements, traffic denominator. ^f2
- November’s proposed safeguards were unfinished: “we have not finished deploying them yet” (changes section). Same date; explicit provider status. ^f3

## Views
- Knecht says completed safeguards would have helped contain this incident. He proposes rollout/version controls, emergency access and configurable failure defaults; delivery remains prospective. ^v1

## Summary
The initial body-buffer increase used gradual release; disabling the incompatible test tool used the faster global path. A killswitch skipped execution but result handling assumed the skipped object existed.

## Key numbers
- 25 minutes; 28% of HTTP traffic (f2).

## Methods and limits
Provider review; no independent repair test.
