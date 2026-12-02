---
type: source
kind: standard
title: "ERC-3009: Transfer With Authorization"
author: ["Kim, Peter Jihoon", "Britz, Kevin", "Knott, David"]
issued: 2020-09-28
publisher: "Ethereum Improvement Proposals"
link: "https://eips.ethereum.org/EIPS/eip-3009"
accessed: 2026-10-15
license: "CC0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ERC-3009: Transfer With Authorization

**Provenance.** A Draft Standards Track ERC, created 2020-09-28 and read on eips.ethereum.org with `fetch-source`. It is the token primitive that x402's EVM exact scheme uses ([[x402 Protocol Specification v2]]).

**Who is behind it.** Three named authors; the page does not state their affiliations. The specification's example signing domain is "USD Coin". The status is still "Draft".

## Facts
- **Signed transfers relayed by others.** It allows the user to "delegate the gas payment to someone else" and "transfer ERC-20 tokens to another address, and have the recipient submit the transaction" via EIP-712 signatures, with "random 32-byte nonces" (Abstract; Motivation). Original. ^f1
- **Cancellation is optional.** The `cancelAuthorization(authorizer, nonce, v, r, s)` function and the `AuthorizationCanceled` event appear under "Optional:" (Specification). The specification's comment calls it an "Attempt to cancel an authorization". ^f2
- **Front-running warning.** "It is possible for an attacker watching the transaction pool to extract the transfer authorization and front-run the transferWithAuthorization call"; `receiveWithAuthorization` "prevents this by performing an additional check that ensures that the caller is the payee" (Security Considerations). ^f3

## Views
- The authors recommend `receiveWithAuthorization` for contract callers (Security Considerations). x402's exact scheme uses `transferWithAuthorization` instead, a choice whose front-running trade-off [[Five Attacks on x402 Agentic Payment Protocol]] exploits (settlement preemption). ^v1
