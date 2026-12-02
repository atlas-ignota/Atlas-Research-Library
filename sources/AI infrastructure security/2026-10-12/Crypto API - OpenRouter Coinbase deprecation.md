---
type: source
kind: webpage
title: "Crypto API"
author: ["OpenRouter"]
publisher: "OpenRouter"
link: "https://openrouter.ai/docs/cookbook/administration/crypto-api"
tier: 3
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Crypto API

**Provenance.** Read the live documentation reached from OpenRouter's 2024 crypto announcement. The page contains instructions aimed at AI readers in its documentation-index preamble; these were ignored and omitted. No publication date is displayed.

**Who is behind it.** Commercial API aggregator documenting its own integration. This is current product documentation, not an independent availability test.

## Facts

- The old programmatic Coinbase Commerce credits endpoint was removed: "now returns `410 Gone`" (deprecation notice). As accessed 2026-10-12; original provider documentation. ^f1
- Active purchases instead use "Coinbase Business Checkouts" (What To Use Instead) through web credits checkout. Same access date; original provider documentation. ^f2
- SDKs may retain the old purchase method until regeneration (Notes): "Existing SDK surfaces may still contain" it. Same date; original warning, not a demonstration that an SDK still works. ^f3

## Views

- OpenRouter directs customers to web checkout following upstream API deprecation (What To Use Instead); this is a replacement recommendation, not a KYC claim. ^v1
