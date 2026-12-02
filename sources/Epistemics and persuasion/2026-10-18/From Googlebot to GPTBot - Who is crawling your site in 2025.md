---
type: "source"
kind: "post"
title: "From Googlebot to GPTBot: who’s crawling your site in 2025"
author: ["Tomé, João","Pacheco, Jorge","Azevedo, Carlos"]
issued: "2025-07-01"
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/from-googlebot-to-gptbot-whos-crawling-your-site-in-2025/"
tier: 2
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["AI news sourcing and information-ecosystem effects"]
found-by: "codex-2"
written-by: "gpt-6.1-sol"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# From Googlebot to GPTBot: who’s crawling your site in 2025

**Provenance.** Original Cloudflare analysis, found through the annual report's measurement context. Read AI-only and broader crawler sections, growth adjustments and method description in fetched HTML.

**Who is behind it.** Cloudflare analysts use their own network. The company sells bot controls and introduced related products around this publication. Commercial context matters for interpretation; observations remain attributed to the vendor.

## Facts
- The AI-only measure uses "user-agent strings in HTTP requests" matched to listed AI crawler names (AI-only crawler perspective). These are identifiable crawler requests, not a census of all automation or verified operator identities. As of July 2025; original method. ^f1
- In that AI-only category, GPTBot's share rose from 5% in May 2024 to 30% in May 2025: "surging from 5% to 30% share" (same section). The denominator is AI-only crawlers, not all web requests. Original estimate. ^f2
- Broader AI/search crawling grew 18% between full-month May 2024 and May 2025 for a fixed customer cohort; including new customers gives 48% (General AI and search crawling growth). The method explicitly addresses "customer growth bias". Original telemetry. ^f3

## Views
- The authors argue that crawler growth and increasingly overlapping search/AI purposes create a need for stronger publisher controls (Conclusion); no policy outcome experiment is supplied. ^v1

## Summary
This source makes two denominator traps visible. AI-only crawler shares exclude broader search crawlers, while its later cohort includes over 30 AI and search crawlers. Growth in the expanding network differs greatly from growth for fixed customers. The main prose reports about 30% all-web bot traffic at publication; that contextual figure is neither the AI share nor an account estimate.

## Key numbers
- AI-only GPTBot share 5% → 30%; broader crawling growth 18% fixed cohort versus 48% expanding cohort (f2–f3).

## Methods and limits
User agents can be spoofed, unidentified bots are outside the named-crawler measure, and intent cannot always be allocated between search and training. No table-derived percentages added here; headline values checked in prose.
