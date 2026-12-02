---
type: source
kind: paper
title: "Free-Riding the Agentic Web: A Systematic Security Analysis of x402 Payments"
author: ["Ling, Shengchen", "Huang, Yihang", "Du, Yuefeng", "Chen, Yuan", "Zhou, Yajin", "Wu, Lei", "Wang, Cong"]
issued: 2026-05-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.30998"
arxiv: "2605.30998"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Free-Riding the Agentic Web: A Systematic Security Analysis of x402 Payments

**Provenance.** arXiv v2 (22 June 2026; v1 29 May 2026), fetched as a PDF. A reading sub-agent summarised the whole paper. I re-read §§1–2.1, 3.1–3.2, 4.1–4.4, 6 and Appendix A in the extracted text and took every quote below from it. It was found through a discovery search and is also cited as ref. [17] in [[A Formal Analysis of Agent Payment Protocols]].

**Who is behind it.** The authors are security researchers at City University of Hong Kong, Zhejiang University and CUHK. Ling, Zhou, Wu and Wang also wrote the x402 measurement study [[How Agentic Is Agentic Commerce - x402 measurement]]. No funding statement or venue is given in the extracted text. The authors test SDKs and deployments run by others, but only through their own merchants and accounts (Appendix A).

## Facts
- **Scale and integration.** "As of May 2026, the Dune dashboard [18] attributes approximately 130 million all-time transactions to x402". The paper lists Google AP2, Cloudflare Agents, Stripe and AWS Bedrock as native integrators (§1). This repeats the Dune and hashed_official dashboards. Its footnote 1 gives facilitator shares: "CDP 32.7%, Dexter 24.7%, PayAI 13.5%" (mid-May 2026). ^f1
- **Cross-resource substitution (F1).** The EIP-3009 exact-scheme authorization "commits to payee, value, and validity window but not to the resource". The census found "38% of hosts (331 of 868) exposing same-price sibling clusters" (§4.1.3). In controlled tests, "a signature minted for r_a accessed an equal-priced r_b in all 100 rounds" (§4.1.3). Across the four official Coinbase SDKs, "none enforces a sound resource-binding check" (§4.1.2). Original. ^f2
- **Duplicate settlement (F2).** "On the official CDP facilitator on Base mainnet, accessed through our own merchant ..., fifty rounds of 20 concurrent requests each produced duplicate service delivery in 6% of rounds" (§4.2). The authors call the race "invisible on-chain", with "zero duplicate nonces" (§4.2). One facilitator operator relays settlement for "195 of 263 active Base merchants (74%)" (§4.2). The paper later says this figure is inferred, not independently confirmed (Appendix F, per the sub-agent's reading; not re-read). Original. ^f3
- **The upto scheme is an allowance without per-call nonces.** "An upto authorization is a delegated allowance whose per-deduction settlements carry no nonce. Security therefore degrades from a cryptographic proof of a specific payment event to a stateful check of a remaining limit" (§4.3.1). Original analysis of the upto scheme. ^f4
- **Payment can fail after the work is done.** The merchant is "an unsecured creditor": payment "can still fail by allowance revocation, balance transfer, rate-limit rejection" after compute is spent (§4.3.2). Original. ^f5
- **Allowance overdraft (F3).** On "the Thirdweb x402-ai-inference deployment (Arbitrum One)", a 50-request burst on a 10,000-wei allowance had all requests verify and execute "but only 4 settle (1,057 wei), 46 reverting on overdraft, for a leakage ratio ... = 97.76%" (§4.4). A $1.00 authorization replayed serially "yields up to 99 unauthorized calls", reproduced "in 10/10 trials" (§4.4). An authorization that is never settled stays "replayable to signature expiry (24h default)" (§4.4). Original, live mainnet with less than $1.00 total spend (Appendix A). ^f6
- **Disclosure.** "We disclosed the four implementation-layer findings (F1–F4) to Coinbase (November 2025, via HackerOne) and Thirdweb (January 2026, via email)" (Appendix A). No vendor response is reported. ^f7

## Views
- Ling and colleagues argue that x402 deployments "frequently exceed their documented safe envelope" (§7). They propose per-flaw mitigations: sign a hash of the request, use an atomic check-and-lock, and release content only after settlement confirms. Their composed defence is claimed to cut per-call reasoning cost by 47% at 2.8% overhead (abstract). The 8.7×→0.9× attacker-leverage inversion "is a Stackelberg-equilibrium prediction", not a measurement (§6.1). ^v1
- They list "agent identity and payment provenance" as "an open surface that zero-knowledge primitives could close" (§6.2). The paper says this in passing as future work; it does not analyse it. ^v2

## Summary
The paper tests deployed x402 (Coinbase SDKs, the CDP facilitator, Thirdweb's pay-per-token inference endpoint) against five invariants: payment integrity, value consistency, context binding, authorization uniqueness and execution conservation. It assigns each flaw to the protocol, SDK or deployment layer.
- **F1, cross-resource substitution** (protocol): the signature does not name the resource.
- **F2, duplicate-settlement race** (SDK). Third-party GitHub issues #1062 and #1805 later reported it in production.
- **F3, allowance overdraft on upto** (protocol): no nonce per deduction.
- **F4, denial of settlement** (deployment): rate limits and disconnects after streamed output.
- **F5, impossibility result:** output-only pay-per-token pricing cannot be both fair to honest users and robust to hidden "thinking"-token inflation.

The useful material is in the upto scheme and the allowance model. A signed spending cap is a stateful allowance checked against a snapshot. It is neither reserved nor revoked atomically. The client can revoke the on-chain allowance or move its balance mid-request, which is an attack from the merchant's side. In the other direction, an unsettled authorization stays replayable until its 24-hour default expiry, so a principal's signature keeps working after the principal might want it stopped. The paper does not discuss identity: x402's threat model is described as anonymous-wallet.

## Key numbers
- About 130 million all-time x402 transactions as of May 2026 (§1, repeating Dune; ^f1).
- 24,875 registry resources; 868 hosts; 38% with same-price clusters (§4.1.3; ^f2).
- 6% duplicate delivery on CDP mainnet, 50 rounds × 20 requests (§4.2; ^f3).
- 97.76% leakage in the overdraft test; 99 unauthorized calls from a $1 cap (§4.4; ^f6).
- 39 declared upto resources (0.79% of de-duplicated resources) across 8 merchants (§4.4).

## Methods and limits
- Exposure census, not active exploitation of third parties (§6.1).
- The thinking-token ratios are calibrated from published research. The live peak and the calibrated peak are reported separately, with n = 5 adversarial prompts per model (§6.1).
- The abstract says "four flaw classes" while the introduction says "five"; F5 is an impossibility result.
- The paper does not cite the concurrent [[Five Attacks on x402 Agentic Payment Protocol]] or [[When HTTP 402 Meets the Blockchain - x402 facilitator risks]] (sub-agent check of the reference list).
