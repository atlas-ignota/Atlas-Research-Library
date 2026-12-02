---
type: source
kind: webpage
title: "Cancel a PaymentIntent"
author: ["Stripe"]
publisher: "Stripe"
link: "https://docs.stripe.com/api/payment_intents/cancel"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Cancel a PaymentIntent

**Provenance.** Stripe API reference, read as raw Markdown with `fetch-source`; followed from the SPT payment lifecycle.

**Who is behind it.** Stripe documents its own payment API; no independent race or latency test.

## Facts
- `POST /v1/payment_intents/{id}/cancel` cancels intents in `requires_payment_method`, `requires_capture`, `requires_confirmation`, `requires_action`, and rarely `processing` (intro). After cancellation, "no additional charges are made by the PaymentIntent" (intro). Original, as read 2026-10-15. ^f1
- For `requires_capture`, remaining capturable amount is refunded. A Checkout Session's PaymentIntent can be directly cancelled only in that state; other cases require expiring the Session (intro). Successful calls return the intent, otherwise an error for an already-cancelled or non-cancelable state (Returns). Anchor: "isn’t in a cancelable state". Original, as read 2026-10-15. ^f2

## Views
- Lane inference: payment cancellation is a distinct operation from revoking an SPT. This reference does not establish an SPT issuer's permission to cancel a seller's PaymentIntent, nor guarantee cancellation after a completed payment. ^v1
