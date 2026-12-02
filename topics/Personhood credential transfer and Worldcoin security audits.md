---
type: topic
title: "Personhood credential transfer and Worldcoin security audits"
areas: ["Epistemics and persuasion"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Personhood credential transfer and Worldcoin security audits

**Scope.** Transfer/diversion of credentials, account-market evidence as an adjacent comparison, Worldcoin privacy enforcement and bounded independent reviews of Orb/MPC implementations. [[Personhood credentials and remote identity verification]] covers issuance/uniqueness proposals and deployment; [[Remote identity proofing and biometric injection resistance]] covers biometric accuracy and attack tests; [[Social bot prevalence and detection]] covers account automation estimates. An ordinary or verified-status account sale is not automatically a transferable personhood credential.

## Overview

- **Worldcoin acknowledged credential diversion without establishing biometric duplication.** Its 2023 statement describes enrollment delivered to a third party's app and proposed QR/recovery changes; quoted black-market prices repeat other reporting, without a witnessed sale or effectiveness measurement. [Weeks 2023 f1–f3, v1](../sources/Epistemics%20and%20persuasion/2026-10-18/Sam%20Altmans%20Worldcoin%20rolls%20out%20fresh%20measures%20to%20combat%20black%20market.md).
- **Public marketplaces document advertised supply, not completed usable credential transfers.** Account listings, verified-status badges and KYC-ready advertisements are different populations; missing profiles cannot all be classified as bans. [Beluri et al. f1–f5](../sources/Epistemics%20and%20persuasion/2026-10-18/Exploration%20of%20the%20Dynamics%20of%20Social%20Media%20Account%20Sales.md), [Aliapoulios 2026 f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-18/Polymarket%20Account%20Farming%20on%20Telegram%20-%20Open%20Measures.md).
- **Independent audits have explicit system/version exclusions.** Orb code review excluded backends and field attestation; first MPC review excluded specification correctness and left queries unencrypted, while the later review examined only a V2 delta. None establishes a production uniqueness/error cohort. [Trail of Bits 2024 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Worldcoin%20Orb%20AppSec%20Code%20Review%20-%20Trail%20of%20Bits.md), [Least Authority 2024 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-18/Worldcoin%20MPC%20Protocol%20for%20Uniqueness%20Check%20-%20Least%20Authority%202024.md), [Least Authority 2025 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Worldcoin%20SMPC%20Protocol%20Third%20Review%20-%20Least%20Authority%202025.md).
- **A privacy order does not itself demonstrate finality or compliance.** BayLDA addressed plaintext iris-code storage and ordered remedial steps conditional on definitive status, reserving SMPC assessment separately. [BayLDA 2024 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-18/Worldcoin%20Foundation%20-%20BayLDA%20Iris%20Codes%20and%20SMPC%20Decision.md).

## Facts

### Credential diversion and adjacent account markets

- Ryan Weeks repeats BlockBeats' as-little-as-$30 claim for Cambodia/Africa in May 2023, without witnessing a completed transaction. Worldcoin's spokesperson acknowledged enrollment delivered to a third party's World App and described dynamic QR/signup changes. This establishes vendor acknowledgment of diversion, not stolen iris images or duplicated biometric enrollment. [Weeks 2023 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Sam%20Altmans%20Worldcoin%20rolls%20out%20fresh%20measures%20to%20combat%20black%20market.md).
- Beluri and colleagues collected 38,253 advertised account listings across eleven public markets, February–June 2024, with 11,457 visible profile links. Median asking prices varied from $14 Facebook to $759 YouTube; the paper's $157 abstract median and $120 conclusion disagree. No completed purchase is demonstrated. [Beluri et al. f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Exploration%20of%20the%20Dynamics%20of%20Social%20Media%20Account%20Sales.md).
- The same study identifies 185 advertised verified-status accounts, all YouTube without profile links, separately from 669 visible verified profiles. Its 2,259 missing/blocked statuses among linked profiles include states that can reflect deletion/renaming; 19.71% is not a verified suspension rate or detection clock. These badges are not evidence of personhood-credential validity. [Beluri et al. f4–f5](../sources/Epistemics%20and%20persuasion/2026-10-18/Exploration%20of%20the%20Dynamics%20of%20Social%20Media%20Account%20Sales.md).
- Open Measures found repeated KYC/account-farming advertisements from eight of the ten Telegram accounts most often mentioning Polymarket in its selected dataset since November 2025. Purported KYC-ready multi-platform accounts establish advertising, without sale completion, working verification or legal-market eligibility. [Aliapoulios 2026 f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-18/Polymarket%20Account%20Farming%20on%20Telegram%20-%20Open%20Measures.md).

- CloudSEK’s January 2024 account advertisements average $0.30 for fresh ordinary X accounts and $1,200–$2,000 for aged converted-to-Gold accounts. Six Gold listings were followed over one month; completed sales were unverified, and a thirty-day seller assurance is neither observed account survival nor suspension latency. [Desai 2024 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Gold%20Rush%20on%20the%20Dark%20Web%20-%20X%20Verified%20Account%20Prices.md)

- Thomas and colleagues actually purchased Twitter accounts in 2012–2013 at $0.01–$0.20 each, median $0.04. Dormant stock had median age thirty-one days and only 8% suspended before intervention; after coordinated action, already-suspended shares fell from 90% immediately to 54% two weeks later. These are dated inventory/rebound measures, without KYC credentials or individual abuse-to-suspension timing. [Thomas et al. 2013 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-18/Trafficking%20Fraudulent%20Accounts%20-%20Twitter%20Underground%20Market.md)

- CoinDesk inspected Worldcoin listings up to RMB499 for full KYC certification and records Worldcoin’s acknowledgement of a few hundred diverted enrollments. Listings are asking prices, geographic origin rests on social posts, and the repeated $20 low end lacks a recovered completed-sale record. [Gkritsi and Xiang 2023 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-18/Black%20Market%20for%20Worldcoin%20Credentials%20Pops%20Up%20in%20China.md)

### Legal privacy findings and separate compliance questions

- BayLDA's December 2024 decision reprimands plaintext iris-code storage from 24 July 2023 to 14 May 2024 and orders erasure/consent/deletion measures after definitive status. It reserves SMPC for a separate assessment; the read source does not establish finality or completed compliance. [BayLDA 2024 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-18/Worldcoin%20Foundation%20-%20BayLDA%20Iris%20Codes%20and%20SMPC%20Decision.md).

### Audited components and exclusions

- Least Authority's first MPC review covers two nodes and notes unencrypted queries; specification correctness is outside scope. Two issue/suggestion statuses are resolved, without removing those exclusions or validating end-to-end uniqueness. [Least Authority 2024 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-18/Worldcoin%20MPC%20Protocol%20for%20Uniqueness%20Check%20-%20Least%20Authority%202024.md).
- Trail of Bits reviewed Orb source and two devices, excluding all backends, future versions, employee threats and field attestation. Its favorable absence-of-exploit statement concerns the audited version; it is not a biometric accuracy or production impersonation study. [Trail of Bits 2024 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Worldcoin%20Orb%20AppSec%20Code%20Review%20-%20Trail%20of%20Bits.md).
- Least Authority's third SMPC review examines a limited V2 delta, excluding CPU/V3 work. Favorable review of iris-mask shares, two-eye deletion and encrypted handling coexists with a resolved specification suggestion and planned efficiency work; no production uniqueness cohort is supplied. [Least Authority 2025 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Worldcoin%20SMPC%20Protocol%20Third%20Review%20-%20Least%20Authority%202025.md).

## Views

- Worldcoin proposes rescanning/recovery to deter credential trade while acknowledging residual collusion; no post-change abuse or suspension-clock measurement follows. [Weeks 2023 v1](../sources/Epistemics%20and%20persuasion/2026-10-18/Sam%20Altmans%20Worldcoin%20rolls%20out%20fresh%20measures%20to%20combat%20black%20market.md).
- Open Measures argues off-platform coordination can evade an exclusively on-chain monitoring strategy. This is a mechanism hypothesis, not a measured failure of a deployed monitoring intervention. [Aliapoulios 2026 v1](../sources/Epistemics%20and%20persuasion/2026-10-18/Polymarket%20Account%20Farming%20on%20Telegram%20-%20Open%20Measures.md).
- Beluri and colleagues recommend monitoring accounts, marketplaces and payments; their platform-efficacy interpretation goes beyond ambiguous missing-profile statuses. [Beluri et al. v1](../sources/Epistemics%20and%20persuasion/2026-10-18/Exploration%20of%20the%20Dynamics%20of%20Social%20Media%20Account%20Sales.md).

## Contradictions

- Market listings, admitted app diversion, implementation review and a legal privacy finding address different links in the trust chain. They do not jointly establish the rate at which one person can transfer a currently accepted credential or retain access after recovery.

## Key numbers

- 38,253 advertised account listings are not completed sales; eight of ten selected Telegram accounts are not a prevalence denominator. [Beluri et al. f1](../sources/Epistemics%20and%20persuasion/2026-10-18/Exploration%20of%20the%20Dynamics%20of%20Social%20Media%20Account%20Sales.md), [Aliapoulios f1](../sources/Epistemics%20and%20persuasion/2026-10-18/Polymarket%20Account%20Farming%20on%20Telegram%20-%20Open%20Measures.md).

## Open questions

## Gaps

- Verified completed transfers, credential usability after sale, recovery/revocation clocks and actual collusion rates.
- Production biometric uniqueness/error measurements, complete backend/field-attestation coverage and privacy-order finality/compliance.

## Sources
- [Exploration of the Dynamics of Buy and Sale of Social Media Accounts](../sources/Epistemics%20and%20persuasion/2026-10-18/Exploration%20of%20the%20Dynamics%20of%20Social%20Media%20Account%20Sales.md) · tier 1 · paper · 2024
- [Worldcoin Orb AppSec Code Review: Security Assessment](../sources/Epistemics%20and%20persuasion/2026-10-18/Worldcoin%20Orb%20AppSec%20Code%20Review%20-%20Trail%20of%20Bits.md) · tier 1 · report · 2024

- [Black Market for Worldcoin Credentials Pops Up in China](../sources/Epistemics%20and%20persuasion/2026-10-18/Black%20Market%20for%20Worldcoin%20Credentials%20Pops%20Up%20in%20China.md) · tier 2 · article · 2023
- [Gold Rush on the Dark Web: Threat Actors Target X (Twitter) Gold Accounts](../sources/Epistemics%20and%20persuasion/2026-10-18/Gold%20Rush%20on%20the%20Dark%20Web%20-%20X%20Verified%20Account%20Prices.md) · tier 2 · report · 2024
- [Polymarket Taps Palantir for On-Chain Monitoring as Fraudulent Schemes Thrive Off-Chain on Telegram](../sources/Epistemics%20and%20persuasion/2026-10-18/Polymarket%20Account%20Farming%20on%20Telegram%20-%20Open%20Measures.md) · tier 3 · post · 2026
- [Sam Altman’s Worldcoin rolls out fresh measures to combat black market](../sources/Epistemics%20and%20persuasion/2026-10-18/Sam%20Altmans%20Worldcoin%20rolls%20out%20fresh%20measures%20to%20combat%20black%20market.md) · tier 3 · article · 2023
- [Trafficking Fraudulent Accounts: The Role of the Underground Market in Twitter Spam and Abuse](../sources/Epistemics%20and%20persuasion/2026-10-18/Trafficking%20Fraudulent%20Accounts%20-%20Twitter%20Underground%20Market.md) · tier 2 · paper · 2013
- [Worldcoin Foundation: BayLDA decision on iris codes and SMPC shares](../sources/Epistemics%20and%20persuasion/2026-10-18/Worldcoin%20Foundation%20-%20BayLDA%20Iris%20Codes%20and%20SMPC%20Decision.md) · tier 2 · report · 2024
- [MPC Protocol for Uniqueness Check: Security Audit Report — Worldcoin](../sources/Epistemics%20and%20persuasion/2026-10-18/Worldcoin%20MPC%20Protocol%20for%20Uniqueness%20Check%20-%20Least%20Authority%202024.md) · tier 2 · report · 2024
- [SMPC Protocol (Third Review): Security Audit Report — Worldcoin](../sources/Epistemics%20and%20persuasion/2026-10-18/Worldcoin%20SMPC%20Protocol%20Third%20Review%20-%20Least%20Authority%202025.md) · tier 2 · report · 2025