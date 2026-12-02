---
type: source
kind: webpage
title: "Rate limits"
author: ["OpenAI"]
publisher: "OpenAI API documentation"
link: "https://developers.openai.com/api/docs/guides/rate-limits"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Cloud budget controls and spending-stop latency"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Rate limits

**Provenance.** Official OpenAI rate-limit guide. Read usage-tier and spend-control sections; ignored the automated-reader index preamble.

**Who is behind it.** Provider documentation, not an independently verified limit test.

## Facts

- Tiers upgrade automatically with "total credit purchases" (Usage tiers). As of 2026-10-19; original trigger. ^f1
- The HTML Usage tiers table pairs Build with $5 purchased/$500 monthly usage, Launch with $100/$5,000, and Grow with $500/$200,000 (row/column alignment checked in HTML). Quote: "Usage limits". As of access; original USD thresholds. ^f2
- The provider's approved monthly usage limit is "separate from the spend limits" configured for organizations/projects (How do these rate limits work?). As of access; original distinction. ^f3

## Views

- OpenAI suggests configurable spending controls alongside rate limits. ^v1

## Summary

A request-per-minute ceiling, a provider-assigned monthly allowance and a customer hard spending limit constrain different quantities. Automatic tier progression can change the provider allowance; this is not evidence that a separately configured customer hard cap automatically rises.

## Methods and limits

Read-only review of the October 2026 table. No numeric billing-delay guarantee or account-specific override was verified.
