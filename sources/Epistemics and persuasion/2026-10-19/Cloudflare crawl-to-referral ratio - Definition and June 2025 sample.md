---
type: "source"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Web crawler and automated-request traffic measurement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "post"
title: "The crawl before the fall… of referrals: understanding AI’s impact on content providers"
author: ["Belson, David","Rhea, Sam"]
issued: "2025-07-01"
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/ai-search-crawl-refer-ratio-on-radar/"
tier: 2
---

# The crawl before the fall… of referrals: understanding AI’s impact on content providers

**Provenance.** Read the original metric launch, its formula, example interval and referral filtering.

**Who is behind it.** Cloudflare uses its customer-network telemetry while promoting crawler controls and paid access. Its customer base is not a random web sample.

## Facts
- Numerator: HTML requests from platform-associated crawler identities, including training and user-action agents. Denominator: HTML requests with platform-associated Referer hostname (How does this measurement work?). It is "normalized to a single referral request" (Reviewing the ratios). Original definition, July 1, 2025. ^f1
- June 19–26, 2025 example: "Anthropic’s 70,900:1 down to Mistral’s 0.1:1" (Reviewing the ratios). Aggregate HTML crawl requests per observed HTML referral request, not unique pages, people or query click probability. Original telemetry. ^f2
- Native-app referrals can lack Referer, so calculations "may overstate the respective ratios" by an unknown amount (Reviewing the ratios). Google-ASN apparent prefetch is excluded from referrals (Patterns in referral traffic). Original methodology. ^f3

## Views
- Cloudflare argues the exchange weakens publication incentives; ratios alone identify neither revenue loss nor reduced production. ^v1

## Summary
The metric compares two visible request streams. The one-week Anthropic example needs its period, HTML-only scope and platform aggregation. Repeated requests need not represent different pages. Missing app referrers affect the denominator. A ratio change can result from crawls, referrals or both.

## Key numbers
- June 19–26: Anthropic 70,900:1, Mistral 0.1:1 (f2).

## Methods and limits
No sample size or uncertainty disclosed. Whole-network ratios cannot be applied directly to news; see [[Cloudflare industry crawl-to-referral ratios - August 2025]]. No paid-licence or availability outcome measured.
