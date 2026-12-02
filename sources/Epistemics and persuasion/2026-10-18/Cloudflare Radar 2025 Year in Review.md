---
type: "source"
kind: "post"
title: "The 2025 Cloudflare Radar Year in Review: The rise of AI, post-quantum, and record-breaking DDoS attacks"
author: ["Belson, David"]
issued: "2025-12-15"
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/radar-2025-year-in-review/"
tier: 2
accessed: "2026-10-18"
areas: ["Epistemics and persuasion", "Cyber and infrastructure resilience"]
topics: ["AI news sourcing and information-ecosystem effects", "Web crawler and automated-request traffic measurement"]
found-by: "codex-2"
written-by: "gpt-6.1-sol"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The 2025 Cloudflare Radar Year in Review: The rise of AI, post-quantum, and record-breaking DDoS attacks

**Provenance.** Original annual network analysis by Cloudflare; found through Radar searches. Read introduction and bot/AI request sections in fetched HTML. The stated data window is January 1–December 2, 2025, despite shorthand references to the year throughout the post.

**Who is behind it.** David Belson writes for Cloudflare using its customer-network data. Cloudflare sells CDN, security and AI-crawler controls. Large network visibility does not make its customer base a random sample of the web.

## Facts
- AI bots averaged 4.2% of "HTML requests" in the observation window, varying 2.4–6.4%; Googlebot is separately reported at 4.5% (section on HTML request traffic). Original telemetry. ^f1
- The post separates Googlebot because it "is dual-purpose" and warns that Radar ordinarily analyzes "all content types" (same section). The HTML-only share and all-request bot share have different denominators. ^f2
- On December 2, 2025, humans generated 47% and non-AI bots 44% of HTML requests (same section); the prose says "human traffic generated 47%". These are endpoint shares, not annual averages or unique sessions. Original estimate. ^f3

## Views
- Cloudflare frames crawling without corresponding referrals as a problem for content owners; this is the vendor's interpretation of request and referral patterns. ^v1

## Summary
The report supplies an AI-specific request baseline and expressly distinguishes a content-type restriction from the public Radar aggregate. Neither its AI category nor Googlebot's mixed purpose establishes how much traffic is malicious or how much social content is machine-written. The reporting period also stops before December ends. Cloudflare's classification and customer composition limit generalization; no account prevalence is measured.

## Key numbers
- 2025 through December 2: AI bots 4.2%, Googlebot 4.5% of HTML requests (f1). December 2: human 47%, non-AI 44% (f3).

## Methods and limits
The values come from prose, not reconstructed charts. Retain category boundaries and the window when comparing with [[2025 Imperva Bad Bot Report]] or [[2026 Thales Bad Bot Report]].

## 2026-10-19 — codex-2 — gpt-6: routing-security measurements

**Provenance.** Read the fetched article's routing-security section and date-window explanation. This is an addition to the existing work; its original topics are retained.

**Who is behind it.** Cloudflare's own analysis of Radar routing data; the vendor advocates routing-security adoption.

### Facts
- Global valid IPv4 route share rose from 50% at the start of 2025, "growing to 53.9% by December 2" (Routing security section). As of 2025-12-02; original Radar analysis. This is route share, not networks filtering invalid announcements. ^c2-routing-f1
- The same endpoint had valid IPv6 route share "60.1%"; valid-route coverage of globally announced address space was IPv4 "48.5%" and IPv6 "61.6%" (same section). As of 2025-12-02; original analysis. Address-space and route-count shares have distinct denominators. ^c2-routing-f2

### Views
- Cloudflare argues that address-space coverage adds information because a large route can expose more addresses; that is potential address reach, not a measured traffic-volume share. ^c2-routing-v1

### Summary and limits
These measures document authorization coverage and its change through December 2, rather than a full calendar year. They establish neither how many networks reject invalid routes nor that all covered routes are immune to path forgery. No current October 2026 value is inferred from this historical series.
