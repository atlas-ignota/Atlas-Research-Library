---
type: "source"
kind: "standard"
title: "Trusted Agent Protocol — Merchant Specifications"
author: ["Visa"]
publisher: "Visa Developer Center"
link: "https://developer.visa.com/capabilities/trusted-agent-protocol/trusted-agent-protocol-specifications/"
accessed: "2026-10-13"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent identity, delegation and accountable gateways"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Trusted Agent Protocol — Merchant Specifications

**Provenance.** Visa's mutable merchant specification, Getting Started page and [Product Terms](https://developer.visa.com/capabilities/trusted-agent-protocol/product-terms), read on October 13. No dated edition appears on the specification. Found through payment-network searches.

**Who is behind it.** Visa certifies participating platforms and provides the key trust infrastructure. This is vendor documentation, with commercial incentives to promote its network; claims of legitimacy are design claims.

## Facts
- Participating providers are "certified AI platforms" (Participants); certification is by payment schemes, not a universal government registry. Original specification, as of October 13, 2026. ^f1
- Adoption by merchants is optional: "Merchants are not required to use this proposal" (Participants). Original, same as-of date. ^f2
- Verification bounds signature creation/expiry separation: "not be more than 8 minutes apart" (Signature Verification). Original rule, same date; nonce checks and trusted-key retrieval also apply. ^f3

## Views
- Visa recommends linked signatures for the provider, consumer-recognition object and payment container, to authenticate origin and commerce purpose (Trust Model). It offers a protocol design, without an independently measured attribution accuracy. ^v1

## Summary
The specification connects a recognized payment-scheme agent provider to requests received by a participating merchant. HTTP message signatures authenticate approved keys; accompanying signed objects can connect consumer recognition and payment information to the same interaction. The commercial trust system supplies the meaning of the signing key. A signature alone cannot establish the factual truth of every declaration.

**Lane interpretation.** It supplies a way for a service to recognize a participant, reject stale or invalid credentials, and obtain evidence about an interaction. It leaves several separate research questions: whether a key denotes a platform or an individual agent instance; who was verified at onboarding; what continuing responsibility the scheme assigns; and what evidence distinguishes authorized delegation from a compromised or abandoned account. Passing signature checks does not settle those questions.

A universal-attribution proposal would need to explain coverage of requests outside participating checkout and browsing flows. It would also need institutional rules for issuers, key compromise, downstream delegation and investigative access. An experiment should test those properties individually, including ordinary unsigned traffic and a valid credential used by an unauthorized actor. This is this lane's proposed evaluation, not a Visa test or reported failure.

## Key numbers
- Eight-minute maximum signature window (Signature Verification; Fact 3).
- Three signature roles (Trust Model; v1).

## Methods and limits
Specification and implementation guidance, not a field study. Consumer recognition contains linkable identity/context data; no universal operator-control proof is demonstrated. Product Terms grant limited implementation rights and retain Visa's IP; no full reproduction was made.

## Other versions and adoption
[Getting Started](https://developer.visa.com/capabilities/trusted-agent-protocol/docs); [Product Terms, October 10, 2025](https://developer.visa.com/capabilities/trusted-agent-protocol/product-terms). Production/pilot evidence is a separate work: [[Visa and Partners Complete Secure AI Transactions (2025)]].
