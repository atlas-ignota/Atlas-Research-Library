---
type: "source"
kind: "paper"
title: "Are Crypto Anti-Money Laundering Policies Effective?"
author: ["Griffin, John M.", "Mei, Kevin", "Wang, Zirui"]
issued: "2025"
publisher: "Elsevier BV"
link: "https://doi.org/10.2139/ssrn.5522378"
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
doi: "10.2139/ssrn.5522378"
---

# Are Crypto Anti-Money Laundering Policies Effective?

**Provenance.** Read the September 6, 2026 draft at coauthor Zirui Wang's own PDF link, particularly §§1.3–2.2. DOI helper verifies the work but supplies the original 2025 issue year. The SSRN listing is revised September 7, 2026. Kevin Mei's older direct PDF now contains only a November 2025 abstract reporting 60%; a June 2025 conference draft says not to circulate. Neither is the full text reproduced here. Full text: Are Crypto Anti-Money Laundering Policies Effective - Full text.

**Who is behind it.** Finance researchers Griffin and Wang at UT Austin and Mei at Kentucky. Griffin owns Integra FEC and Integra Research Group; the paper uses Integra tracing tools and research support. That interest matters for claims about tracing effectiveness. The authors favor enforcement against services and discuss costs to legitimate users as unmeasured.

## Facts

- In the six months before/after August 2022 sanctions, ETH inflows fell from about 957,000 to 134,000 (−85.95%), while deposit-time USD value fell from $2.17 billion to $197 million (−90.91%): "a decline of 85.95% in ETH terms and 90.91% in USD terms" (§2.1.1, p.14). Original traced-flow analysis, current draft as of September 6, 2026; volume is ETH, not transaction count. ^f1
- Identified hacker-origin inflows fell 246,010 → 48,276 ETH (−80.38%), while their share rose 25.70% → 35.90% (§2.1.1 p.14): "these flows fell by 80.38% to 48,276 ETH". Original labeled-address analysis; unattributed remainder mixes legitimate and unidentified illicit use. As of 2026-09-06 (source date). ^f2
- Aggregate volume did not change substantially immediately after the November 26, 2024 appeal ruling; after March 21, 2025 delisting it recovered slowly. May–December 2025 averaged approximately 73,000 ETH/month versus 151,000 pre-sanctions: "still well below the average monthly volume" (§2.1.1, p.16). Original analysis through 2025. This is not proof that individual prosecutions had no effect. ^f3
- The hacker-destination panel uses 5,867 unique attributed hacker addresses, with Tornado as treated destination and overseas exchanges as comparison: "5,867 unique hacker addresses" (§2.1.1, p.15). Its destination difference persists about a year. Original analysis, not a unique Tornado depositor count. As of 2026-09-06 (source date). ^f4

## Views

- Griffin, Mei and Wang interpret enforcement against major services as more effective than targeting individual wallets, because services reduce substitution opportunities; users can rotate addresses (§§2–4). They attribute incomplete recovery to potential liquidity/coordination loss, regulatory risk, exchange stigma and switching costs, presenting these as explanations rather than separately measured mechanisms. ^v1

## Summary

The latest accessible draft substantially improves on treating every sanctions volume estimate as interchangeable. Its basic six-month comparison finds an approximately 86% decline in ETH and 91% decline in dollars, while identified hacker flows decline approximately 80%. Dollar prices amplify the apparent fall. The authors then compare the same attributed hackers' destination choices, using overseas exchanges as a benchmark for broader changes in hacker activity. They find a shift away from Tornado, alongside more use of swaps and bridges.

Post-delisting recovery remains partial in this draft: aggregate ETH volume changes little immediately after the appellate decision and rises gradually after the actual OFAC delisting. The distinction is valuable for dating effects. The paper does not provide the requested unique depositing-address series around every intervention; its attributed hacker panel serves a different purpose.

The study also follows enforcement at exchanges. It finds Binance continued receiving Tornado-related funds until its November 2023 DOJ settlement, while OKX flows fell before its February 2025 settlement. These are additional chokepoints after the mixer rather than capabilities to halt the pools. The authors explicitly cannot observe all illicit or off-chain activity, so less flow through a monitored venue is not equivalent to an equal reduction in crime. Their latest thesis is service enforcement and displacement, not permanent code suppression.

## Key numbers

- Six-month ETH inflows −85.95%; USD inflows −90.91%, p.14; f1.
- Identified hacker ETH inflows −80.38%, p.14; f2.
- May–December 2025 about 73,000 ETH/month versus 151,000 pre-sanctions, p.16; f3.

## Methods and limits

6.19 TB of Ethereum transaction/event data through December 31, 2025; public and proprietary attribution; tracing plus gas/deposit-address clustering (§§1.3–1.4). Hacker-destination and aggregate-chain difference-in-differences supplement descriptive pre/post comparisons. Attribution is incomplete and reported with delay; clustering does not establish identity. The study cannot see total criminal activity or all off-chain substitutes and does not price enforcement/compliance or legitimate-user harms. Do not mix this draft's 80.4% **hacker inflow** headline with the earlier abstract's 60% **volume** estimate. It cites the withdrawn Cristodaro paper; the main figures here were read in Griffin's own analysis, not borrowed from that withdrawn work.
