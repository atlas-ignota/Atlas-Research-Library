---
type: source
kind: webpage
title: "Shared payment tokens (Stripe Docs, Agentic commerce: Sellers and Agents variants)"
author: ["Stripe"]
publisher: "Stripe Docs"
link: "https://docs.stripe.com/agentic-commerce/concepts/shared-payment-tokens"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent identity, delegation and accountable gateways"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Shared payment tokens (Stripe agentic commerce)

**Provenance.** Stripe's developer page on shared payment tokens (SPTs), marked "Public preview" and using API version `2026-09-30.preview`. On October 15, 2026 I read the Sellers variant (HTML) and the [Agents variant](https://docs.stripe.com/agentic-commerce/concepts/shared-payment-tokens.md?agent-seller=agent) (Markdown) with `fetch-source`. I also read the API reference entry ["Revoke a SharedPaymentIssuedToken"](https://docs.stripe.com/api/shared-payment/issued-token/revoke) via WebFetch, so its wording is a tool rendering. Found while tracing Stripe's agentic-payment programme. OpenAI's [[Delegated Payment Spec - Agentic Commerce Protocol]] names SPTs as its first compatible implementation.

**Who is behind it.** Stripe, which operates the token service, the seller accounts and the agent accounts. This is vendor documentation for a preview product, and the terms of service apply ("Stripe agentic commerce agent services preview"). There is no independent evaluation.

## Facts
- **What an SPT is.** SPTs "grant sellers scoped access to customers' payment methods for agent-initiated purchases". They are available in the US, Canada and selected European countries (intro). An SPT is "a scoped grant to use the customer's payment method. The agent grants SPTs to your Stripe profile, each with usage and expiration limits" (Sellers). Original, as read October 15, 2026. ^f1
- **Who issues and who receives.** The agent business issues a `SharedPaymentIssuedToken` "using your customer's payment method and the seller's Stripe profile", with usage limits for currency, maximum amount and expiration window. Passing `network_business_profile` makes sure "the SPT is granted to the correct party" (Agents, Issue a shared payment token). Original. ^f2
- **Revocation by the agent business.** "Revoke the SPT at any time to prevent the seller from using it to create a payment" (Agents, Revoke an SPT), via `POST /v1/shared_payment/issued_tokens/{id}/revoke`. Sellers "can't create a payment with a revoked SPT" (webhooks section). The revoke response shows `status: "revoked"` and `deactivated_reason: "revoked"` (API reference example). ^f3
- **Token lifecycle.** The token's states are `active`, `requires_action` and `deactivated`. "`deactivated` is a terminal state". The `shared_payment.issued_token.deactivated` event fires when the SPT is "consumed, expired, or revoked" (Agents, SPT status; webhooks). Original. ^f4
- **What the seller sees.** On use, "Stripe sets payment_method to a new PaymentMethod cloned from the customer's original payment method". The seller can see "limited information about the underlying payment method, such as the card brand ... last four digits ... and usage_limits" (Sellers). ^f5
- **3D Secure.** Stripe "might trigger 3D Secure automatically" when industry guidelines require it, when the issuer or seller requests it, or when Stripe optimisations trigger it. The agent must then route the customer to authenticate (Agents, Handle next actions). ^f6
- **Live testing with human approval.** In live mode, the `link-cli` "can provision one-time shared payment token credentials" through a spend request with `--request-approval` from a personal Link account (Sellers, Test your live mode integration). ^f7

## Views
- Stripe presents SPTs as scoped, revocable delegation that keeps raw card data from agents and sellers. The page offers no measured abuse or fraud outcomes. ^v1

## Summary
In Stripe's model, the agent business is the delegate. A customer gives a payment method to an agent (for example ChatGPT or a shopping app) through Stripe Elements. For each purchase, the agent issues an SPT to a particular seller profile, capped by currency, maximum amount and expiry. The seller charges it through an ordinary PaymentIntent.

Lane interpretation: this ties spending to two accountable parties. The customer is the cardholder, known through the existing card relationship and network KYC. The agent is a Stripe account holder, the one that issues and can revoke the token. The token is granted to one named seller profile; the page implies, but does not test, that other sellers cannot use it.

Revocation is an API call by the agent business, and it takes effect before the seller creates a payment. The page does not describe a customer-facing revocation route that bypasses the agent business, beyond the usual card controls. Nor does it describe what happens to a PaymentIntent already created. The issuer and Stripe can still step in through 3D Secure.

Compared with x402, this is a much stronger principal binding: two KYC'd account holders plus a card network. The cost is that it is limited to Stripe's network and to supported countries. The [[A Formal Analysis of Agent Payment Protocols]] paper (ACP known case) notes that "A delegated token is not rebound to its complete allowance at transaction time" in some ACP flows.

## Key numbers
- 3 token states; 4 webhook events for the agent (Agents variant).
- 34 supported countries, listed on the Agents variant.

## Methods and limits
- Vendor documentation in public preview, so terms and behaviour may change.
- The revocation wording from the API reference came through WebFetch; the guide's own revocation sentence was read directly.
- Not read: Connect-platform variant, terms of service, "Pay with Issuing in agentic payment flows".

## Other versions
Related: [[Stripe Issuing for agents]] (cards from which SPTs can be created); [[The Payment HTTP Authentication Scheme - MPP core draft]] (MPP's Stripe charge method uses SPTs).

## 2026-10-15 — codex-1 — gpt-6: revocation boundary and business screening

**Provenance.** Re-read the Agents Markdown variant and the revoke API's own fetched text. The API page includes a footer addressed to LLM readers; that text is excluded from the evidence here. This supplements the earlier read without changing its topics.

### Facts
- During extra customer authentication, successful completion returns an SPT to active status "unless you deactivated the SharedPaymentToken in the meantime" (Handle next actions). The guide describes deactivated tokens as unable to process new payments; its revoke endpoint blocks payment creation. Original documentation, as read 2026-10-15. ^codex1-20261015-f1
- The current agent guide says Stripe may provision Mastercard Agent Pay or Visa Intelligent Commerce network tokens on the agent's behalf (Supported payment methods, note 1); short anchor: "on your behalf". An SPT and its underlying network token are therefore distinct control layers. Original, as read 2026-10-15. ^codex1-20261015-f2

### Views and correction
- The revoke reference returns an example with `status=revoked`, while the current guide describes terminal `deactivated` plus a revoked reason. This is a documentation inconsistency, not a newly verified fourth state. No latency or created-PaymentIntent race semantics appear in the passages read. ^codex1-20261015-v1
- The earlier KYC inference now has an explicit account-onboarding source: [[Set up your account - Stripe live business verification]]. [[Stripe Services Agreement - agent authority and provider suspension]] adds auditable-authority records, transaction refusal and account suspension. Neither establishes a public SPT-specific KYB checklist or reliable detection of absent operators. ^codex1-20261015-v2
- Revoking an SPT is separate from [[Cancel a PaymentIntent - Stripe cancellation boundary]]. The latter does not establish the agent business's permission to cancel the seller's intent. For cards minted through Issuing, [[Issuing transactions - Stripe capture survives card freeze]] expressly limits the effect of card-status controls at capture; do not generalize that to all SPT methods without evidence. ^codex1-20261015-v3

