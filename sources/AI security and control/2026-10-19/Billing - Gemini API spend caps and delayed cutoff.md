---
type: source
kind: webpage
title: "Billing"
author: ["Google"]
publisher: "Google AI for Developers"
link: "https://ai.google.dev/gemini-api/docs/billing"
accessed: 2026-10-19
license: "CC BY 4.0; code samples Apache 2.0"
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

# Billing

**Provenance.** Official Gemini API guide, English edition updated 2026-09-28; read caps, tiers, prepay and negative balances.

**Who is behind it.** Google's own billing-control description, not an independent enforcement audit.

## Facts

- Experimental project caps allow overages during "around a 10 minute latency period" (Project spend caps). As of 2026-10-19; original processing caveat. Long-running batches/agent sessions can also overrun. ^f1
- Account tier caps are $250/$2,000/$20,000–$100,000 monthly for tiers 1/2/3; exceeding the aggregate pauses linked projects (Billing account tier spend caps, HTML rows checked). Quote: "maximum monthly spend limit". As of access; original USD ceilings. ^f2
- Caps exclude "Invoiced (or Offline)" accounts (Spend caps). As of access; original scope exception. ^f3
- Prepay cutoff can lag; excess becomes a "negative credit balance" (Why is my Prepay account credit balance negative?). As of access; original. ^f4

## Views

- Google offers project caps to allocate exposure within an account ceiling. ^v1

## Summary

Project caps and billing-account tier caps are distinct. Moving a project preserves its cap but resets accumulated spending. Prepay, auto-reload and account-tier progression add separate controls; payment thresholds do not themselves specify a financial stop.

## Methods and limits

No account tested. The page's immediate-stop prepay FAQ is qualified by its explicit negative-balance caveat.
