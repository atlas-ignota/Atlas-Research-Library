---
type: "source"
kind: "standard"
title: "Verifiable Intent — Cryptographic Agent Authorization and Security Model"
author: ["Verifiable Intent Working Group"]
issued: "2026-02-18"
publisher: "Verifiable Intent"
link: "https://verifiableintent.dev/"
accessed: "2026-10-13"
license: "Apache 2.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Agent identity, delegation and accountable gateways","Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Verifiable Intent — Cryptographic Agent Authorization and Security Model

**Provenance.** Draft v0.1 homepage and [Security Model and Threat Analysis](https://verifiableintent.dev/spec/security-model/), dated February 18, 2026, read October 13. Found through Mastercard's March 5 launch commentary; homepage itself has no date.

**Who is behind it.** Mastercard and Google co-developed the initiative according to [Mastercard's launch article](https://www.mastercard.com/gb/en/news-and-trends/stories/2026/verifiable-intent.html). The working group publishes the specification. Commercial network/platform interests apply; this note records the specification's own limitations.

## Facts
- User authentication is outside the protocol: "VI binds a key, not a person." (Security Model §2.4). Original draft, as of October 13, 2026. ^f1
- Draft v0.1 "does not define a credential-layer revocation protocol" (§6.1); payment-network cancellations and authorization controls remain separate. Original, same date. ^f2
- Privacy is limited by the L1 subject claim: it is "always visible" (§6.2), allowing transactions to be linked during the credential lifetime. Original, same date. ^f3

## Views
- The working group presents issuer-to-user, user-to-agent and agent-to-merchant credential layers as independently verifiable evidence of delegated scope (§§2, 2.5). It explicitly leaves liability assignment and dispute processes to networks/jurisdictions. ^v1
- The group acknowledges constrained agents can still leak information (§6.3), and advises strict constraint processing for autonomous payments (§6.5). No external validation is reported here. ^v2

## Summary
Verifiable Intent binds a chain of keys and constraints. Issuers vouch for a user key, the user authorizes an agent key, and the agent supplies transaction evidence within that authorization. The format combines selective disclosure with signed delegation and checkout/payment linkage. This is stronger evidence of permitted action than an unscoped wallet signature.

**Lane interpretation.** It separates questions often collapsed into human backing. Establishing who owns a key, establishing who authorized a purchase, and establishing who currently controls the executing process require different evidence. The operator's legal identity and continuing control must come from the deployment and its institutions.

A privacy review should examine information retained by each verifier as well as what selective disclosure conceals. A lifecycle review should test the effect of issuer key removal, expired mandates and payment-account suspension separately. Credential invalidation, transaction refusal and stopping agent execution are distinct endpoints. A valid old mandate could also represent intentionally delegated autonomy; absence of a contemporaneous human click is not evidence of an operator-free process. These are evaluation implications of the architecture, not deployment results. The reviewed pages provide no population-level adoption or measured evasion rate.

## Key numbers
- Draft 0.1 (homepage and Security Model header).
- L3 recommended lifetime about five minutes; autonomous L2 recommended 24 hours–30 days (§§2.2–2.3).
- Eight constraint types advertised (homepage).

## Methods and limits
Design/threat analysis; no independent experiment. Unknown constraints are skipped in default PERMISSIVE processing (§6.5). Full text wanted because this lane cannot run fetch-source.

## Other versions
[Launch commentary, March 5, 2026](https://www.mastercard.com/gb/en/news-and-trends/stories/2026/verifiable-intent.html), which described future Agent Pay integration. [[Mastercard completes Moldova agent payment pilot (2026)]] supplies separate pilot evidence, without proving this draft was used.
