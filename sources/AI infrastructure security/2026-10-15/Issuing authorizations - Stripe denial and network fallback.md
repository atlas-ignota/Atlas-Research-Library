---
type: source
kind: webpage
title: "Issuing authorizations"
author: ["Stripe"]
publisher: "Stripe"
link: "https://docs.stripe.com/issuing/purchases/authorizations"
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

# Issuing authorizations

**Provenance.** Read authorization handling, lifecycle and outcomes in Stripe's raw Markdown guide using `fetch-source`. Also read the response/timeout section of its [real-time authorization guide](https://docs.stripe.com/issuing/controls/real-time-authorizations).

**Who is behind it.** Stripe's first-party processor documentation, not an independent enforcement test.

## Facts
- Stripe declines requests it determines cannot be approved, including inactive cards. The `card_canceled` outcome is irreversible; its instruction is "You can’t undo this action." (Authorization outcomes). Original, as read 2026-10-15. ^f1
- Network fallback may authorize a payment even though Stripe declined it: "treat the authorization as approved" (`network_fallback`, Authorization outcomes). The entry concerns a dedicated BIN with configured Autopilot/STIP and warns funds may still be captured. Original, as read 2026-10-15. ^f2
- The real-time guide says a missing response "within 2 seconds" results in automatic approval or denial under timeout or Autopilot settings (Responding to authorization requests). Original documented timeout, as read 2026-10-15. ^f3

## Views
- Lane assessment: the two-second window is an application-decision timeout, not an account-freeze propagation SLA; fallback policy matters as well as the agent platform's own response. ^v1

## Summary
Stripe can reject new authorization attempts at several levels: account, card, cardholder, spend controls and real-time policy. A failed webhook has configurable fallback, and network stand-in processing can produce a different decision. [[Issuing transactions - Stripe capture survives card freeze]] describes the later capture boundary.

## Key numbers
- Two seconds to supply the real-time authorization decision (real-time guide; f3); no measured suspension propagation.

## Methods and limits
General Issuing documentation. It neither states nor tests how quickly a VIC or Mastercard Agent Pay token status reaches every authorizer.
