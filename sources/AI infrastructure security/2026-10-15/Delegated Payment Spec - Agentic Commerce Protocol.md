---
type: source
kind: standard
title: "Delegated Payment Spec (Agentic Commerce Protocol)"
author: ["OpenAI"]
publisher: "OpenAI Developers"
link: "https://developers.openai.com/commerce/specs/payment"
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

# Delegated Payment Spec (Agentic Commerce Protocol)

**Provenance.** OpenAI's page for the Agentic Commerce Protocol's (ACP) delegated-payment endpoint, undated. The example `API-Version` header is 2025-09-29. Read with `fetch-source` on October 15, 2026. ACP is co-developed with Stripe; its specification repository is github.com/agentic-commerce-protocol (cited in [[A Formal Analysis of Agent Payment Protocols]]).

**Who is behind it.** OpenAI, which runs Instant Checkout in ChatGPT and decides who joins: "Instant Checkout in ChatGPT is currently available to approved partners". This is vendor documentation.

## Facts
- **Who may integrate.** Direct integration "is only for PSPs or PCI DSS level 1 merchants using their own vaults. For others, Stripe's Shared Payment Token is the first Delegated Payment Spec-compatible implementation" (Who is this spec for?). Original, read October 15, 2026. ^f1
- **Single use, capped and expiring.** "The delegated payment is single-use and set with allowances". The token "is restricted by the delegated payment's max amount and expiry" (How it works; Key points). The `allowance` object requires `reason` (only `"one_time"`), `max_amount`, `currency`, `checkout_session_id`, `merchant_id` and `expires_at` (Allowance table). ^f2
- **Merchants carry the payment risk.** "OpenAI is not the merchant of record." "Settlement, refunds, chargebacks, and compliance remain with the merchant and their PSP" (Key points). ^f3
- **Risk signals required.** The request must include `risk_signals`, a list of risk signal objects; the example type is `card_testing` (Request table). ^f4
- **No revocation in the spec.** The spec defines no revocation endpoint; withdrawal of authority rests on single use plus expiry. This is based on the endpoints on the page read (only `POST /agentic_commerce/delegate_payment`). ^f5

## Views
- OpenAI claims credentials "are narrowly scoped and cannot be used outside the defined limits of the user-approved purchase" (Key points). The formal analysis disputes how fully this binding holds (ACP known case: token "not rebound to its complete allowance at transaction time"; ACP-14 MCP idempotency; ACP-18 optional signatures). ^v1
