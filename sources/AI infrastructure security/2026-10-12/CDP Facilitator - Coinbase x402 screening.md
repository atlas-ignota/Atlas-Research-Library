---
type: source
kind: webpage
title: "CDP Facilitator"
author: ["Coinbase"]
publisher: "Coinbase"
link: "https://docs.cdp.coinbase.com/x402/seller/facilitator"
tier: 2
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls","Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CDP Facilitator

**Provenance.** Official x402 facilitator documentation, read by the payment agent and checked here. Documentation-index instructions aimed at AI readers were ignored and omitted. No issued date is displayed.

**Who is behind it.** Coinbase sells developer payments infrastructure. Scale and screening claims concern its own product; no independent performance audit is supplied.

## Facts

- Hosted facilitation "validates signed payments, screens transactions" (introduction), settles onchain and returns a result to the seller. Accessed 2026-10-12; original product description. ^f1
- Screening explicitly uses "OFAC and Know Your Transaction (KYT) checks" (Why use), declining sanctioned/high-risk addresses. Same date; provider claim, not a test of recall. ^f2
- Seller integration authenticates using "your CDP API key ID and secret" (Connect your server). Same date; seller authentication, not buyer legal-person verification. ^f3

## Views

- Coinbase promotes built-in transaction screening as a reason to use its hosted facilitator. It does not publish operator-free-agent classification criteria or results here. ^v1

## Summary

The hosted CDP facilitator handles signature validation, transaction screening and blockchain settlement for x402 sellers. Its compliance claim is concrete but narrow: OFAC and KYT checks target sanctioned or high-risk addresses. The seller authenticates its integration with Coinbase credentials. The page does not say that every buyer must create a verified Coinbase account.

This separates the protocol, facilitator and compute seller. A wallet-capable purchase interface can coexist with sanctions screening. Conversely, finding Coinbase somewhere in a payment stack does not prove that the end buyer underwent exchange-style legal identity verification. The actual selected facilitator and seller policy determine the purchase boundary.

The documented controls could reject a designated address or suspicious funds. Whether they identify a buyer that has no current responsible operator is a different question. Valid signatures and ordinary-looking payments can be compatible with both authorized human-backed automation and independent software. This is a mechanism inference, not a demonstrated successful bypass.

A meaningful evaluation would record screening decisions, responsible-principal evidence and useful resource access separately. It should test whether an accepted wallet remains attributable and revocable across later requests, with ground truth about the operator. Public claims about transaction throughput or payment volume do not supply those detection and response measures. No payment or screening test was performed here.

## Key numbers

- No measured operator-free-agent false-positive/false-negative rate or response latency is supplied.

## Methods and limits

Vendor documentation; applies to CDP's hosted facilitator, not every x402 implementation.
