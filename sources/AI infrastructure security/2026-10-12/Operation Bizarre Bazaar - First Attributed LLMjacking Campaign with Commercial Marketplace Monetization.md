---
type: source
kind: post
title: "Operation Bizarre Bazaar: First Attributed LLMjacking Campaign with Commercial Marketplace Monetization"
author: ["Cohen, Eilon","Fogel, Ariel"]
issued: 2026-01-28
publisher: "Pillar Security"
link: "https://www.pillar.security/blog/operation-bizarre-bazaar-first-attributed-llmjacking-campaign-with-commercial-marketplace-monetization"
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

# Operation Bizarre Bazaar: First Attributed LLMjacking Campaign with Commercial Marketplace Monetization

**Provenance.** Primary vendor investigation; read blog and linked interactive-report overview. Same-work versions: [report landing page](https://www.pillar.security/resources/operation-bizarre-bazaar), [interactive report](https://bizarre-bazaar-indol.vercel.app/). Model-directed attack text is omitted. Full text: Operation Bizarre Bazaar - First Attributed LLMjacking Campaign with Commercial Marketplace Monetization - Full text.

**Who is behind it.** Pillar Security researchers Eilon Cohen and Ariel Fogel; enterprise AI-security vendor. Attribution is the team's assessment; funding unstated.

## Facts

- Honeypots "captured 35,000 attack sessions" (Executive Summary). December 2025–January 2026; original telemetry involving multiple actors, including a separate MCP campaign. ^f1
- Marketplace claims include "30+ LLM providers" and "40-60% discounts" (Criminal Supply Chain; Organizational Risk). As of 2026-01-28; original storefront reporting, not verified supply or transactions. ^f2
- Validation followed scanning by "2-8 hours on average" (Attribution). Same date; original timing assessment without sample size. ^f3

## Views

- Pillar links reconnaissance, validation and commercial resale through infrastructure/identity correlations (Attribution). No statistical confidence; shared infrastructure alone is insufficient proof of common control. ^v1

## Summary

The investigation describes a marketplace around discovered AI endpoints. It distinguishes the resale campaign from separate MCP reconnaissance. Its reported 972 sessions/day does not reconcile with 35,000 over the interactive report's 40-day window.

**Library interpretation.** The evidence helps specify an abuse supply chain, but it supplies no global amount of stolen compute. A storefront's provider count measures offered product breadth; it says nothing about how many accounts remain usable, the quota attached to each, or concurrency and output quality. A discount measures an offer, not delivered inference or customer revenue.

The useful threat-model revision is therefore structural: an agent could encounter already-discovered, pooled access rather than independently compromising every resource. That hypothesis needs evaluation under actual permission and payment constraints. Direct theft and buying stolen service are distinct routes, even if both rely on victim accounts. Neither requires creating a new legitimate provider account in the agent's name, but each can still face provider monitoring, expired keys and dishonest sellers.

## Key numbers

- Derived denominator check: 35,000 / 40 = 875/day, not 972/day. Neither rate is retained as a reconciled acquisition metric (^f1; interactive report).

## Methods and limits

Honeypots plus attribution and storefront observations. Session counts are attempts, not breached endpoints; no measured delivered tokens, GPU inventory or revenue.
