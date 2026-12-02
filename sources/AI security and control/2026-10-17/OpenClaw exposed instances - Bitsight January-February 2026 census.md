---
type: "source"
kind: "post"
title: "OpenClaw🦞 (ex-Moltbot (ex-Clawdbot)): The AI Butler With Its Claws On The Keys To Your Kingdom"
author: ["Cruz, João"]
issued: "2026-02-09"
publisher: "Bitsight"
link: "https://www.bitsight.com/blog/openclaw-ai-security-risks-exposed-instances"
tier: 2
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# OpenClaw🦞 (ex-Moltbot (ex-Clawdbot)): The AI Butler With Its Claws On The Keys To Your Kingdom

**Provenance.** Original internet-exposure research and lab demonstrations, found via OpenClaw exposure searches. Parallel reader and parent checked the fetched original, including scanning methods and lab-only scope.

**Who is behind it.** Bitsight principal security researcher; publisher sells exposure-management services. Promotional language and social anecdotes are not measurements.

## Facts

- Daily probes on default port 18789/tcp, January 27–February 8, cumulatively found "more than 30,000 instances" across OpenClaw and earlier names (Key takeaways/Internet exposure). As of February 8, 2026; original census, not simultaneous installations or confirmed compromises. ^f1
- The first OpenClaw release removed auth mode none; its earlier variants allowed it. In the researcher's own setup a one-character password/token was accepted (authentication discussion). Quote: "no enforced policy around password or token complexity". As of February 9; original lab observation, not a surveyed configuration fraction. ^f2
- Command execution and credential-retrieval screenshots came from owned instances: "our own OpenClaw instance" (Security implications notes). Same date; laboratory demonstration, not exploitation of scanned third parties. ^f3

## Views

- Cruz recommends local-only access or protected remote access rather than exposing the gateway publicly; this follows from its delegated tool and integration reach (Conclusion). ^v1

## Summary

This measures exposed services, not an outbreak count. A slower historical scan and the daily targeted snapshots have different coverage. Public reachability did not establish absence of authentication. The lab demonstrated why gateway access matters, but production damage and permissions in the scanned population were not tested.

## Key numbers

- Over 30,000 distinct cumulative observations; January 27–February 8; port 18789/tcp (f1).

## Methods and limits

- No identified victims, agent builds, runtime approval flags, sandbox prevalence, or controlled containment comparison. Bind mode and reverse-proxy examples describe possible exposure routes, not measured population causes.
