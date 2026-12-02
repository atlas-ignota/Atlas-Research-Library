---
type: source
kind: article
title: "Agentic token framework: Driving trusted AI transactions"
author: ["Fourez, Pablo", "Mastercard"]
issued: 2025-10-14
publisher: "Mastercard (News and trends, Stories)"
link: "https://www.mastercard.com/global/en/news-and-trends/stories/2025/agentic-commerce-framework.html"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Agentic token framework: Mastercard Agent Pay Acceptance Framework

**Provenance.** A Mastercard corporate story dated October 14, 2025, written by its Chief Digital Officer, Pablo Fourez. Read with `fetch-source`. It introduces the Agent Pay Acceptance Framework. The linked developer page (developer.mastercard.com, Agent Pay use case) returned only a shell ("Mastercard Developers") to `fetch-source`, so the framework's technical documents were not read.

**Who is behind it.** Mastercard; this is promotional corporate communication. The library holds a separate pilot announcement ([[Mastercard completes Moldova agent payment pilot (2026)]]) and the co-developed [[Verifiable Intent - Agent authorization and security model]].

## Facts
- **Agents registered first.** The framework "begins by registering and verifying AI agents before they are permitted to transact on the Mastercard network. Each agent is uniquely identified and then enabled to initiate transactions using agentic tokens" (Registering and enabling AI agents). Original programme description, as of October 14, 2025. ^f1
- **Recognition at the CDN.** Merchants recognise agents by implementing "the emerging Web Bot Auth standard ... at the Content Delivery Network (CDN) layer", so that "Mastercard-approved agents can transact with them while blocking untrusted traffic". Agents then submit "a Dynamic Token Verification Code — an agentic token formatted for standard card payment fields" (Enabling merchants). ^f2
- **Data elements.** The framework lists "Purchase intent data ... including cart contents, transaction limits and validity windows" and agentic tokens that "enable programmable transaction-level controls" (data elements list). ^f3

## Views
- Mastercard claims agentic tokens "ensure every transaction is both traceable and authenticated" (Registering section). This is vendor marketing with no evidence. The story describes no mechanism for token suspension or revocation. ^v1

## 2026-10-15 — codex-1 — gpt-6: underlying token controls and stronger KYA description

**Provenance.** Followed the earlier technical-documentation lead. The linked Agent Pay developer route returned an application shell/404; current general Checkout Solutions Markdown and OpenAPI specifications were accessible.

### Views
- [[Mastercard Digital Enablement API - token lifecycle v1.4.4]] and [[Mastercard Checkout Solutions Card API - deleteCard v1.0.0]] provide concrete suspension/deletion operations for general tokens; [[Manage Tokens - Mastercard network deletion versus local deletion]] distinguishes network deletion from a local purge. These do not establish the Agent Pay-specific registered-agent revocation cascade or an in-flight payment cutoff. ^codex1-20261015-v1
- [[Mastercard Rules June 2026 - token requestor screening and suspension]] adds role-specific business screening, monitoring and exclusion powers. [[Get ready for AI-powered shopping experiences - Mastercard KYA roadmap]] explicitly claims identification of the human/organization controlling an agent and consumer revocation at any time. The latter is a programme promise with no timing measurement or user-facing revoke specification. ^codex1-20261015-v2

