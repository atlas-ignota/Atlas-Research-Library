---
type: source
kind: standard
title: "The \"Payment\" HTTP Authentication Scheme (draft-httpauth-payment-01)"
author: ["Ryan, B.", "Moxey, J.", "Meagher, T.", "Weinstein, J.", "Kaliski, S."]
issued: 2026-10-05
publisher: "Tempo Labs and Stripe (Internet-Draft, paymentauth.org)"
link: "https://paymentauth.org/draft-httpauth-payment-01.html"
report-number: "draft-httpauth-payment-01"
accessed: 2026-10-15
license: "IETF Trust Legal Provisions (BCP 78); the draft says it 'may not be modified, and derivative works of it may not be created'"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The "Payment" HTTP Authentication Scheme (MPP core draft)

**Provenance.** This is the core specification of the Machine Payments Protocol (MPP): Internet-Draft draft-httpauth-payment-01, published 5 October 2026 and expiring 8 April 2027, Standards Track intended. It was read as HTML from paymentauth.org via `fetch-source`. A sub-agent found it from the MPP site (mpp.dev). Its source repository is github.com/tempoxyz/mpp-specs. I re-read the front matter, the credential fields (Table 3) and §11 Security Considerations, and the quotes are from those parts.

**Who is behind it.** Three authors are from Tempo Labs (the Tempo blockchain) and two from Stripe. Weinstein and Kaliski are Stripe's product and engineering leads for agentic commerce, per the [Stripe launch post](https://stripe.com/blog/machine-payments-protocol) of March 18, 2026. Both companies sell the rails the protocol uses. It is an individual draft, not an IETF working-group document. The MPP FAQ says the scheme "is submitted to the IETF".

## Facts
- **Scope.** The scheme "enabl[es] HTTP resources to require a payment challenge to be fulfilled before access" using HTTP 402. It is "payment-method agnostic", with methods defined in separate specifications (Abstract). Original, as of 5 October 2026. ^f1
- **Payer identity is optional.** The credential's `source` field is "Payer identifier (RECOMMENDED: DID format per [W3C-DID])" and is not required (§5.2 Credentials, field table). Original. ^f2
- **No user accounts.** "Servers MUST NOT require user accounts for payment. Payment methods SHOULD support pseudonymous options where possible" (§11.7 Privacy). Original. ^f3
- **Expiry.** The challenge `expires` field: "Servers SHOULD include this parameter. Clients MUST NOT submit credentials for expired challenges" (§5.1.2 Optional Parameters). Original. ^f4
- **Single use.** "A payment proof MUST be usable exactly once; subsequent attempts to use the same proof MUST be rejected by the payment method infrastructure" (§11.3). Original. ^f5
- **Concurrency.** "Servers MUST ensure that concurrent requests with the same Payment credential result in at most one successful payment settlement and one resource delivery" (§11.5). Idempotency keys for retries are only "SHOULD" (§11.4). Original. ^f6
- **Client-side checks.** Before authorizing payment, clients MUST check that the requested amount is reasonable, that the recipient and currency are as expected, and that the "Validity window is appropriate" (§11.6). Original. ^f7

## Views
- Stripe's launch post presents MPP as removing account creation, pricing pages and billing set-up, "steps that often require human intervention" (Stripe blog, March 18, 2026). The draft's privacy rule (^f3) writes this account-free design into the standard. The post is vendor framing with no measured outcomes. ^v1

## Summary
MPP is Tempo's and Stripe's alternative to x402. It is a general HTTP authentication scheme: the server sends a `WWW-Authenticate: Payment` challenge; the client returns a `Payment-Authorization` credential built with a registered payment method (Tempo stablecoin charge or session, Stripe SPT charge, Lightning and others); the server returns a `Payment-Receipt`. Challenges can be bound to their parameters (§5.1.2.1 recommends HMAC-SHA256), can carry a request-body digest (§5.1.3), and can expire. Proofs are single use.

The important design choice is that the protocol deliberately does not tie payment to an account or a named principal. Payer identity is an optional DID-style string, servers are forbidden to require accounts, and pseudonymity is encouraged.

Spending limits and revocation live in the payment methods, not in the core scheme:
- **Stripe SPTs:** usage limits plus revocation by the issuing agent business; see [[Shared payment tokens - Stripe agentic commerce]].
- **Tempo:** access keys with expiry, limits and scopes ([[Managing agent spend - MPP access keys]]) and payment channels that need a forced close ([[Tempo Session Intent - MPP payment channels]]).

So whether a provider can identify the principal behind an MPP payment depends on which method was used. With an SPT, Stripe knows the agent business and the card holder. With a Tempo stablecoin payment, the provider may see only a key.

## Key numbers
- Draft revision -01, published 5 October 2026, expires 8 April 2027 (front matter).

## Methods and limits
Specification only. The method-specific drafts carry the actual credential semantics. Of those, only the Tempo session and Stripe charge drafts were opened in this run, and only the session draft was read for this note. MPP-14 in [[A Formal Analysis of Agent Payment Protocols]] shows that session accounting can double-charge on retry. Because the IETF licence bars derivative works, no full text was made.

## Other versions
- [Stripe launch post, March 18, 2026](https://stripe.com/blog/machine-payments-protocol) (read).
- Stripe MPP docs: https://docs.stripe.com/payments/machine/mpp (fetched by the sub-agent, not read here).
- Earlier draft -00 not seen.
