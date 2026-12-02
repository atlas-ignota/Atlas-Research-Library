---
type: source
kind: standard
title: "Agent Payments Protocol (AP2) Specification, v0.2 (Agent Authorization Framework, Payment Mandate, Security and Privacy Considerations, Implementation Considerations)"
author: ["Google"]
publisher: "AP2 documentation (ap2-protocol.org)"
link: "https://ap2-protocol.org/ap2/specification/"
accessed: 2026-10-15
license: "Apache 2.0 (site footer: 'Copyright 2025 Google. Licensed under the Apache License, Version 2.0.')"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent identity, delegation and accountable gateways"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Agent Payments Protocol (AP2) Specification, v0.2

**Provenance.** This is Google's living AP2 documentation site, read on October 15, 2026 with `fetch-source`. Five pages were read: [Specification](https://ap2-protocol.org/ap2/specification/) (headed "Agentic Payment Protocol (v0.2)"), [Agent Authorization Framework](https://ap2-protocol.org/ap2/agent_authorization/), [Payment Mandate](https://ap2-protocol.org/ap2/payment_mandate/), [Security and Privacy Considerations](https://ap2-protocol.org/ap2/security_and_privacy_considerations/) and [Implementation Considerations](https://ap2-protocol.org/ap2/implementation_considerations/). The pages carry no publication date. "Beyond the Mandate" (arXiv 2608.23858, ref. [8]) dates GitHub release v0.2.0 to April 28, 2026. That date was not checked on GitHub, so `issued` is left blank. Found by following up the library's AP2 launch post.

**Who is behind it.** Google publishes the specification (Apache-2.0 footer). The September 2025 launch named more than 60 partner organisations ([[Powering AI commerce with Agent Payments Protocol AP2]]). This is vendor documentation for a protocol in which Google plays several roles, including agent platform and wallet. The security claims are design claims.

## Facts
- **v0.2 is a redesign.** v0.2 defines two mandate types: "Checkout Mandate and Payment Mandate" (Specification, Mandates). The September 2025 launch post had described Intent, Cart and Payment mandates. AP2 "operates as a security feature within a Commerce Protocol" and is "designed explicitly to be compatible with the Universal Commerce Protocol (UCP)" (Specification). Original, as read October 15, 2026. ^f1
- **Two ways a verifier trusts the user's consent.**
  - **User Credential:** an Issuer, for example a card issuer's digital payment credential, "is being trusted by the Verifier to ensure that the Trusted Surface constructs Mandates only after obtaining appropriate user consent".
  - **Trusted Agent Provider:** "the Agent Provider is being trusted by Verifiers directly", and the provider "MUST ensure that the Agent is not able to access the Agent Provider signing key" (Agent Authorization, User Credential and Trusted Agent Provider sections).

  The principal is therefore whoever holds a credential the verifier trusts, or whoever an agent provider vouches for. Original. ^f2
- **Autonomous mode.** In "Human Not Present (Autonomous)" mode the user approves open mandates carrying constraints and the agent's public key (`cnf`). The agent then signs the closed mandates itself. Verifiers "always receive a closed Payment and Checkout Mandate, regardless of the mode" (Specification, Modes). It is "RECOMMENDED to set the exp claim for these Mandates to the smallest value that will allow the Shopping Agent to complete the assigned task" (Specification, Autonomous). ^f3
- **Spending constraints.** Payment Mandate constraints include `payment.agent_recurrence` (frequency, `max_occurrences`), `payment.allowed_payees`, `payment.amount_range` and `payment.budget`. The budget is evaluated by "tracking the total amount spent using this Payment Mandate" (Payment Mandate, Constraints). `exp` is optional in the closed mandate schema. "Any unknown Constraints MUST be treated as failing evaluation" (Agent Authorization, Verification and Processing Rules). ^f4
- **No revocation mechanism.** The only defined lifecycle controls are `exp`, receipts and agent-side discipline: "Shopping Agents MUST NOT present any subsequent open Payment or Checkout Mandates without receiving a rejection receipt from the previous one" (Specification, Autonomous). On management, the text says: "As Mandates are long-lived, the Shopping Agent SHOULD provide a mechanism to manage active Mandates". It adds that management of delegated mandates on external Trusted Surfaces "is outside the scope of this specification" (Implementation Considerations, Mandate Management). No pages read define a revocation list, a status endpoint or issuer-side cancellation of an open mandate. ^f5
- **Double spend.** The Security Considerations page says "Credential Provider, Networks or MPPs MAY reject multiple overlapping Mandates, or invalidate previously issued payment tokens" (Double Spend). Revocation-like action is optional and left to payment-side parties. ^f6
- **Threat model.** "AP2 assumes that preventing prompt injection attacks is infeasible. Therefore, all LLMs and Agents MUST be considered potential attackers" (Security Considerations). ^f7
- **Disputes and delegation out of scope.** Mandates and receipts can be joined to give "a non-repudiable picture of the transaction". However, "Specific details of how this is used for dispute resolution, retention, and retrieval requirements are outside the scope" (Specification, Dispute Evidence). "Agent-to-Agent Delegation ... is outside the scope of the current specification" (Specification). ^f8

## Views
- Google's design view is that "constraint enforcement during closed Mandate verification ensures that the worst-case financial and logical impacts are strictly bounded" even if the LLM chooses badly (Security Considerations, Manipulated Discovery). The specification offers no measurement for this. External studies dispute it: [[Signing the Transaction but Not the Decision - AP2 whisper attacks]] reports that the human-present sample builds mandates with no constraints. ^v1
- Google says that limiting the duration of active mandates and notifying the user "is important to keep the User in control of their Shopping Agent" (Implementation Considerations). This is a SHOULD-level recommendation. ^v2

## Summary
AP2 v0.2 is an authorization layer. A Trusted Surface, a deterministic non-agentic interface, shows the user mandate content and returns signed SD-JWT mandates. The Checkout Mandate binds the merchant-signed checkout. The Payment Mandate binds the payment to that checkout through `transaction_id` and `checkout_hash`. In autonomous mode, the user signs open mandates that carry constraints and the agent's key, and the agent closes them per transaction.

Verifiers (merchant, credential provider, network, merchant payment processor) check the chain and the constraints in deterministic code and return signed receipts.

AP2 ties spending to a principal only through a trusted issuer credential or a trusted agent provider. It does not specify who the user is legally; that comes from the payment credential's existing KYC.

Withdrawal of authority is thin. There is optional expiry, recommended short lifetimes, receipt-gated sequencing enforced by the agent, budget tracking that needs verifier state, and an optional ability for payment parties to invalidate tokens. There is no revocation protocol for an open mandate, so a user or operator who wants to stop an agent mid-mandate has no specified way to reach every verifier.

## Key numbers
- 2 mandate types; 2 modes (Human Present and Human Not Present); 5 roles (Specification).
- 8 Payment Mandate constraint types (Payment Mandate page).
- 4 error codes for action authorization (Agent Authorization, Errors).

## Methods and limits
Specification only; there is no field data. The site is mutable and carries no visible date. An earlier v0.1 design (Intent, Cart, Payment mandates) is what some attack papers tested; see [[Whispers of Wealth - red-teaming AP2 via prompt injection]]. Pages not read: Flows, Checkout Mandate, Glossary, FAQ, samples.

## Other versions
- Launch post: [[Powering AI commerce with Agent Payments Protocol AP2]] (September 16, 2025; v0.1 terminology).
- Repository: github.com/google-agentic-commerce/AP2. Its security-advisories page shows none published, according to the discovery sub-agent.
