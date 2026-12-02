---
type: source
kind: webpage
title: "Manage Tokens (Mastercard Checkout Solutions)"
author: ["Mastercard"]
publisher: "Mastercard"
link: "https://developer.mastercard.com/mastercard-checkout-solutions/documentation/use-cases/card-on-file/managing-tokens/"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Manage Tokens: Mastercard Checkout Solutions

**Provenance.** Read official [raw Markdown](https://developer.mastercard.com/mastercard-checkout-solutions/documentation/use-cases/card-on-file/managing-tokens/index.md) obtained with `fetch-source`; HTML returns a JavaScript shell. Found by following Mastercard token-lifecycle documentation.

**Who is behind it.** Mastercard's general card-on-file integration instructions. Distinct from a published Agent Pay registration-revocation protocol.

## Facts
- SUSPENDED and CANCELLED tokens cannot be used for new payment authorization: "Token cannot be used (nor should be attempted) for payment authorization." (Receive Token Updates table). Original, read 2026-10-15. ^f1
- Delete Card must cover profile/call-center deletion, deletion during checkout and service-provider merchant offboarding. Without the API call, tokens "remain active and available to transact" (Delete a Token). Local database deletion is insufficient. Original, as read 2026-10-15. ^f2
- Documented successful sequence: integrator request; Mastercard issuer notification; issuer response; Mastercard deactivates token mapping; integrator receives response and archives data. Anchor: "Issuer sends deactivate response" (Delete a Token). Original, as read 2026-10-15. ^f3

## Views
- Lane inference: an agent-provider offboarding workflow must reach the network service. A local credential purge or agent-directory removal alone does not establish token revocation. ^v1

## Summary
The guide separates local token records, network state and issuer coordination. Suspended status is reversible; cancelled status is permanent. It names deletion triggers but publishes no timing bound or authorization/capture-race treatment.

## Key numbers
- No numerical revocation SLA or measured delay.

## Methods and limits
General Checkout Solutions tokens; Agent Pay-specific cascading revocation not established.
