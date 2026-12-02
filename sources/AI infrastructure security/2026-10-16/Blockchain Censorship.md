---
type: "source"
kind: "paper"
title: "Blockchain Censorship"
author: ["Wahrstätter, Anton", "Ernstberger, Jens", "Yaish, Aviv", "Zhou, Liyi", "Qin, Kaihua", "Tsuchiya, Taro", "Steinhorst, Sebastian", "Svetinovic, Davor", "Christin, Nicolas", "Barczentewicz, Mikolaj", "Gervais, Arthur"]
issued: "2024-05-13"
publisher: "Proceedings of the ACM Web Conference 2024"
link: "https://doi.org/10.1145/3589334.3645431"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Sanctions on decentralized infrastructure and surviving execution"]
found-by: "codex-2"
written-by: "gpt-6.1-sol"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
doi: "10.1145/3589334.3645431"
arxiv: "2305.18545"
license: "CC BY 4.0"
---

# Blockchain Censorship

**Provenance.** Author-hosted publisher PDF, found through citation-following from the New York Fed paper; DOI helper verified. arXiv 2305.18545 is an earlier version of this work. Read measurement §§5–6 and methods. Full text: Blockchain Censorship - Full text.

**Who is behind it.** Academic security and distributed-systems researchers at Vienna University of Economics and Business, TUM, Hebrew University, Imperial, CMU, Khalifa, Surrey and UCL, with Berkeley RDI affiliations. The paper evaluates permissionless-blockchain neutrality and security. No funding statement was located in the inspected text. It is not a legal determination of which participants must comply with OFAC.

## Facts

- Known mainnet Tornado pool events total 592,180 deposit/withdrawal entries across 483,422 blocks in the study (§5.1, p.5): "Our data set has 592180 entries". Original measurement; excludes testnets, layer-2 and grant addresses. As of the paper's 2024 data collection. ^f1
- Combined interactions fell from 16,347 in July 2022 to 1,630 in October 2022 (§5.2, pp.5–6), about 90.0% by my arithmetic, but "the number of interactions has never dropped to zero". Original measurement. This is deposits **plus withdrawals**, not a deposit-only or depositor count. The introduction's separate 84.3% headline is not reconciled with these raw counts. ^f2
- In November 2022, observed mempool-to-chain latency averaged 29.3±23.9 seconds for Tornado interactions, versus 8.7±8.3 for same-block non-Tornado transactions matched within ±10% gas price (§6, p.8): "compared to 29.3±23.9 seconds for TC transactions". Original local-node measurement; August Tornado mean was 15.8±22.8 seconds. These values appear in prose, not inferred from a flattened table. ^f3
- The paper reports a substantial censoring-block share, but gives 46% in abstract/conclusion and at least 56% in its introduction. Exact abstract wording: "46% of Ethereum blocks were made by censoring actors". As of its February 2024 discussion; original classification, with an unresolved internal inconsistency. Neither number is treated here as a settled point estimate. ^f4

## Views

- Wahrstätter and colleagues argue censorship is selective inclusion by particular actors and can harm latency and transaction security even without excluding a transaction permanently (§§5–7). They recommend censorship-aware infrastructure design; the evidence establishes delay and concentration rather than universal inability to transact. ^v1

## Summary

This study provides measured inclusion-delay evidence for what builder and relay filtering accomplished. Tornado activity fell sharply after designation, but transactions continued. Surviving transactions waited longer than comparable nonsanctioned transactions, especially after Ethereum's transition to proof of stake and the growth of outsourced building. A large censoring share therefore did not amount to a chain-wide ban: a permissive participant could still admit the transaction.

The authors distinguish node, builder, relay and proposer roles, and use transaction-event and relay records to infer which actors exclude Tornado activity. Their latency comparison controls approximately for gas price using transactions included in the same block, making it more informative than a count of blocks advertised as OFAC compliant. The relevant delay was seconds in this observation window. It is meaningful for ordering and front-running risk, but does not show the loss of basic payment or coordination functionality.

There are discrepancies in this edition's headline percentages and some figure/date labels. The source is retained for its direct measurement methods, explicit latency statistics, and evidence of continued transactions, while its single-number claims about total censoring share need reconciliation. Later studies extend the observation period and find continued settlement with a narrowing set of builders.

## Key numbers

- July/October 2022 combined interactions: 16,347 / 1,630, §5.2; f2.
- November latency: 29.3±23.9 vs 8.7±8.3 seconds, §6 p.8; f3.

## Methods and limits

Known pool deposit/withdrawal logs via Infura and Etherscan; relay APIs; a European geth node recording 316.5 million transactions in April–November 2022, with a two-week US-node comparison (§§5.1,6). Public-mempool observations omit some private submissions; block timestamps approximate confirmation. Inferred proposer censorship can reflect the builders and relays they select. Does not estimate the marginal effect of websites, GitHub, RPC accounts or stablecoin freezes. See f2/f4 for unreconciled internal percentages.
