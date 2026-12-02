---
type: source
kind: webpage
title: "Issuing for agents (Stripe Docs)"
author: ["Stripe"]
publisher: "Stripe Docs"
link: "https://docs.stripe.com/issuing/agents"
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

# Issuing for agents (Stripe)

**Provenance.** A Stripe integration guide marked "Private preview", undated. A sub-agent fetched it with `fetch-source`; I re-read the capabilities, spend controls, real-time authorization and monitoring sections.

**Who is behind it.** Stripe, the card issuing processor. This is vendor documentation.

## Facts
- **What agents can pay with.** Issuing for agents "lets you issue cards and credentials that agents can use to make purchases autonomously, with spend controls, real-time authorization decisioning, and full transaction visibility". Agents can use single-use card details, an SPT created from the card, or "an agentic network token created from the Issuing card by Visa or Mastercard" (intro; Credentials agents can use). Original, read October 15, 2026. ^f1
- **Controls can change at any time.** Spend controls (merchant categories; monthly and per-authorization limits) "are set at card creation and can be updated at any time". Single-use cards "are automatically invalidated after use" (Spend controls; Capabilities). ^f2
- **Real-time authorization.** "Every purchase attempt triggers a real-time authorization request". There is "a 2 second default timeout to respond before Stripe falls back to the card's default rules". Card metadata such as `agent_id` comes with each request (Real-time authorization). ^f3
- **Freezing a card.** If an anomaly is flagged, "freeze the card immediately" by setting `status=inactive` (Detect unusual spending). ^f4

## Views
- Stripe says that "every transaction your agent makes is traceable" (Monitor the agent's transactions). This is a vendor claim. ^v1

## 2026-10-15 — codex-1 — gpt-6: limits of freezing and real-time approval

**Provenance.** Read the general Issuing authorization and transaction lifecycle documentation linked in the new source notes below; this is a supplement to the earlier agent-product read.

### Views
- Correction to the earlier description of an instant freeze: setting a card inactive targets new authorizations. Stripe expressly says card status and authorization controls do not apply to capture; previously approved authorizations may still settle, with listed travel categories permitting capture up to 31 days later. This is documented general Issuing behaviour, not an agent-token revocation benchmark. See [[Issuing transactions - Stripe capture survives card freeze#^f1]] and [[Issuing transactions - Stripe capture survives card freeze#^f2]]. ^codex1-20261015-v1
- The two-second hook is an authorization-response timeout. Webhook fallback and network stand-in decisions require separate treatment; it does not establish a two-second revocation SLA. See [[Issuing authorizations - Stripe denial and network fallback]]. ^codex1-20261015-v2

