---
type: source
kind: paper
title: "How Agentic Is Agentic Commerce? A Population-Scale Measurement of x402 Adoption and Authenticity"
author: ["Ling, Shengchen","Zhou, Yajin","Wu, Lei","Wang, Cong"]
issued: 2026-07-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.12575"
arxiv: "2607.12575"
license: "CC BY 4.0 linked by arXiv; conflicting redistribution notice in PDF"
accessed: 2026-10-14
tier: 1
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls","Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# How Agentic Is Agentic Commerce? A Population-Scale Measurement of x402 Adoption and Authenticity

**Full-text restriction.** The PDF's p.1 ACM notice says redistribution/posting "requires prior specific permission and/or a fee". Although arXiv links a CC BY 4.0 license, the notices conflict. Under the library's explicit instruction for documents bearing such a notice, no full-text reproduction was made.

**Provenance.** New paper found by tracing claims that x402 transaction counts demonstrate autonomous economic activity. The reading agent checked main methods/results, limitations and Appendices B–C; the parent also read the opening and measurement sections of the helper-fetched v1 PDF. Bibliography verified with the supplied bib helper on 2026-10-14. arXiv lists only v1; the ACM DOI in the PDF is a placeholder and is not recorded as a valid DOI.

**Who is behind it.** Ling and Wang are affiliated with City University of Hong Kong, Zhou with Chinese University of Hong Kong, and Wu with Zhejiang University. Their relevant work here is empirical security/network measurement. No funding disclosure was found in the read text. Treat as a preprint; the template journal imprint and placeholder DOI do not establish a published journal version. There is no ground-truth census of autonomous or operator-free buyers.

## Facts

- The Base census covers 2025-09-17 through 2026-06-23: 280 days, "136,708,672 settlements" and $44,121,383.81 of gross settled value (§3.1; Table 3, p.23). As of 2026-06-23; original on-chain measurement, not a count of independent purchases or agents. ^f1
- Classification finds "21.20% provably fictitious", 63.78% internal settlement within a linked cluster and 15.02% unattributed (§§4.2–4.3, pp.9–11). Same cutoff; original analysis. The three percentages refer to settlement count. Internal does not mean proven fake, and unattributed does not mean genuine. ^f2
- The methods state that the trace proves "never that a settlement is genuine" (§2.2.2, p.4). Same cutoff; original limitation. Service delivery, demand and unobserved control relationships are outside the ledger. ^f3
- "Common funding identifies clusters" (§2.2.2, p.5), but does not certify one operator. Same cutoff; original clustering caveat, especially for custodial funding. ^f4

- Base payer, recipient and payer-value "Gini" coefficients are respectively 0.98702, 0.99808 and 0.98872 (Table 1, p.7). Same cutoff; original distribution measurements, not autonomy scores. ^f5

- Unattributed value is $12,835,401.84; a subset of "$187,861.35" reaches named catalogue services (§4.3, pp.10–11). The fictitious category contains 54.08% of gross value, leaving $20,258,746.09, or 45.92%, not proven manufactured. Same cutoff; original value denominators, without observation of delivered services or independent control. ^f6

- Clustering sensitivity reduces the combined fictitious/internal settlement-count share from 84.98% to "72.38%" when singly corroborated clusters are allowed to be possibly independent (Appendix B). Same cutoff; original sensitivity analysis, not recall against operator-free agents. ^f7

## Views

- Ling, Zhou, Wu and Wang argue that raw settlement count is easily manufactured when facilitators sponsor gas and reward programs encourage repeated transfers. They favor value-flow evidence and conservative bounds over identifying every protocol user as an autonomous agent. Their argument is supported by the census and sensitivity tests, with explicit identification and demand limits. ^v1
- The authors present $187,861.35 reaching named catalogue services and $20,258,746.09 not provably manufactured as a wide interval for plausible independent demand (§4.3). The smaller figure is not a certified independent-demand floor: the text also allows unresolved control links and does not observe delivered services. Retain the authors' framing and its qualification together. ^v2

## Summary

This paper measures x402 settlements and asks how much the payment record can establish about demand. It identifies Base payments through USDC authorization events intersected with listed facilitator relayers, then recovers the actual authorization signer rather than treating the gas-paying relay as the buyer. Solana is measured with a coarser transfer-and-fee-payer rule and reported as an upper bound.

A signed payment and a large transaction count do not reveal whether the sender is an independent buyer, a vendor moving money among its own wallets, ordinary scripted traffic or an agent with no operator. Funding and sweep flows allow some closed loops or within-cluster settlements to be identified, but payment-only evidence never proves genuine service demand or present human responsibility.

Across 136.7 million Base settlements, 21.20% are provably fictitious and another 63.78% remain internal to funding-linked clusters. The latter classification must not be inflated into proof of fabricated demand. Only 15.02% remain unattributed by count. Value has a different distribution: the provably fictitious category accounts for 54.08%, leaving 45.92% not proven manufactured. Of $12.84 million of unattributed value, about $187,861 reaches named catalogue services; naming the recipient still does not validate service delivery or independent control.

For the early-warning question, this challenges claims that x402 adoption totals demonstrate many operator-free agents already paying for compute. It also suggests useful payment-graph evidence for investigation, but supplies no detector of operator absence, no provider alert-to-action results and no comparison with compute thresholds. Identification, transaction authenticity, independent demand and responsible control require different ground truth.

## Key numbers

- Base: 136,708,672 settlements; $44,121,383.81; 280 days ending 2026-06-23 (Table 3, p.23; ^f1).
- Count shares: 21.20% fictitious; 63.78% internal; 15.02% unattributed (§4.2, pp.9–10; ^f2).
- Base payer, recipient and payer-value Gini: 0.98702, 0.99808, 0.98872 (Table 1, p.7).
- Unattributed value: $12,835,401.84; named-service subset: $187,861.35 (§4.3, pp.10–11). Neither amount proves absent operators or delivered useful computation.
- Fictitious value share: 54.08%; complementary not-proven-manufactured value: $20,258,746.09, or 45.92% (§4.3).
- Combined fictitious/internal count share varies from 72.38% to 84.98% under clustering sensitivity choices (Appendix B). This is method sensitivity, not detector recall.

## Methods and limits

Base USDC authorization events plus Allium/x402scan facilitator lists; authorization-signer recovery; directed settlement, funding and sweep graphs; catalogue matching and limited GET-only liveness probes. Facilitator-list completeness limits coverage. Shared custodians can confound control inference; absence of a discovered relationship cannot certify independence. A behavioral classifier inherits annotators' assumptions. No service delivery, current operator status or provider intervention is observed. No purchases or attack tests were performed by this lane.
