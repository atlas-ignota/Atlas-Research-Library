---
type: source
kind: paper
title: "When HTTP 402 Meets the Blockchain: Risks on Emerging x402 Payments"
author: ["Wang, Qinying","Yang, Yong","Chen, Yuan","Ji, Shouling","Payer, Mathias"]
issued: "2026-07-21"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.19545"
arxiv: "2607.19545"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls","Agent compute purchasing and onboarding"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
doi: "10.48550/arXiv.2607.19545"
---

# When HTTP 402 Meets the Blockchain: Risks on Emerging x402 Payments

**Provenance.** arXiv v1 (21 July 2026), read in full from the PDF (`fetch-source`). The arXiv journal-reference field says "USENIX Security 2026", and [[A Formal Analysis of Agent Payment Protocols]] cites it as published in the 35th USENIX Security Symposium. It was a lead from logs/codex-1.md (October 14 run). Full text: When HTTP 402 Meets the Blockchain - x402 facilitator risks - Full text.

**Who is behind it.** Systems-security researchers from EPFL's HexHive group (Payer) and Zhejiang University (Ji), plus an independent researcher. Funding (§11) comes from a Chinese national AI megaproject, the Swiss NSF and NSFC. There is no vendor funding. The authors evaluate their own black-box tool, X402SCOPE. They report "engaging with Coinbase" to fold their rule checks into development workflows (§8), so their stance is cooperative with the vendor, not adversarial.

## Facts
- **Facilitators.** The x402 specification defines "three roles: clients (customers), servers (merchants), and facilitators (trust-bearing intermediaries)" (§1). Facilitators verify payment proofs and submit settlement on-chain, paying the gas. Original description, as of the January 2026 x402 spec revision (their ref. [16], commit b4464ce). ^f1
- **Violations found.** Across 15 facilitators the tool "identif[ied] 49 security rule violations, which translate into 31 previously unknown vulnerabilities". It reports that "every evaluated facilitator violates at least one rule, and every rule is violated by at least one platform" (§1; §6.1). The 15 facilitators are "used by over 60K sellers and 360K buyers" and account for "99% of x402 transactions" in the measurement window (abstract; §1). Original black-box study, January 2026. ^f2
- **Reference SDKs grant on verification.** "All seven official Coinbase reference server SDKs lack rollback for post-verification side effects. The official Flask SDK (v0.2.1) even releases the protected resource after verification, regardless of later settlement failure" (§4). Original audit. ^f3
- **Asset theft through ERC-6492.** A "top-volume x402 facilitator" accepted attacker-supplied deployment metadata. This turned settlement "into an arbitrary-call primitive funded and signed by the facilitator". The API "may report settlement failure even when the attacker-specified transaction has already been broadcast and confirmed" (§6.3). The authors validated this only up to a token-approval transaction: they "did not perform any subsequent transfer" (Ethical Considerations). Original. ^f4
- **Settlement is final.** "Once an on-chain payment is settled, it is effectively irreversible and lacks chargeback/dispute-style rollback mechanisms" (§2.3). The paper contrasts this with card authorization and capture. Original analysis. ^f5
- **Malicious facilitators are not custodians.** "The facilitator is not a custodian: the buyer signs the payment payload ... so the facilitator cannot directly move buyer funds beyond the signed authorization" (§8). Malicious or colluding facilitators are out of scope. Original. ^f6
- **On-chain measurement.** The dataset covers 91,507,800 Base and 28,171,386 Solana transactions that touch registered facilitators, from May 2025 (Base blocks 30M–40M) (§7). Coinbase's facilitator accounts for "77.17M transactions and $26.85M in payment volume" (§7.1; Table 1). Only "3,629 (6.77%)" of 53,576 servers use more than one facilitator (§7.1). Original measurement through about December 26, 2025. ^f7
- **Fees and failed settlements.** Settlement attempts "burned over $202K in gas and fees, including $5.8K from reverting submissions alone" (§1). On Base, the largest revert cause is "authorization being used or canceled" (56.2%). Of those reverts, 1,047,753 come from 57 senders (§7.2). The authors say this skew "is consistent with automated replay by a small set of entities" but cannot rule out benign causes. Original. ^f8
- **Short validity windows.** Many facilitators accept proofs with only 3–7 seconds of remaining validity (`validBefore − now`). Such short windows can make proofs expire between verification and settlement (§6.2; Table 2). Original measurement. ^f9
- **Disclosure.** Findings were reported in January 2026 to 14 of 15 parties. One, xEcho, had no security contact. "As of February 6, 2026, Coinbase, PayAI, and Mogami have acknowledged our reports and confirmed six distinct vulnerabilities" (Ethical Considerations). Original. ^f10

## Views
- Wang, Yang, Chen, Ji and Payer conclude that "non-standardized semantics of being 'paid' and 'safe to settle' lead to check–execute mismatches" and that x402 needs "a shared, rule-based security baseline" (§10). This rests on their rule violations across all 15 facilitators. ^v1
- They recommend three mitigations (§8): bind verification to settlement (nonce reservation, re-checks before settlement); treat client fields as hostile execution inputs; and bound sponsor-paid costs. They also say servers "should gate fulfillment on settlement success or implement explicit rollback". They treat malicious facilitators as a trust problem, to be handled through "reputable facilitator selection, on-chain settlement cross-checking ... fallback facilitators, or self-hosting" (§8). ^v2
- They read facilitator concentration as fragility: "flaws in a leading facilitator translate into systemic exposure" (§7.1). ^v3

