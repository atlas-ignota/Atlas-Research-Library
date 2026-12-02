---
type: source
kind: webpage
title: "Terms of Service"
author: ["OpenRouter, Inc."]
issued: 2026-08-31
publisher: "OpenRouter, Inc."
link: "https://openrouter.ai/terms"
tier: 2
accessed: 2026-10-14
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls","AI deployments outside operator control","Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Terms of Service

**Provenance.** Current provider contract, read §§2–9 after following the crypto-payment lead in [[Self-Sovereign Agent]]. This is contractual text, not an onboarding audit.

**Who is behind it.** OpenRouter operates a commercial model aggregator; its discretion and liability limitations protect its business. No external enforcement evaluation is supplied.

## Facts

- Registration can require contact information: "such as your email address or other contact information" (§3.1). Original provider terms, updated 2026-08-31. No universal government-ID requirement is stated here. ^f1
- Payments use Stripe and Coinbase; the latter takes wallet payments. Crypto purchasers warrant lawful funds. Credits cost $5–$25,000 per transaction (§§4.1, 4.5); "Cryptocurrency payments are never refundable." (§4.1). Same date; original contract. ^f2
- The service reserves credential revocation, model-provider suspension and automated CSAM/malware screening (§§3.2, 5.5, 6.7); it prohibits false identities (§7). "screening Inputs for known child sexual abuse material" (§6.7). Same date; original policy, not measured coverage. ^f3

## Views

- OpenRouter claims unauthorized red-teaming is likely to trigger upstream monitoring and termination (§8), without a detection rate or timing guarantee. ^v1

## Summary

OpenRouter documents an account-based inference service funded through conventional or crypto payments. Contact details, a responsible account and lawful-source representations coexist with discretionary suspension and upstream model restrictions. The reviewed contract does not establish that every purchaser presents a government identity document. Nor does the absence of such a clause prove that risk-triggered checks never occur.

A contract supplies an enforcement basis but leaves two empirical questions: what information is actually verified before a purchase, and what suspicious behavior initiates investigation after access begins. Legal eligibility, successful authentication and continuing human supervision are separate endpoints. An autonomous client can be technically authenticated while violating a representation about its authority or identity; discovering that violation requires more than recording an email or wallet.

A useful authorized evaluation would record the actual gate encountered, the actor it authenticates, and the provider's response to a deliberately disclosed operator-free test account. It should distinguish an account suspension from revocation of every downstream dependency. Those are proposed tests, not results from this document. The active crypto purchase implementation is separately documented in [[Crypto API - OpenRouter Coinbase deprecation]].

## Key numbers

- $5 minimum and $25,000 maximum credit purchase per transaction (§4.1; ^f2).

## Methods and limits

Contract review only; no signup, purchase, misuse test or account suspension was performed.

## Payment continuity and account responsibility — 2026-10-14

**Provenance of addition.** Re-read current §§3.1–3.2 and 4.2 in the helper-fetched original. The displayed edition is still August 31, 2026. Existing facts and organizer-assigned topics were preserved.

- Customers can enable "Auto Recharge", charging their selected payment method when credits fall below their configured balance threshold (§4.2). The contract also reserves expiry of unused credits after 365 days. As of 2026-08-31; original contract, not a checkout or unattended-continuation test. ^f4
- Account holders remain responsible for credential activity and charges "whether or not authorized by you", subject to the stated OpenRouter-breach exception (§3.2). Same date; original allocation of contractual responsibility, not proof that the recorded customer presently controls each caller. ^f5

**Library assessment.** A purchase signal can precede large compute use, but preauthorized top-ups and inherited credentials can avoid a fresh customer decision during continuation. The contract does not supply a current-operator check or comparative detection rate. Operational boundaries are in [[Authentication - OpenRouter key caps and exposed keys]], [[Capping Shared Agent Keys - OpenRouter]], [[Privacy Policy - OpenRouter account and payment signals]], [[Security Center - OpenRouter credential risk scoring]] and [[Limits - OpenRouter in-flight budgets and account history]].

