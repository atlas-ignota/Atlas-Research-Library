---
type: "source"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Web content access and AI training-data licensing"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "post"
title: "Introducing pay per crawl: Enabling content owners to charge AI crawlers for access"
author: ["Allen, Will","Newton, Simon"]
issued: "2025-07-01"
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/introducing-pay-per-crawl/"
tier: 2
---

# Introducing pay per crawl: Enabling content owners to charge AI crawlers for access

**Provenance.** Read the original technical launch: settings, authentication, HTTP responses and settlement.

**Who is behind it.** Cloudflare product authors describe a service making Cloudflare merchant of record. Authoritative about design; promotional about benefits.

## Facts
- Launch: "in private beta" (Introducing pay per crawl), with Allow, Charge and Block and a "flat, per-request price" (Publisher controls and pricing). Original design as of July 1, 2025. ^f1
- Charge for a crawler lacking a billing relationship is the "functional equivalent of a network level block" (Publisher controls and pricing). No content returns; a price offer is not a transaction. Original design. ^f2
- Settlement requires authenticated payment intent and an "HTTP 200-level response with a crawler-charged header" (Financial settlement). Cloudflare aggregates events, charges crawlers and pays publishers. No transaction count, paying buyer, amount or payout is reported. Original design. ^f3

## Views
- Authors propose paid crawler access to fund content and anticipate richer licensing and agent markets. Product expectations, not demonstrated effects. ^v1

## Summary
The scheme adds a configured charge between free access and refusal. Signed crawler identity and price-intent headers support billing; successful paid delivery is the designed accounting event. Existing security rules run first.

The article establishes a technical mechanism and a private beta. It does not establish actual licences sold, payments earned or effects on open availability.

## Key numbers
- No measured adoption, payment or availability quantity.

## Methods and limits
Product specification, not a sampled evaluation. A price challenge, refused request, charged response and cash settlement are separate events.
