---
type: topic
title: "Web crawler and automated-request traffic measurement"
areas: ["Epistemics and persuasion"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Web crawler and automated-request traffic measurement

**Scope.** Provider telemetry about web requests, bots and AI crawlers: classification, content types, observation windows and denominator changes. [[Social bot prevalence and detection]] covers social accounts and posting activity; [[AI news sourcing and information-ecosystem effects]] covers publisher referrals, crawler burdens and content incentives. [[Web content access and AI training-data licensing]] hold the narrower source groups.

## Overview

- **Thales/Imperva report rising automation in their observed network.** Annual shares are 49.6% in 2023, 51% in 2024 and 53% in 2025; blocked bad-bot request totals have separate denominators. These vendor-network estimates are not shares of people, social accounts or AI-written content. [Imperva 2024 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/2024%20Imperva%20Bad%20Bot%20Report.md), [Imperva 2025 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/2025%20Imperva%20Bad%20Bot%20Report.md), [Thales 2026 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/2026%20Thales%20Bad%20Bot%20Report.md).
- **AI shares depend on both classification and content type.** Cloudflare reports 4.2% average AI-bot HTML requests in its 2025 review, separately identifying dual-purpose Googlebot; its later 52% training-crawler measure concerns purpose-identified crawler requests. [Belson/Cloudflare 2025 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Cloudflare%20Radar%202025%20Year%20in%20Review.md), [Cloudflare 2026 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Cloudflare%20Content%20Independence%20Day%20-%20One%20year%20on.md).
- **A score labels a request and may change with the model.** Cloudflare Radar's bot/human score bands and uncomputed zero category do not establish a census of operators or people; classification changes qualify time comparisons. [Cloudflare methodology f1–f3, v1](../sources/Epistemics%20and%20persuasion/2026-10-18/Cloudflare%20Radar%20bot%20classes%20and%20request%20scoring.md).

## Facts

### Automation in network samples

- Imperva reports 49.6% automated traffic for 2023, including 32% bad bots and 17.6% good bots, across its application-layer network spanning thousands of domains. Nearly six trillion blocked bad-bot requests are a separate denominator. Four months with bot majorities do not make the annual share a majority. [Imperva 2024 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/2024%20Imperva%20Bad%20Bot%20Report.md).
- Imperva estimates 51% automation and 37% bad bots in observed 2024 traffic. Thirteen trillion blocked bad-bot requests are not the total-traffic denominator; apparent crawler identities can be impersonated. [Imperva 2025 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/2025%20Imperva%20Bad%20Bot%20Report.md).
- Thales estimates 53% automated observed traffic for 2025, comprising 40% bad bots and 13% benign automation. Its 17.2 trillion blocked requests have another denominator; expanded AI-bot detection coverage during the year qualifies a two-to-twenty-five-million daily growth comparison. [Thales 2026 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/2026%20Thales%20Bad%20Bot%20Report.md).

### AI crawlers and HTML-specific observations

- Cloudflare's 2025 review gives average AI-bot HTML requests of 4.2%, range 2.4–6.4%, separating dual-purpose Googlebot at 4.5%. A 2 December endpoint of 47% human/44% non-AI-bot HTML traffic is neither an annual average nor an all-content share. [Belson/Cloudflare 2025 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Cloudflare%20Radar%202025%20Year%20in%20Review.md).
- Cloudflare's July 2026 post claims over 50% of Internet traffic became nonhuman without a precise content-type/date/aggregation definition for the headline. Its separate AI-training share reaches 52% of purpose-identified crawler requests in June 2026 versus 22% in spring 2025; that restricted denominator is not all requests. [Cloudflare 2026 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Cloudflare%20Content%20Independence%20Day%20-%20One%20year%20on.md).

- Cloudflare’s June 19–26, 2025 crawl/referral example ranges from Anthropic 70,900:1 to Mistral .1:1, counting associated HTML crawler requests per observed HTML Referer request; missing native-app referrals may inflate ratios, which are not unique pages, people or click probabilities ([Belson and Rhea 2025 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Cloudflare%20crawl-to-referral%20ratio%20-%20Definition%20and%20June%202025%20sample.md)).
- Cloudflare reports first-week-August 2025 News/Publications crawl/referral request ratios of 2,500:1 Anthropic, 152:1 OpenAI and 32.7:1 Perplexity, below corresponding whole-network ratios; manually curated industry sets and request-based definitions prevent interpreting these as click-through rates ([Belson 2025 f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Cloudflare%20industry%20crawl-to-referral%20ratios%20-%20August%202025.md)).

### Score semantics and comparison limits

- Cloudflare Radar labels scores 1–29 as bot and 30–99 as likely human; zero means uncomputed. The measured unit remains a request even if sessions contribute features, and model revisions can affect comparability. [Cloudflare methodology f1–f3, v1](../sources/Epistemics%20and%20persuasion/2026-10-18/Cloudflare%20Radar%20bot%20classes%20and%20request%20scoring.md).

## Views

- Imperva attributes growth partly to AI-driven activity; that is the security vendor's causal interpretation rather than an isolated effect estimate. [Imperva 2025 v1–v2](../sources/Epistemics%20and%20persuasion/2026-10-18/2025%20Imperva%20Bad%20Bot%20Report.md).
- Cloudflare argues shrinking referral exchange requires stronger access controls, attribution and licensing; those are the vendor's business/policy positions. [Cloudflare 2026 v1](../sources/Epistemics%20and%20persuasion/2026-10-18/Cloudflare%20Content%20Independence%20Day%20-%20One%20year%20on.md), [Belson/Cloudflare 2025 v1](../sources/Epistemics%20and%20persuasion/2026-10-18/Cloudflare%20Radar%202025%20Year%20in%20Review.md).

## Contradictions

- Different network coverage, score definitions, content types, crawler-purpose classification and time windows prevent treating these figures as a single common global automation series. [Imperva 2024 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/2024%20Imperva%20Bad%20Bot%20Report.md), [Thales 2026 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/2026%20Thales%20Bad%20Bot%20Report.md), [Cloudflare methodology f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Cloudflare%20Radar%20bot%20classes%20and%20request%20scoring.md), [Belson/Cloudflare f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Cloudflare%20Radar%202025%20Year%20in%20Review.md).

## Key numbers

- Thales's 53% of observed traffic, Cloudflare's 4.2% AI-bot HTML requests and 52% AI-training share of identified crawlers refer to different populations. [Thales 2026 f1](../sources/Epistemics%20and%20persuasion/2026-10-18/2026%20Thales%20Bad%20Bot%20Report.md), [Belson/Cloudflare f1](../sources/Epistemics%20and%20persuasion/2026-10-18/Cloudflare%20Radar%202025%20Year%20in%20Review.md), [Cloudflare 2026 f2](../sources/Epistemics%20and%20persuasion/2026-10-18/Cloudflare%20Content%20Independence%20Day%20-%20One%20year%20on.md).

## Open questions

## Gaps

- Independent reproducible calibration, matched provider/network panels, stable-purpose taxonomy and measures connecting request volume to unique readers or social actors.

## Sources
- [2025 Imperva Bad Bot Report: The Rapid Rise of Bots and the Unseen Risk for Business](../sources/Epistemics%20and%20persuasion/2026-10-18/2025%20Imperva%20Bad%20Bot%20Report.md) · tier 1 · report · 2025

- [2024 Imperva Bad Bot Report](../sources/Epistemics%20and%20persuasion/2026-10-18/2024%20Imperva%20Bad%20Bot%20Report.md) · tier 2 · report · 2024
- [2026 Thales Bad Bot Report: Bad Bots in the Agentic Age](../sources/Epistemics%20and%20persuasion/2026-10-18/2026%20Thales%20Bad%20Bot%20Report.md) · tier 2 · report · 2026
- [Content Independence Day, one year on: building the business model for the agentic Internet](../sources/Epistemics%20and%20persuasion/2026-10-18/Cloudflare%20Content%20Independence%20Day%20-%20One%20year%20on.md) · tier 3 · post · 2026
- [The 2025 Cloudflare Radar Year in Review: The rise of AI, post-quantum, and record-breaking DDoS attacks](../sources/Epistemics%20and%20persuasion/2026-10-18/Cloudflare%20Radar%202025%20Year%20in%20Review.md) · tier 2 · post · 2025
- [Bot classes — Cloudflare Radar docs](../sources/Epistemics%20and%20persuasion/2026-10-18/Cloudflare%20Radar%20bot%20classes%20and%20request%20scoring.md) · tier 2 · webpage
- [The crawl before the fall… of referrals: understanding AI’s impact on content providers](../sources/Epistemics%20and%20persuasion/2026-10-19/Cloudflare%20crawl-to-referral%20ratio%20-%20Definition%20and%20June%202025%20sample.md) · tier 2 · post · 2025
- [A deeper look at AI crawlers: breaking down traffic by purpose and industry](../sources/Epistemics%20and%20persuasion/2026-10-19/Cloudflare%20industry%20crawl-to-referral%20ratios%20-%20August%202025.md) · tier 3 · post · 2025
