---
type: source
kind: webpage
title: "Rate limits"
author: ["Anthropic"]
publisher: "Claude Platform documentation"
link: "https://platform.claude.com/docs/en/api/rate-limits"
accessed: 2026-10-19
tier: 1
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

**Provenance.** Official Claude API documentation, accessed 2026-10-19; read spending caps, customer limits and workspace boundaries.

**Who is behind it.** Anthropic describes its own service. No enforcement test or maximum-lag measurement is supplied.

## Facts

- The Spend limits table lists Start $500, Build $1,000 and Scale $200,000 per calendar month; Custom has "no monthly spend cap". HTML rows/columns checked. As of access; original USD amounts. ^f1
- Tier-cap exhaustion pauses API use until "00:00 UTC on the first day of the next month" unless raised (Reaching your spend cap). As of access; original; HTTP 429. ^f2
- A customer-set lower limit instead returns "HTTP 400" (Setting your own spend limit). As of access; original distinction. ^f3

## Views

- Anthropic presents lower customer/workspace limits as protection from overuse. ^v1

## Summary

Tier caps and customer-selected caps have different error behavior. Tier exhaustion has an enforced_spend_limit_reached code and no retry-after header; retrying cannot restore access. Customer limits can be raised or removed. Claude Code workspace enforcement has an additional documented 429 exception.

## Methods and limits

Documentation promises rejection but gives no numeric cost-accounting latency or overshoot distribution.
