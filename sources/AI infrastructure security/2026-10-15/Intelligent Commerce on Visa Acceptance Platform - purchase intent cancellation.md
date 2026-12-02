---
type: source
kind: webpage
title: "Intelligent Commerce on Visa Acceptance Platform — Developer Guide"
author: ["Visa"]
publisher: "Visa"
link: "https://developer.visaacceptance.com/docs/vas/en-us/intelligent-commerce/developer/all/rest/intelligent-commerce.html"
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

# Intelligent Commerce on Visa Acceptance Platform

**Provenance.** Pilot developer guide, fetched using `fetch-source`. Read introduction, prerequisites and [Cancel a Purchase Intent](https://developer.visaacceptance.com/docs/vas/en-us/intelligent-commerce/developer/all/rest/intelligent-commerce/intelligent-commerce-purchase-cancel-intro.html), including required fields and example. Revision list uses release labels 25.09.01 and 25.12.01; no calendar issued date inferred. Separate from restricted Visa Developer VIC API reference.

**Who is behind it.** Visa Acceptance Solutions/Cybersource's own integration documentation; no independent cancellation test.

## Facts
- The guide directs cancellation to "cancel a purchase intent when a customer does not want to make a purchase." Production: `PUT https://api.visaacceptance.com/acp/v1/instructions/{instructionID}/cancel`, using the original instruction ID (Cancel a Purchase Intent). Original, as read 2026-10-15. ^f1
- Required data include authenticated-identity ID, verification method/results/timestamp, correlation ID and device information. The successful example returns instruction and correlation IDs; it states no last-usable-credential time (cancellation required fields/example). Exact anchor: "Required Fields for Cancelling a Purchase Intent". Original, as read 2026-10-15. ^f2
- Prerequisites require a merchant/organization ID, API key, token requester/relationship IDs and TMS Passkey setup. The guide describes TMS-based multi-network tokenization (Prerequisites; Introduction). Anchor: "token requester ID". Original, as read 2026-10-15. ^f3

## Views
- Lane inference: this is a concrete partner-mediated route for a customer's change of instruction; it is not a published universal token deletion or seller-payment cancellation operation. ^v1

## Summary
An authenticated cancellation request addresses a purchase instruction. The integration is tied to an onboarded organization and TMS. The guide does not say what happens if a credential has already been retrieved or an authorization submitted.

## Key numbers
- One instruction ID per cancellation; no propagation-time bound.

## Methods and limits
Linked complete API Hub schema returned 502. Public guide does not resolve authorization/capture races or organization-wide agent removal.
