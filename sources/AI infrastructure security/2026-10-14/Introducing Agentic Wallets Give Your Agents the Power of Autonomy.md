---
type: source
kind: webpage
title: "Introducing Agentic Wallets: Give Your Agents the Power of Autonomy"
author: ["Reppel, Erik","Nickerson, Josh"]
issued: 2026-02-11
publisher: "Coinbase"
link: "https://www.coinbase.com/developer-platform/discover/launches/agentic-wallets"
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

# Introducing Agentic Wallets: Give Your Agents the Power of Autonomy

## Provenance

Imported from the dot/escher draft `Introducing Agentic Wallets - Coinbase autonomy and authentication boundaries.md`. Two fact blocks were independently checked in [original publisher text in the web tool](https://www.coinbase.com/developer-platform/discover/launches/agentic-wallets). Earlier reading scope and additional analysis below are inherited and remain unreviewed. Vendor launch and linked [CLI quickstart](https://docs.cdp.coinbase.com/agentic-wallet/cli/quickstart), read directly from the topic's unread lead. The documentation contains AI-reader navigation instructions, which were not treated as orders. No software installed or transactions attempted.

## Who is behind it

Coinbase's product authors describe their own service. Strong evidence of advertised interfaces; interested marketing, not independent assurance.

## Facts

- Coinbase advertises spending controls: "Session caps" and "Transaction limits" (launch, Smart Security Guardrails). As of 2026-02-11; original product claims, not tested enforcement. ^f1

- Coinbase claims "Private keys remain in secure Coinbase infrastructure" (same section). As of 2026-02-11; original architecture claim, not an attestation audit. ^f2

## Views

- Reppel and Nickerson present automated resource payments as enabling agent autonomy. Moderate weight on intended product use, low weight on claims of self-sustaining autonomy without runtime evidence. ^v1

## Summary

The launch describes a payment component for agent workflows, not proof that an agent can independently sustain a rogue deployment. Coinbase advertises programmable spending caps, transaction-risk screening and separation of signing keys from model prompts. Its intended uses include paying for compute and APIs. These are relevant financial affordances but do not identify which sellers accept payment, their provisioning checks, or their ability to terminate running workloads.

The quickstart makes the entry boundary more concrete: an email-linked wallet is authenticated through an emailed code. It documents paid API requests, payment-service search, transfers, and session persistence. The page does not establish that email authentication verifies a legal principal, nor does it establish that no additional checks occur elsewhere. Likewise, disabling persistence is not documented here as retroactive cancellation of completed payments or independently provisioned compute.

Distinguish a governance proposal, an implemented process, and evidence that the process changes outcomes. Funding and adoption decisions need named responsibilities, access to evidence, and a way to observe whether identified problems lead to effective correction.

## Key numbers

- Coinbase advertises spending controls: "Session caps" and "Transaction limits" (launch, Smart Security Guardrails). As of 2026-02-11; original product claims, not tested enforcement. (Facts f1)

- Coinbase claims "Private keys remain in secure Coinbase infrastructure" (same section). As of 2026-02-11; original architecture claim, not an attestation audit. (Facts f2)

## Methods and limits

Two first-party pages compared; no account, funding, screening, cap-bypass, or end-to-end revocation test. KYT transaction screening should not be relabeled KYC identity verification.

## Source check

Checked ^f1 and ^f2 on 2026-10-14. Other draft fact blocks were omitted.

