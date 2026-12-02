---
type: source
kind: webpage
title: "Limits"
author: ["OpenRouter"]
publisher: "OpenRouter"
link: "https://openrouter.ai/docs/api_reference/limits"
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

# Limits

**Provenance.** Official limit documentation read at Credit limits, In-flight spending budget, Budget limits and Rate limits on 2026-10-14. The AI-directed index preamble was ignored. The extracted free-tier numerical table is incomplete; no values from it are asserted.

**Who is behind it.** Commercial inference router documents its financial and capacity controls. No public implementation audit, false-positive study or evaluation against operator-free agents is provided.

## Facts

- OpenRouter estimates outstanding requests' token costs before final charging (In-flight spending budget), including input tokens and allowed output tokens subject to a fixed cap. "Only token prices are estimated"; plugin charges, per-request fees and image prices are outside that estimate. Rejections use HTTP 402 in the documented error example. As of 2026-10-14; original disclosed accounting boundary. ^f1
- This limit applies to a subset of low-balance prepaid accounts and, during rollout, "newer accounts without an established spending history" (same section). Enterprise, subscription, invoice, free-model and qualifying BYOK requests are excluded; a sufficiently large balance also removes the limit. As of access; original scope, with numerical thresholds undisclosed. ^f2
- Administratively configured budgets can reject requests before upstream processing with HTTP 403 (Budget limits; error example). The page separately describes paid model variants as having "no platform-level request cap" (Handling 429 errors). As of access; original distinctions, not a promise of unlimited upstream capacity or bypass of financial controls. ^f3
- Cloudflare protection blocks traffic that "dramatically exceed reasonable usage" (DDoS protection); rate-limit errors use HTTP 429 (Handling 429 errors). As of access; original volumetric-control claim, not a measured autonomy detector. ^f4

## Views

- OpenRouter recommends checking remaining budgets before long tasks, reducing oversized requests and respecting retry indications. Its rationale is preventing committed requests from exceeding available money and dealing with transient capacity limits; no operator-presence claim is made. ^v1

## Summary

The page separates account credit, administrator-configured budgets and request-volume limits. This matters when comparing sign-up checks with compute thresholds: an account-history condition on a financial control is different from a workload-size trigger, and both are different from a test of current operator responsibility.

The in-flight budget tackles a settlement race. Several simultaneous requests can collectively commit more money than the account has before any one is billed. OpenRouter estimates outstanding token costs and holds capacity within a fraction of the account balance. The mechanism covers only selected prepaid accounts and has explicit cost-component and customer exclusions. Increasing the balance or having an established exempt billing arrangement changes the applicable boundary.

This supplies a documented preventive restriction, not a suspicious-agent classifier. The page gives no numeric balance cutoff, rollout coverage, fraud yield or false-positive rate. Established-account and BYOK pathways must therefore be retained in a coverage analysis, rather than treating the new-account control as universal.

The provider also distinguishes paid-model request capacity from financial limits and DDoS protection. Absence of a platform request cap does not eliminate provider-side rate limits, model restrictions, account budgets or available-balance checks. No part of the page links its limits to determining whether a responsible person is still present. These are concrete control semantics to test, while comparative early-warning effectiveness remains unmeasured.

## Key numbers

- The page distinguishes HTTP 402 credit errors, HTTP 403 budget errors and HTTP 429 rate-limit errors (error examples and handling sections; ^f1–^f3).
- Numerical in-flight ceiling, balance cutoff and per-request estimate cap are not disclosed. The free-tier table was not readable in the retrieved text.

## Methods and limits

Documentation review; no requests or paid trials. The rollout is conditional, some table values fail extraction, and no workload-danger or operator-presence calibration is reported.
