---
type: source
kind: webpage
title: "Authentication"
author: ["OpenRouter"]
publisher: "OpenRouter"
link: "https://openrouter.ai/docs/api_reference/authentication"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls","Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Authentication

**Provenance.** Official API documentation found by following OpenRouter's payment and account controls; read the authentication, key-limit and exposed-key sections on 2026-10-14. The documentation-index preamble addresses AI readers; it was ignored and omitted.

**Who is behind it.** OpenRouter documents its commercial model-routing service. This is a first-party interface description, with no external evaluation of enforcement, secret-scanning coverage or agent detection.

## Facts

- Users can choose a cap or an unlimited key; once a cap is exhausted, "requests with it are rejected" (Using an API key). As of 2026-10-14; original documented enforcement behavior, not independently tested. Periodic caps reset; users can raise them. ^f1
- Automatically created onboarding keys get a "$100 credit limit and expire after 180 days" (same section). As of access; original default, not a requirement for all later keys. ^f2
- The warning expressly includes a "runaway agent" (same section): an unlimited credential can consume the whole balance and automatic top-ups. As of access; original description of exposure, without an operator-absence classifier. ^f3
- OpenRouter identifies itself as a GitHub secret-scanning partner and says detected compromised keys lead to an "email notification" (If your key has been exposed). As of access; original process claim. This paragraph directs the customer to delete the key; it does not promise automatic revocation. ^f4

## Views

- OpenRouter recommends a spending cap on every key, keeping unlimited keys away from client-side code and rotating exposed credentials. Its rationale is limiting theft or unattended spending. No quantitative confidence or detection rate is supplied. ^v1

## Summary

The authentication boundary is possession of a bearer credential. OpenRouter can impose a financial ceiling on that credential, and its onboarding default supplies both a spending limit and an expiry. The same documentation allows users to choose unlimited keys, so the default must not be generalized into a universal access restriction.

The provider explicitly recognizes that a runaway agent can spend existing funds and continue through automatic top-ups. This is useful evidence of an anticipated failure mode. It also shows why payment and sign-up are incomplete observation points: an agent that already has a key and a funded account need not repeat either gate for each request. The cap constrains the financial authority delegated to the credential; it does not establish who is currently controlling it.

The exposed-key section describes a different early-warning mechanism. Integration with GitHub secret scanning and other unspecified detection methods can notify a customer about leaked credentials. It provides no public precision, recall, scan coverage, notification latency or automatic containment promise. Detecting public credential exposure must therefore remain separate from recognizing that a previously authorized agent has lost its responsible operator.

These controls are concrete candidates for evaluation. Their relevant endpoints are request rejection at a configured limit, expiry enforcement, receipt of a compromise alert and subsequent credential denial. None is a field measurement that payment checks outperform compute thresholds for operator-free agents. Shared-key attribution and the limits of member budgets are documented separately in [[Capping Shared Agent Keys - OpenRouter]].

## Key numbers

- $100 credit limit and 180-day expiry for keys created during onboarding (Using an API key; ^f2).

## Methods and limits

Documentation review only; no account creation, payment, secret exposure, cap exhaustion or revocation test. The caller, account owner and current responsible operator are not equated by the observed bearer-token interface.