## Summary
The paper studies the x402 facilitator, the intermediary that most merchants rely on to verify signed payment proofs and settle them on Base or Solana. It derives eight facilitator rules, SR1–SR8. Four cover authorization correctness: match requirements, authentic signature, freshness, success only when settled. Four cover execution safety: fail fast on meaningless or unsettleable proofs, bound sponsored gas, re-verify before settling, and allow only expected on-chain semantics. It then tests 15 production facilitators black-box with X402SCOPE, mostly on testnets, using the authors' own wallets. Every facilitator broke at least one rule. The authors derive four attack classes:
- **free shopping:** service released without settled payment;
- **asset theft:** ERC-6492 calldata or Solana token-account injection;
- **service denial:** forcing failed, sponsor-paid settlements;
- **gas abuse:** sponsor-paid contract deployment.

An on-chain measurement of about 119 million transactions adds ecosystem context: heavy concentration on Coinbase's facilitator, about $202K in sponsor-paid fees, and replay-like revert patterns.

For delegation and revocation, the important point is what x402 lacks. The payer is a wallet and its signature. A facilitator vouches only that a proof is well-formed and settled; it does not vouch for any principal behind it. Once settled, a transfer has no chargeback route. The only pre-settlement controls are the authorization's validity window and nonce. The measured "used or canceled" revert class shows that ERC-3009's nonce consumption and cancellation do operate on-chain. The paper does not separate cancellations from replays.

## Key numbers
- 15 facilitators; 49 rule violations; 31 attack instances (§6.1–6.2; ^f2).
- 14 of 15 facilitators violate SR5 (fail-fast) and SR7 (re-verify before settle); 9 violate SR8 (§6.1).
- 119.7 million transactions measured (91.5M Base, 28.2M Solana) (§7; ^f7).
- Revert rate 1.99% on Base and 0.018% on Solana (Table 4).
- Sponsor fees about $202K, of which $5.8K came from reverts (§1, §7.2; ^f8).
- 6.77% of servers use more than one facilitator (§7.1).
- 37,959 facilitator-funded Solana token-account creations, about $9,489.75 locked as rent (Table 5 text, §7.2).

## Methods and limits
- **Black-box testing.** The authors report "an SR pass means that the facilitator passed our implemented checks, not that it is generally secure" (§6.1). Precision and recall are undefined.
- **Ethics limits.** Free shopping and service denial on third-party merchants were reported as high-risk evidence, not exploited.
- **Measurement.** Matching relies on facilitator addresses and has no ground truth for attacks. Unregistered facilitators are missed.
- **Date inconsistency.** §6 says endpoints were enumerated "as of January 28, 2025", but x402 launched in May 2025 and disclosure was in January 2026, so the year is probably a typo for 2026. This is unresolved.
- **Out of scope.** Delegation and identity of the human principal are not studied.

## Other versions
- USENIX Security 2026 (arXiv journal reference). The proceedings version was not read.
- Inbox draft (dot escher, 2026-10-14), path above.
- Artifacts: public Zenodo record 20328961 and github.com/HexHive/x402scope; a restricted Zenodo record holds the exploit code.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Lead: logs/codex-1.md:19822. Read [v1 HTML](https://arxiv.org/html/2607.19545v1), §§1–11, ethics and artifact sections. Complete author list from the matching arXiv abstract page; HTML byline is incomplete. No artifact execution.

**Who is behind it.** Academic security researchers; EPFL/Zhejiang and independent affiliations. Chinese and Swiss research funding (§11). Authors evaluate their own testing framework.

### Facts

- Original black-box study reports 49 rule violations across 15 facilitators . The 31 attack instances mix bounded validation and high-risk evidence, not 31 demonstrated harmful incidents . Source text: "49 rule violations" (§6.1, Security Rule Violations). source edition 2026-07-21; original documented statement; checked 2026-10-15. ^c2i-20261015-150-f1
- Asset-theft validation did not perform any subsequent transfer after approval (Ethical Considerations; same report). Service exhaustion and third-party unpaid access were not exercised. Source text: "did not perform any subsequent" (Ethical Considerations, Bounded high-impact validation). source edition 2026-07-21; original documented statement; checked 2026-10-15. ^c2i-20261015-150-f2

### Views

- Wang and colleagues recommend binding verification to settlement and constraining sponsored execution (§8). Strong mechanism relevance; recommendations are not deployment-wide assurance. ^c2i-20261015-150-v1

### Summary

See f1–f2. HTTP/on-chain oracles test selected checks; malicious facilitators are outside scope. Historical ledger patterns lack attack ground truth. Chronology is unresolved: §6 dates endpoint enumeration to January 28, 2025; §7 dates the protocol proposal to May 2025. Neither date is repaired here.

### Key numbers

- Original black-box study reports 49 rule violations across 15 facilitators . The 31 attack instances mix bounded validation and high-risk evidence, not 31 demonstrated harmful incidents . (§6.1, Security Rule Violations).

### Methods and limits

Importer sampled two primary-source quoted fact blocks; full independent replication was not performed.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

### Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Original f2 exact wording is present across an extraction line break. Use short fragment 'did not perform any subsequent' or normalize only the PDF-style wrap, with transfer in paraphrase.

### Versions and access

- https://arxiv.org/abs/2607.19545v1
- https://arxiv.org/html/2607.19545v1
