---
type: source
kind: webpage
title: "Issuing transactions"
author: ["Stripe"]
publisher: "Stripe"
link: "https://docs.stripe.com/issuing/purchases/transactions"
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

# Issuing transactions

**Provenance.** Read the introductory capture lifecycle and handling-other-transactions sections of Stripe's raw Markdown guide with `fetch-source`; found through Issuing authorizations.

**Who is behind it.** Stripe's own issuing-processor documentation. General Issuing behaviour, not an SPT-specific revocation contract.

## Facts
- Card status, spending and real-time authorization controls do not apply at capture: "captures for approved authorizations always succeed" (introduction after balance diagram). Original documented behaviour, as read 2026-10-15. ^f1
- Capture normally occurs within 24 hours; hotels, airlines and car rentals may capture up to 31 days after authorization (introduction). Exact anchor: "up to 31 days after authorization". Original provider statement, as read 2026-10-15; not measured in this source. ^f2
- Merchants can force capture after a decline or without authorization; Stripe debits the balance and provides dispute recourse: "you can’t block them" (Force capture). Original provider statement, as read 2026-10-15. ^f3

## Views
- Lane inference: freezing an agent's Issuing card cannot establish that all payments in flight are stopped. Existing captures and dispute handling must be tracked separately. Applicability to a given network's agent-token programme needs its own evidence. ^v1

## Summary
Authorization is the control boundary for card status and spend policies. Capture can follow later, including after authorization expiry, and certain transactions bypass an authorization altogether. Stripe documents disputes as the remedy for illegitimate force captures.

## Key numbers
- Normal capture: within 24 hours; stated maximum for listed travel categories: 31 days (intro; f2).

## Methods and limits
Developer guidance, with no incidence rates, latency distribution or agent-token tests. Force-capture allowance does not demonstrate that a rogue agent can cause merchant-side force capture.
