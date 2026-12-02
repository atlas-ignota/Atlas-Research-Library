---
type: source
kind: paper
title: "Five Attacks on x402 Agentic Payment Protocol"
author: ["Li, Zelin","Wang, Qin","Wang, Zhipeng"]
issued: "2026-05-12"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.11781"
arxiv: "2605.11781"
accessed: "2026-10-15"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
doi: "10.48550/arXiv.2605.11781"
---

# Five Attacks on x402 Agentic Payment Protocol

**Provenance.** arXiv preprint v1 (12 May 2026), read in full from the PDF (`fetch-source`, 17 pages including the proof appendix). It was a lead in logs/codex-1.md from the October 14 payment-checks run. Bibliographic fields come from `bib`.

**Who is behind it.** The authors are blockchain-security researchers at Ohio State University, CSIRO (Australia) and the University of Manchester (byline, p.1). Qin Wang also co-authors "SoK: Blockchain agent-to-agent payments" (arXiv 2604.03733, their ref. [2]). No funding statement appears. The authors test their own testbed and anonymise the four live endpoints they used. They report the findings to Coinbase through HackerOne (reports #3679163, #3679179 and #3679220, p.2) but give no vendor response.

## Facts
- The paper presents x402 as payment "without API keys, account setup, or human intervention" (§1, p.1). The payer is a signing wallet, and the paper models no principal identity above the payment payload. Original description, as of May 2026. ^f1
- The paper calls the payment header "a bearer-style payment capability that can be replayed or cached by intermediaries" (§1, p.1). Anyone who sees `X-PAYMENT` can try to use it. Original analysis. ^f2
- **Settlement preemption, live test.** On Base Sepolia the authors took an exposed authorization and submitted it themselves. The transfer "succeeds ... consumes the nonce, and charges the payer 0.0001 testnet USDC", after which the endpoint's own settlement failed and the request "returns HTTP 402" (§4.2, pp.9–10). The cause is EIP-3009 `transferWithAuthorization`, which any observer can submit; the `x402ExactPermit2Proxy` contract also "omits caller restriction in settle()", while `x402UptoPermit2Proxy` binds the facilitator (§4.6, p.12). Original experiment, testnet, May 2026. ^f3
- **Replay against a live endpoint.** The authors replayed one payment header in 1,000 concurrent requests to a live Base Sepolia endpoint and got "248 HTTP-layer grants and 1 on-chain settlement" in "the strongest positive round" (§4.3, p.10). Settlements were counted from balance changes, which "may miss settlements that occur outside the observation window" (§6.2). Original, testnet. ^f4
- **SDK audit.** The authors audited three SDK families: Coinbase's TypeScript reference, a third-party Python SDK and a third-party Rust SDK. They report "11 vulnerabilities across five classes" (§1). "None of the audited stacks binds payments to the intended resource", and pay_id idempotency is absent, except in the Rust SDK's pessimistic mode (§4.6, p.12). Original audit, as of May 2026. ^f5
- **Discovery manipulation.** A single attacker listing with crafted metadata was chosen 71.8% of the time on MiniMax-M2.7, 69.4% on GPT-5.3 and 68.8% on Sonnet 4.5. Five Sybil listings raised the aggregate selection rate "from 27.5% at r=1 to 60.2% at r=5" (§4.5, p.11). This was tested on an emulated Bazaar-style catalogue of x402scout.com endpoints. ^f6
- **Registry concentration.** An April 2026 live-registry snapshot held "13,760 endpoints across 420 domains", and one domain accounted for 77.5% of registrations (§4.5, pp.11–12). Original measurement. ^f7
- **Expired authorizations are refused.** On live endpoints, "expired timestamps are blocked by the facilitator's off-chain validBefore check before any on-chain call" (§4.6, p.12). The only time limit the paper finds on a signed authorization is its validity window. Original observation. ^f8

## Views
- Li, Wang and Wang argue that "x402 should be treated as a cross-layer security protocol, not merely as an HTTP payment wrapper" (§1). They propose six mitigations (Table 6), including a signed facilitator field with `msg.sender == witness.facilitator` (M2) and single-use claims bound to the resource (M3). The proposals follow from their formal model and testbed. Adoption is not shown. ^v1
- They recommend at least 3 confirmations for resources under $1 and at least 12 for resources over $10 on Base (Corollary 10). They say their revert-grant figures should be read "as controlled estimates rather than live-network frequencies" (§6.2). This is model-based guidance. ^v2

## Summary
This paper formalises x402's flow (client, resource server, facilitator, blockchain) and defines four properties: authorization soundness, payment–service correspondence, replay resistance and facilitator k-atomicity. It then instantiates five attacks against them:
- **revert-grant:** the server grants the resource before settlement is final;
- **settlement preemption:** an observer settles a copied authorization first, so the payer pays but gets nothing;
- **replay/idempotency:** one payment yields many HTTP grants;
- **proxy/cache leakage:** paid content is served to unpaid clients;
- **discovery manipulation:** metadata and Sybil listings steer agents to attacker servers.

The experiments mix a local Hardhat chain, Base Sepolia and four anonymised live testnet endpoints.

The paper's importance is indirect. x402 has no principal above the wallet, and the signed payload is a bearer instrument. That means "who is responsible" reduces to "who holds the key". The only built-in limit on a signed authorization is its `validBefore` window plus single use of the nonce. The paper never discusses revoking a payment once it is signed. It also shows that whoever sees a payload can redirect its consequences: in preemption the payer is charged with no service, and under replay the service is delivered many times for one payment. Payment records therefore do not reliably match service actually consumed.

## Key numbers
- Over 25,000 payment requests across 48 configurations (§1).
- Revert-grant probability at zero confirmations reaches 5.18% with an injected 5% reorganisation probability and 400 ms delay, 5,000 requests per condition (Fig. 6). This is a modelled rate.
- 248 HTTP grants against 1 settlement on a live testnet endpoint (§4.3; ^f4).
- 71.8% single-listing capture; 60.2% with five Sybils (§4.5; ^f6).
- 13,760 registered endpoints; one domain holds 77.5% (§4.5; ^f7).
- Attack costs: preemption about $10⁻² in L2 fees; replay needs one $0.001 payment (§4.7).

## Methods and limits
- Reorganisations were injected or modelled; none occurred naturally on testnet (§6.2).
- Fully malicious resource servers and server–facilitator collusion are out of scope (§6.5).
- Only metadata manipulation and Sybil flooding were validated for discovery; three further variants are left open (§6.5).
- Endpoints are anonymised, so the results cannot be tied to a named provider.
- Revocation, delegation and identity are not studied.

## Other versions
- Inbox draft (dot escher, 2026-10-14), path above. No later arXiv version was seen.
- Cited by [[A Formal Analysis of Agent Payment Protocols]] as ref. [16].

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Lead: logs/codex-1.md:19823. Read [v1 HTML](https://arxiv.org/html/2605.11781v1), §§1–6; checked matching arXiv metadata. Proof appendix and artifacts not independently validated.

**Who is behind it.** Ohio State; CSIRO; University of Manchester. Li, Wang and Wang: Ohio State, CSIRO and Manchester. Security-research preprint; self-evaluated testbed, not independent deployment certification.

### Facts

- In the strongest positive round, 1,000 concurrent testnet replays produced 248 HTTP grants and one estimated settlement . Settlement count uses balance changes and may miss later settlements . Source text: "strongest positive round" (§4.3, Evaluating Attack II). source edition 2026-05-12; original documented statement; checked 2026-10-15. ^c2i-20261015-122-f1
- The 5.18% revert-grant result uses 5,000 requests/condition, injected 5% reorganization probability and 400 ms delay . Results are controlled estimates rather than live-network frequencies . Source text: "controlled estimates rather than live-network frequencies" (§6.2, Threats to Validity). source edition 2026-05-12; original documented statement; checked 2026-10-15. ^c2i-20261015-122-f2

### Views

- Li and colleagues recommend signed resource/redeemer binding, pre-grant uniqueness and settlement-aware release (§5). Mechanistically motivated; not evidence of universal adoption or complete agent control. ^c2i-20261015-122-v1

### Summary

See f1–f2. Three SDK families/four testnet endpoints; cache and discovery tests concern different boundaries. No natural testnet reorganizations were observed. Fully malicious servers and server–facilitator collusion are excluded (§6).

### Key numbers

- In the strongest positive round, 1,000 concurrent testnet replays produced 248 HTTP grants and one estimated settlement . Settlement count uses balance changes and may miss later settlements . (§4.3, Evaluating Attack II).
- The 5.18% revert-grant result uses 5,000 requests/condition, injected 5% reorganization probability and 400 ms delay . Results are controlled estimates rather than live-network frequencies . (§6.2, Threats to Validity).

### Methods and limits

Importer sampled two primary-source quoted fact blocks; full independent replication was not performed.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

### Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

### Versions and access

- https://arxiv.org/abs/2605.11781v1
- https://arxiv.org/html/2605.11781v1
