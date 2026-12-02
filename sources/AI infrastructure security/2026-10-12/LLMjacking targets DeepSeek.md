---
type: source
kind: post
title: "LLMjacking targets DeepSeek"
author: ["Sysdig Threat Research Team"]
issued: 2025-02-07
publisher: "Sysdig"
link: "https://www.sysdig.com/blog/llmjacking-targets-deepseek"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# LLMjacking targets DeepSeek

**Provenance.** Primary investigation found through the Sysdig series. Read proxy counters, price interpretation and methods; appendix cost estimates were also checked. Full text: LLMjacking targets DeepSeek - Full text.

**Who is behind it.** Sysdig's threat-research team, a security vendor. Some keys are described as likely stolen. Appendix monthly estimates were generated with ChatGPT and are not retained as evidence.

## Facts

- One resale proxy advertised: "A 30-day access token costs the user $30." (LLMjacking and OpenAI Reverse Proxy). As of 2025-02-07; original storefront observation, not a purchase. ^f1
- Its displayed snapshot recorded 2.213 billion tokens, 132,651 prompts and 395,555 seconds since reboot; exact counter: "tookens": "2.213b ($21868.20)" (same section). Same date; original proxy-reported counters. ^f2
- Sysdig located "over 20 ORP proxies" (Communities). Same date; original selected discoveries. ^f3

## Views

- Sysdig interprets pooled keys and resale as shifting inference costs onto victims (Conclusion); qualitative judgment, without a market-size estimate. ^v1

## Summary

The observed proxy pooled access across providers. Its $21,868 display assumes all tokens receive input pricing; Sysdig's $49,595.83 alternative assumes averaged input/output prices. Neither is a verified invoice.

**Library interpretation.** This is the most useful quantity found for a theft market because it records aggregate token use over a defined counter interval. It supports a substantial hosted-inference route at a low advertised access price. It does not show that one purchaser received the whole pool, that every key was stolen, or that all advertised models remained available. Access price, delivered service, operator revenue and victim costs should remain separate variables.

The agent scenario changes materially if a stolen API entitlement can sustain planning and software execution through an external controller: payment checks are then attached to the victim account, while the controller uses existing hosted models. That still differs from preserving the original rogue model. If survival requires its particular weights, memory or capabilities, this proxy does not establish that dependency can be replaced. A proper acquisition evaluation would test working calls, rate limits and longevity after revocation rather than treating a storefront as guaranteed compute.

## Key numbers

- From ^f2: 4.578 days; calculated approximately 5,595 aggregate input-plus-output tokens/second, or 483 million/day. These are mixed-model proxy averages.
- Counter values and both price interpretations appear in LLMjacking and OpenAI Reverse Proxy; no GPU conversion is justified.

## Methods and limits

Honeypot leads and exposed dashboard snapshots; counters reset on reboot. Unknown token split, independently unreconciled usage, and incomplete market coverage.
