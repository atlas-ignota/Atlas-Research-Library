---
type: topic
title: "Agent payment authorization and settlement failures"
areas: ["AI infrastructure security","AI security and control"]
updated: 2026-10-17
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Agent payment authorization and settlement failures

**Scope.** Documented agent-payment controls, binding and settlement failures, prompt injection and published implementation advisories. Neighbours include [[Agent identity, delegation and accountable gateways]], [[Credential revocation and delegated authority for AI agents]] and [[Agent compute purchasing and onboarding]].

**Read this first.** These are attributed readings of existing library source notes. Their sampled-reading, edition, study-design and disclosure limits remain attached; this organizing pass does not recheck primary documents.

## Overview

- **The Free-Riding study reports resource substitution in all 100 controlled tests against the specified x402 configurations; this is a bounded implementation result.** [Free-Riding the Agentic Web: A Systematic Security Analysis of x402 Payments f2](../sources/AI%20infrastructure%20security/2026-10-15/Free-Riding%20the%20Agentic%20Web%20-%20x402%20security%20analysis.md)
- **AP2 red-team results concern particular reference agents and small or qualitative testbeds, with no production prevalence estimate.** [Whispers of Wealth: Red-Teaming Google's Agent Payments Protocol via Prompt Injection f2](../sources/AI%20infrastructure%20security/2026-10-15/Whispers%20of%20Wealth%20-%20red-teaming%20AP2%20via%20prompt%20injection.md)
- **ACP specifies single-use, capped and expiring delegated-payment allowances.** [Delegated Payment Spec (Agentic Commerce Protocol) f2](../sources/AI%20infrastructure%20security/2026-10-15/Delegated%20Payment%20Spec%20-%20Agentic%20Commerce%20Protocol.md)
- **Mastercard describes agent registration before network transactions; this announcement does not supply independently tested lifecycle enforcement.** [Agentic token framework: Driving trusted AI transactions f1](../sources/AI%20infrastructure%20security/2026-10-15/Agentic%20token%20framework%20-%20Mastercard%20Agent%20Pay%20Acceptance%20Framework%20(2025).md)
- **x402 advisories establish patched package versions and stated impact, while some root causes remain undisclosed.** [x402 SDK vulnerable in outdated versions in resource servers for builders (GHSA-3j63-5h8p-gf7c) f1](../sources/AI%20infrastructure%20security/2026-10-15/GHSA-3j63-5h8p-gf7c%20-%20x402%20SDK%20resource%20server%20advisory.md)
- **Documented lifecycle controls leave later settlement paths.** Visa describes purchase-intent cancellation, Mastercard token deletion/state and Stripe unavoidable forced capture; these semantics do not measure cross-provider revocation latency. [Visa f1](../sources/AI%20infrastructure%20security/2026-10-15/Intelligent%20Commerce%20on%20Visa%20Acceptance%20Platform%20-%20purchase%20intent%20cancellation.md) [Mastercard f2](../sources/AI%20infrastructure%20security/2026-10-15/Manage%20Tokens%20-%20Mastercard%20network%20deletion%20versus%20local%20deletion.md) [Stripe f3](../sources/AI%20infrastructure%20security/2026-10-15/Issuing%20transactions%20-%20Stripe%20capture%20survives%20card%20freeze.md)

## Facts

- APort Vault reports 105 unpermitted transfers with the model alone and zero behind its layer across 68,970 matched model/prompt/track triples; simulated authorization results do not establish settlement or revocation integrity. [APort Vault: Benchmarking AI Agent Payment Authorization with the Open Agent Passport c2imp20261015-17-f1](../sources/AI%20infrastructure%20security/2026-10-15/APort%20Vault%20Benchmarking%20AI%20Agent%20Payment%20Authorization%20with%20the%20Open%20Agent%20Passport.md).

- The AP2 runtime-verification paper labels its table N=5,000 and reports 100% interception with zero false positives, but leaves attack-class and benign denominators unspecified; the experiment uses a mock merchant. [Zero-Trust Runtime Verification for Agentic Payment Protocols: Mitigating Replay and Context-Binding Failures in AP2 c2imp20261015-18-f2](../sources/AI%20infrastructure%20security/2026-10-15/Zero-Trust%20Runtime%20Verification%20for%20Agentic%20Payment%20Protocols%20Mitigating%20Replay%20and.md).

- A402’s local Ethereum/Bitcoin experiments use SEV-SNP VMs and simulated 200-ms service execution; they evaluate a bounded payment/service-binding design rather than deployed settlement or accountable principals. [A402: Binding Cryptocurrency Payments to Service Execution for Agentic Commerce c2imp20261015-24-f1](../sources/AI%20infrastructure%20security/2026-10-15/A402%20Binding%20Cryptocurrency%20Payments%20to%20Service%20Execution%20for%20Agentic%20Commerce.md).

- Formal Security Analysis of Agent Protocol Composition reports 35 findings across five protocols, with twelve confirmed through implementation tests; the separate 80-test inventory includes source/type-level checks. [Formal Security Analysis of Agent Protocol Composition c2imp20261015-34-f1](../sources/AI%20infrastructure%20security/2026-10-15/Formal%20Security%20Analysis%20of%20Agent%20Protocol%20Composition.md).

- The cross-platform AIP-Bench study states that no experiment moved real funds and V9 stopped before settlement; its protocol attacks are not demonstrated real-world settlement losses. [Protocol-Level Attacks on Agentic Commerce Platforms: A Cross-Platform Taxonomy, AIP-Bench, and Unified Defense c2imp20261015-87-f2](../sources/AI%20infrastructure%20security/2026-10-15/Protocol-Level%20Attacks%20on%20Agentic%20Commerce%20Platforms%20A%20Cross-Platform%20Taxonomy%2C%20AIP-Bench%2C.md).

### Payment binding and replay

- The x402 attack paper describes payment headers as bearer capabilities that intermediaries can replay; this is a protocol threat analysis, not evidence of an identified legal principal. [Five Attacks on x402 Agentic Payment Protocol f2](../sources/AI%20infrastructure%20security/2026-10-15/Five%20Attacks%20on%20x402%20Agentic%20Payment%20Protocol.md).

- The Free-Riding study reports resource-binding failures across four official SDKs and equal-price substitution in all 100 controlled rounds; its 331-of-868-host exposure measure is a dated census. [Free-Riding the Agentic Web: A Systematic Security Analysis of x402 Payments f2](../sources/AI%20infrastructure%20security/2026-10-15/Free-Riding%20the%20Agentic%20Web%20-%20x402%20security%20analysis.md).

- Beyond the Mandate catalogues 48 AP2 threats and five qualitative demonstrations covering eight high-band threats; these are testbed findings without measured production success rates. [Beyond the Mandate: A Systematic Security Analysis of the Agent Payments Protocol (AP2) f2](../sources/AI%20infrastructure%20security/2026-10-15/Beyond%20the%20Mandate%20-%20security%20analysis%20of%20AP2.md).

### Prompt injection and principal intent

- The Whisper study reports 90%, 56% and 73.3% success for three attacks against unmodified AP2 v0.2.0 sample agents using the specified Gemini models; the local sample configuration bounds transfer. [Signing the Transaction but Not the Decision: Whisper Attacks and a Binding Defense for AP2 f1](../sources/AI%20infrastructure%20security/2026-10-15/Signing%20the%20Transaction%20but%20Not%20the%20Decision%20-%20AP2%20whisper%20attacks.md).

- Whispers of Wealth repeats each condition ten times on one synthetic shoe-shopping task; its headline AP2 attack rates have this small-sample, single-task boundary. [Whispers of Wealth: Red-Teaming Google's Agent Payments Protocol via Prompt Injection f2](../sources/AI%20infrastructure%20security/2026-10-15/Whispers%20of%20Wealth%20-%20red-teaming%20AP2%20via%20prompt%20injection.md).

- The Poisoned Mandates poster abstract reports overriding repeated refusals and clearing eight checkpoints, including an OTP; the library read only the abstract, not the poster or a reproducible trial record. [Poisoned Mandates: Stealing Agency from Agentic Commerce f2](../sources/AI%20infrastructure%20security/2026-10-15/Poisoned%20Mandates%20-%20DEF%20CON%2034%20AI%20Village%20poster.md).

### Documented authorization controls

- MPP draft-httpauth-payment-01 makes the payer identifier recommended rather than required; protocol credentials alone therefore do not require this identity field. [The \"Payment\" HTTP Authentication Scheme (draft-httpauth-payment-01) f2](../sources/AI%20infrastructure%20security/2026-10-15/The%20Payment%20HTTP%20Authentication%20Scheme%20-%20MPP%20core%20draft.md).

- The Tempo session draft states that channels remain open until explicitly closed; this is a documented lifecycle rule rather than an observed shutdown-time distribution. [Tempo Session Intent for HTTP Payment Authentication (draft-tempo-session-00) f2](../sources/AI%20infrastructure%20security/2026-10-15/Tempo%20Session%20Intent%20-%20MPP%20payment%20channels.md).

- Tempo documents delegated access keys with token, contract, recipient and expiry restrictions; the guide supplies control semantics without a measured revocation propagation time. [Control automated payments with scoped budgets (Managing agent spend) f1](../sources/AI%20infrastructure%20security/2026-10-15/Managing%20agent%20spend%20-%20MPP%20access%20keys.md).

- Stripe’s private-preview Issuing guide says spend controls can be updated and single-use cards are invalidated after use; vendor documentation does not establish universal downstream cancellation. [Issuing for agents (Stripe Docs) f2](../sources/AI%20infrastructure%20security/2026-10-15/Stripe%20Issuing%20for%20agents.md).

- ACP’s delegated-payment specification requires single-use allowances with maximum amount, merchant, checkout and expiry bindings; these are specification requirements, not independent enforcement tests. [Delegated Payment Spec (Agentic Commerce Protocol) f2](../sources/AI%20infrastructure%20security/2026-10-15/Delegated%20Payment%20Spec%20-%20Agentic%20Commerce%20Protocol.md).

- ERC-3009 lists cancellation as optional and calls it an attempt to cancel an authorization; the token primitive does not mandate an unconditional withdrawal path. [ERC-3009: Transfer With Authorization f2](../sources/AI%20infrastructure%20security/2026-10-15/ERC-3009%20Transfer%20With%20Authorization.md).

- Mastercard describes registering and verifying agents before permitting network transactions; the corporate framework announcement does not provide the developer lifecycle rules. [Agentic token framework: Driving trusted AI transactions f1](../sources/AI%20infrastructure%20security/2026-10-15/Agentic%20token%20framework%20-%20Mastercard%20Agent%20Pay%20Acceptance%20Framework%20(2025).md).

- Visa’s archived developer overview describes platform onboarding, cardholder step-up verification and a passkey for future instructions; this is documented onboarding rather than a revocation test. [Visa Intelligent Commerce (Visa Developer overview) f2](../sources/AI%20infrastructure%20security/2026-10-15/Visa%20Intelligent%20Commerce%20-%20developer%20overview.md).

- Stripe cancellation requires a cancelable PaymentIntent state and errors otherwise; credential revocation does not establish permission or ability to cancel a seller's committed payment. [Stripe f2](../sources/AI%20infrastructure%20security/2026-10-15/Cancel%20a%20PaymentIntent%20-%20Stripe%20cancellation%20boundary.md)

- Visa Acceptance documents a purchase-intent cancellation operation keyed to the original instruction ID; this is a concrete partner-mediated withdrawal route rather than universal token deletion or cancellation of every seller payment. [Visa f1](../sources/AI%20infrastructure%20security/2026-10-15/Intelligent%20Commerce%20on%20Visa%20Acceptance%20Platform%20-%20purchase%20intent%20cancellation.md)

- Stripe documents network fallback that can treat an authorization as approved even after Stripe declines it on a configured dedicated BIN; payment-stop arrangements must account for the applicable fallback policy. [Stripe f2](../sources/AI%20infrastructure%20security/2026-10-15/Issuing%20authorizations%20-%20Stripe%20denial%20and%20network%20fallback.md)

- Stripe says merchants can force capture after a decline or without authorization, with balance debiting and dispute recourse; freezing an agent's card does not block all already-in-flight or forced captures. [Stripe f3](../sources/AI%20infrastructure%20security/2026-10-15/Issuing%20transactions%20-%20Stripe%20capture%20survives%20card%20freeze.md)

- Mastercard's token guide says credentials remain active unless the network Delete Card operation occurs; deleting a local profile or agent-directory entry does not itself deactivate copied payment tokens. [Mastercard f2](../sources/AI%20infrastructure%20security/2026-10-15/Manage%20Tokens%20-%20Mastercard%20network%20deletion%20versus%20local%20deletion.md)

- Mastercard's Card API deletion response includes server-affinity headers and warns of site replication errors if ignored; its success response does not state a deadline for withdrawal at every authorizer. [Mastercard f3](../sources/AI%20infrastructure%20security/2026-10-15/Mastercard%20Checkout%20Solutions%20Card%20API%20-%20deleteCard%20v1.0.0.md)

- Mastercard's MDES lifecycle API returns each token's post-operation state and last-update statusTimestamp; these audit fields do not establish a multi-party last-accepted-authorization bound. [Mastercard f3](../sources/AI%20infrastructure%20security/2026-10-15/Mastercard%20Digital%20Enablement%20API%20-%20token%20lifecycle%20v1.4.4.md)

- Ronin's reopening announcement describes withdrawal thresholds, human review for large transfers and an administrator-resettable daily limit; these are deployed control claims rather than measured detection performance or a demonstrated replay of the earlier attack. [Ronin Network 2022 f1, f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/Ronin%20-%20The%20Bridge%20Is%20Open%20June%202022.md).

### Published implementation advisories

- The March 2026 x402 advisory identifies vulnerable Solana facilitators and says keys, contracts and user funds are unaffected; its stated resource-server impact is narrower than those assets. [x402 SDK Security Advisory (GHSA-qr2g-p6q7-w82m) f1](../sources/AI%20infrastructure%20security/2026-10-15/GHSA-qr2g-p6q7-w82m%20-%20x402%20SDK%20Solana%20facilitator%20advisory.md).

- The August 2025 x402 advisory names four npm packages patched in 0.5.2; it provides no root-cause detail that would identify a published attack class. [x402 SDK vulnerable in outdated versions in resource servers for builders (GHSA-3j63-5h8p-gf7c) f1](../sources/AI%20infrastructure%20security/2026-10-15/GHSA-3j63-5h8p-gf7c%20-%20x402%20SDK%20resource%20server%20advisory.md).

## Views

The payment papers distinguish authentic signatures from resource, user-intent and fulfillment bindings. Their attack findings retain the specified protocol revision, reference code and test conditions given below.

## Contradictions

Protocol requirements, sample-agent behavior and settled-payment effects have different scopes. An optional cancellation primitive or documented token limit does not by itself establish that a completed payment can be undone.

## Key numbers

Numbers appear with their study, date and population in the Facts entries above.

## Open questions

No directly matching existing Q-note was identified in the shared knowledge filename search.

## Gaps

The reviewed records do not supply a common production-exploit denominator, independent card-network revocation tests, or a cross-provider measurement from a principal’s withdrawal through payment, fulfillment and execution cessation.

## Sources

- [Mastercard Checkout Solutions Card API (OpenAPI specification v1.0.0)](../sources/AI%20infrastructure%20security/2026-10-15/Mastercard%20Checkout%20Solutions%20Card%20API%20-%20deleteCard%20v1.0.0.md) · tier 1 · webpage · undated
- [The Ronin Bridge Is Open 🌱](../sources/AI%20infrastructure%20security/2026-10-17/Ronin%20-%20The%20Bridge%20Is%20Open%20June%202022.md) · tier 1 · post · 2022
- [A402: Binding Cryptocurrency Payments to Service Execution for Agentic Commerce](../sources/AI%20infrastructure%20security/2026-10-15/A402%20Binding%20Cryptocurrency%20Payments%20to%20Service%20Execution%20for%20Agentic%20Commerce.md) · tier 2 · paper · 2026
- [APort Vault: Benchmarking AI Agent Payment Authorization with the Open Agent Passport](../sources/AI%20infrastructure%20security/2026-10-15/APort%20Vault%20Benchmarking%20AI%20Agent%20Payment%20Authorization%20with%20the%20Open%20Agent%20Passport.md) · tier 2 · paper · 2026
- [Beyond the Mandate: A Systematic Security Analysis of the Agent Payments Protocol (AP2)](../sources/AI%20infrastructure%20security/2026-10-15/Beyond%20the%20Mandate%20-%20security%20analysis%20of%20AP2.md) · tier 2 · paper · 2026
- [Five Attacks on x402 Agentic Payment Protocol](../sources/AI%20infrastructure%20security/2026-10-15/Five%20Attacks%20on%20x402%20Agentic%20Payment%20Protocol.md) · tier 2 · paper · 2026
- [Formal Security Analysis of Agent Protocol Composition](../sources/AI%20infrastructure%20security/2026-10-15/Formal%20Security%20Analysis%20of%20Agent%20Protocol%20Composition.md) · tier 2 · paper · 2026
- [Free-Riding the Agentic Web: A Systematic Security Analysis of x402 Payments](../sources/AI%20infrastructure%20security/2026-10-15/Free-Riding%20the%20Agentic%20Web%20-%20x402%20security%20analysis.md) · tier 2 · paper · 2026
- [Intelligent Commerce on Visa Acceptance Platform — Developer Guide](../sources/AI%20infrastructure%20security/2026-10-15/Intelligent%20Commerce%20on%20Visa%20Acceptance%20Platform%20-%20purchase%20intent%20cancellation.md) · tier 2 · webpage · undated
- [Issuing authorizations](../sources/AI%20infrastructure%20security/2026-10-15/Issuing%20authorizations%20-%20Stripe%20denial%20and%20network%20fallback.md) · tier 2 · webpage · undated
- [Issuing transactions](../sources/AI%20infrastructure%20security/2026-10-15/Issuing%20transactions%20-%20Stripe%20capture%20survives%20card%20freeze.md) · tier 2 · webpage · undated
- [Manage Tokens (Mastercard Checkout Solutions)](../sources/AI%20infrastructure%20security/2026-10-15/Manage%20Tokens%20-%20Mastercard%20network%20deletion%20versus%20local%20deletion.md) · tier 2 · webpage · undated
- [Mastercard Digital Enablement API (OpenAPI specification v1.4.4)](../sources/AI%20infrastructure%20security/2026-10-15/Mastercard%20Digital%20Enablement%20API%20-%20token%20lifecycle%20v1.4.4.md) · tier 2 · webpage · undated
- [Protocol-Level Attacks on Agentic Commerce Platforms: A Cross-Platform Taxonomy, AIP-Bench, and Unified Defense](../sources/AI%20infrastructure%20security/2026-10-15/Protocol-Level%20Attacks%20on%20Agentic%20Commerce%20Platforms%20A%20Cross-Platform%20Taxonomy%2C%20AIP-Bench%2C.md) · tier 2 · paper · 2026
- [Signing the Transaction but Not the Decision: Whisper Attacks and a Binding Defense for AP2](../sources/AI%20infrastructure%20security/2026-10-15/Signing%20the%20Transaction%20but%20Not%20the%20Decision%20-%20AP2%20whisper%20attacks.md) · tier 2 · paper · 2026
- [The "Payment" HTTP Authentication Scheme (draft-httpauth-payment-01)](../sources/AI%20infrastructure%20security/2026-10-15/The%20Payment%20HTTP%20Authentication%20Scheme%20-%20MPP%20core%20draft.md) · tier 2 · standard · 2026
- [Zero-Trust Runtime Verification for Agentic Payment Protocols: Mitigating Replay and Context-Binding Failures in AP2](../sources/AI%20infrastructure%20security/2026-10-15/Zero-Trust%20Runtime%20Verification%20for%20Agentic%20Payment%20Protocols%20Mitigating%20Replay%20and.md) · tier 2 · paper · 2026
- [Agentic token framework: Driving trusted AI transactions](../sources/AI%20infrastructure%20security/2026-10-15/Agentic%20token%20framework%20-%20Mastercard%20Agent%20Pay%20Acceptance%20Framework%20(2025).md) · tier 3 · article · 2025
- [Cancel a PaymentIntent](../sources/AI%20infrastructure%20security/2026-10-15/Cancel%20a%20PaymentIntent%20-%20Stripe%20cancellation%20boundary.md) · tier 3 · webpage · undated
- [Control automated payments with scoped budgets (Managing agent spend)](../sources/AI%20infrastructure%20security/2026-10-15/Managing%20agent%20spend%20-%20MPP%20access%20keys.md) · tier 3 · webpage · undated
- [Delegated Payment Spec (Agentic Commerce Protocol)](../sources/AI%20infrastructure%20security/2026-10-15/Delegated%20Payment%20Spec%20-%20Agentic%20Commerce%20Protocol.md) · tier 3 · standard · undated
- [ERC-3009: Transfer With Authorization](../sources/AI%20infrastructure%20security/2026-10-15/ERC-3009%20Transfer%20With%20Authorization.md) · tier 3 · standard · 2020
- [Issuing for agents (Stripe Docs)](../sources/AI%20infrastructure%20security/2026-10-15/Stripe%20Issuing%20for%20agents.md) · tier 3 · webpage · undated
- [Poisoned Mandates: Stealing Agency from Agentic Commerce](../sources/AI%20infrastructure%20security/2026-10-15/Poisoned%20Mandates%20-%20DEF%20CON%2034%20AI%20Village%20poster.md) · tier 3 · webpage · 2026
- [Tempo Session Intent for HTTP Payment Authentication (draft-tempo-session-00)](../sources/AI%20infrastructure%20security/2026-10-15/Tempo%20Session%20Intent%20-%20MPP%20payment%20channels.md) · tier 3 · standard · 2026
- [Visa Intelligent Commerce (Visa Developer overview)](../sources/AI%20infrastructure%20security/2026-10-15/Visa%20Intelligent%20Commerce%20-%20developer%20overview.md) · tier 3 · webpage · undated
- [Whispers of Wealth: Red-Teaming Google's Agent Payments Protocol via Prompt Injection](../sources/AI%20infrastructure%20security/2026-10-15/Whispers%20of%20Wealth%20-%20red-teaming%20AP2%20via%20prompt%20injection.md) · tier 3 · paper · 2026
- [x402 SDK Security Advisory (GHSA-qr2g-p6q7-w82m)](../sources/AI%20infrastructure%20security/2026-10-15/GHSA-qr2g-p6q7-w82m%20-%20x402%20SDK%20Solana%20facilitator%20advisory.md) · tier 3 · webpage · 2026
- [x402 SDK vulnerable in outdated versions in resource servers for builders (GHSA-3j63-5h8p-gf7c)](../sources/AI%20infrastructure%20security/2026-10-15/GHSA-3j63-5h8p-gf7c%20-%20x402%20SDK%20resource%20server%20advisory.md) · tier 3 · webpage · 2025
