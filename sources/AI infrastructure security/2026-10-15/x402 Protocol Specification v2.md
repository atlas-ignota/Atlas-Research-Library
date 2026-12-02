---
type: source
kind: standard
title: "X402 Protocol Specification, Protocol Version 2 (with the upto scheme and sign-in-with-x extension)"
author: ["x402 team (Coinbase / x402 Foundation)"]
issued: 2025-12-09
publisher: "GitHub, coinbase/x402 (x402 Foundation)"
link: "https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# x402 Protocol Specification v2

**Provenance.** The x402 core specification, Protocol Version 2. Its version table dates v2.0 to "2025-12-9". I read the raw Markdown from the main branch on October 15, 2026, together with two companion documents in the same `specs/` folder: [`schemes/upto/scheme_upto.md`](https://github.com/coinbase/x402/blob/main/specs/schemes/upto/scheme_upto.md) and [`extensions/sign-in-with-x.md`](https://github.com/coinbase/x402/blob/main/specs/extensions/sign-in-with-x.md). All three files are mutable and were read at their state on that date. The specification links to github.com/x402-foundation/x402, which suggests the repository has moved to the x402 Foundation. Found by tracing the protocol behind the library's x402 measurement notes.

**Who is behind it.** Coinbase created x402. Its developer platform runs the dominant facilitator (CDP; see [[CDP Facilitator - Coinbase x402 screening]]). The version table names the "x402 team" and Ethan Niser (v0.2). Cloudflare co-founded the x402 Foundation, according to Cloudflare's blog post as cited in [[Free-Riding the Agentic Web - x402 security analysis]]; that post was not read. This is vendor-led specification text.

## Facts
- **Out of scope.** The spec excludes "Client-side budget management" and "Session handling mechanisms" (Document Scope, Out of Scope). For AI agents, "Budget management and spending controls" are listed as "(implementation-specific)" (§12.1). Original, v2. ^f1
- **Three roles.** The roles are Resource Server, Client ("Any application or agent") and Facilitator ("handles payment verification and blockchain settlement") (§3). The payer appears only as a wallet address, for example in the verify response's `payer` field (§7.1). ^f2
- **Exact scheme on EVM.** The authorization is EIP-3009 `TransferWithAuthorization` over `from`, `to`, `value`, `validAfter`, `validBefore` and `nonce`. `validBefore` is described as the "Unix timestamp when authorization expires" (§5.2.2; §6.1.1). The facilitator checks signature, balance, exact amount, time window and parameters, and runs a simulation (§6.1.2). ^f3
- **Replay protection.** §10.1 lists the EIP-3009 nonce, contract-level nonce enforcement, "Time Constraints: Authorizations have explicit valid time windows to limit their lifetime" and signatures. There is no section on revocation or cancellation. ^f4
- **Authentication.** "The protocol supports integration with authentication systems (e.g., Sign-In with Ethereum - SIWE) to enable authenticated pricing models where verified users receive discounted rates" (§10.2). ^f5
- **The upto scheme.** It authorizes "a transfer of up to a maximum amount", and each authorization "MUST be settled at most once" and "MUST have explicit validity time constraints" (`validAfter`, `deadline`). Out of scope are "Recurring payments" and "Open-ended allowances: Authorizations without time bounds or single-use constraints" (scheme_upto.md, Core Properties; Out of Scope). ^f6
- **Sign-in-with-x.** The extension lets "Clients prove control of a wallet address by signing a challenge message, allowing servers to identify returning users and skip payment for addresses that have previously paid". "The Facilitator is not involved". Nonces "MUST be unique. Server SHOULD track used nonces" (sign-in-with-x.md, Summary; Verification Logic). ^f7

## Views
- The specification presents multi-layer replay protection and "trust minimization" as security properties (Document Scope). It does not claim any principal binding. This is a design claim; external tests ([[Five Attacks on x402 Agentic Payment Protocol]], [[Free-Riding the Agentic Web - x402 security analysis]]) found replay and duplicate-grant failures in implementations. ^v1

## Summary
x402 v2 is a transport-agnostic payment handshake over HTTP, MCP and A2A, with CAIP-2 network identifiers. A server answers with PaymentRequired (scheme, network, amount, asset, payTo, maxTimeoutSeconds). The client sends a signed PaymentPayload. A facilitator verifies and settles it on-chain.

The only principal is the key that signs the transfer authorization. The only limits on a signed authorization are its exact amount (or maximum, under upto), its validity window and single use of its nonce. Budget management, sessions and spending controls are left to implementations. Identity comes in only through the optional sign-in-with-x extension, which proves wallet control to the server, not legal identity, and skips the facilitator.

The spec defines no way to withdraw a signed but unsettled authorization. ERC-3009 itself offers an optional on-chain `cancelAuthorization` ([[ERC-3009 Transfer With Authorization]]), but x402 does not mention it.

## Key numbers
- Version history: v0.1 2025-08-29; v0.2 2025-10-03; v2.0 2025-12-09 (Version History table).
- Example `maxTimeoutSeconds`: 60 (§5.1 example). Example authorization window: 65 seconds (`validAfter` 1740672089 to `validBefore` 1740672154).

## Methods and limits
Specification text only, read from a moving main branch. Scheme files for EVM, SVM and other networks were not read, apart from the upto overview. Not read: the payment-identifier, offer-and-receipt and HTTP message-signature extensions.

## Other versions
- v1 specification: `specs/x402-specification-v1.md` (not read). "When HTTP 402 Meets the Blockchain" analysed commit b4464ce (January 2026).
- Facilitator documentation: [[CDP Facilitator - Coinbase x402 screening]].
