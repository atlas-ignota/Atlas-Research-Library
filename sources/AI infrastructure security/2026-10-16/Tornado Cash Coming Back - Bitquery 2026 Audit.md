---
type: "source"
kind: "article"
title: "Is Tornado Cash Coming Back? A Seven-Year On-Chain Audit"
author: ["Bitquery Research"]
issued: "2026-08-13"
publisher: "Bitquery"
link: "https://bitquery.io/investigations/tornado-cash-sanctions-audit"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Sanctions on decentralized infrastructure and surviving execution"]
found-by: "codex-2"
written-by: "gpt-6.1-sol"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Is Tornado Cash Coming Back? A Seven-Year On-Chain Audit

**Provenance.** Read the complete public investigation and explicit HTML tables; title follows page metadata, visible heading is "Tornado Cash is coming back?". Found while searching for post-delisting deposit counts and addresses. Figures verified by publisher August 13, 2026, snapshot ends August 12. This is an original vendor audit, not independent replication.

**Who is behind it.** Blockchain-data vendor Bitquery, selling archive, tracing and compliance products. The article says it was "Written by Bitquery Research with AI tools" and all figures checked against raw data. It supplies detailed methods and tables but no downloadable query/snapshot was independently rerun here. Some causal and privacy claims are substantially stronger than its descriptive design supports.

## Facts

- The audit covers "All 19 Ethereum Tornado Cash pools, 16 December 2019 to 12 August 2026" (How this was measured). Original archive analysis; headline total is 293,472 deposits across assets, while the long reference table explicitly covers **four ETH pools**. ^f1
- April 2025 versus March shows "deposits +69%, wallets +134%" (Figure 3 caption). Original monthly deposit-event and distinct depositing-wallet comparison, as of August 12, 2026; this is coincident with the first full month after delisting, not an isolated causal effect. ^f2
- The half-year table gives 2024 H1 50.7 deposits/day and 346 wallets/month; 2025 H2 159.2 and 902; 2026 H1 162.1 and 830 (What came back). Exact columns: "Deposits/day ETH/day Wallets/month". Original data, row/column alignment directly read in HTML text. The wallet statistic is reported by the vendor, not independently reconstructed. ^f3
- Its four-ETH-pool reference table records 22,498 deposits in 2022 Q2, 3,004 in Q4 2022, 9,520 in Q2 2025, 17,488 in Q4 2025, and 13,260 in Q2 2026 (The full series): "Four ETH pools." Original vendor count, as of August 12, 2026. Its final Q3 2026 row covers only 43 days and must not be treated as a full quarter. ^f4
- The article reports departures at the relayer chokepoint: "Seven of the ten biggest never came back at all" (The hammer). Original vendor historical classification through August 12, 2026; top-cohort selection details are limited, and this does not show loss of every relay or inability to withdraw directly. ^f5

## Views

- Bitquery attributes the decline to relayers, websites and users' legal-risk tolerance and describes recovery as starting immediately after delisting (What it means). Its own asset, ETH-flow, chain-normalized and address measures recover differently. These descriptive changes do not identify each mechanism's contribution. ^v1

## Summary

This is the latest deposit-count series found in this run, extending beyond the academic studies through August 2026. It shows suppression lasting throughout designation and a substantial increase after actual delisting. The monthly comparison reports a larger proportional initial rebound in distinct depositing wallets than in deposit events. Its half-year counts show higher post-delisting activity continuing into 2026.

The recovery is uneven. More use of the 0.1 ETH denomination can raise transaction count without restoring ETH value, and a high outstanding pool balance can be produced by money remaining parked rather than high turnover. Bitquery reports rising concentration among the largest depositors and withdrawal relayers. These indicators caution against reading a transaction-count record as recovery of user diversity or anonymity.

For historical comparisons, the article switches between all 19 token pools and four ETH pools; the explicit reference table is the safest reusable series. It describes wallets as "people" in places, although addresses are not persons. It also infers maintained front-end infrastructure from router use, which alone cannot prove the availability or operator of a website. The source is retained as a promising, detailed vendor measurement, with its post-delisting figures provisional until an independent query reproduces the counts. Its strong claim that sanctions worked completely is not adopted: surviving transactions and later rebound show reduction rather than neutralization.

## Key numbers

- April 2025 versus March: deposits +69%, wallets +134%, Fig.3; f2.
- 2024 H1 vs 2025 H2: 50.7 → 159.2 deposits/day; 346 → 902 wallets/month, half-year table; f3.
- Four ETH pools: 3,004 deposits Q4 2022 → 17,488 Q4 2025, reference table; f4.

## Methods and limits

Full-archive events/transfers, exact pool-denomination validation, contract-address-based prices, one frozen snapshot. Claims a 0.05 ETH reconciliation residual over 5.64 million ETH. Withdrawals deduplicated by transaction hash to avoid counting fees separately. No entity attribution, independent replication or causal control. The reference table and all-pool charts have different scopes; some summaries annualize or use partial quarters. No direct estimate of the separate effects of arrests, convictions, GitHub, APIs or stablecoin freezes.
