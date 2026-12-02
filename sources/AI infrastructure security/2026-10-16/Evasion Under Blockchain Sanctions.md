---
type: "source"
kind: "paper"
title: "Evasion Under Blockchain Sanctions"
author: ["Liu, Endong", "Ryan, Mark", "Zhou, Liyi", "Berrang, Pascal"]
issued: "2026-04-12"
publisher: "Proceedings of the ACM Web Conference 2026"
link: "https://doi.org/10.1145/3774904.3792715"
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
doi: "10.1145/3774904.3792715"
arxiv: "2507.11721"
license: "CC BY-NC-ND 4.0"
---

# Evasion Under Blockchain Sanctions

**Provenance.** Read arXiv 2507.11721v2, revised May 19, 2026, containing the WWW 2026 paper. Both arXiv and conference DOI lookups matched the title; frontmatter uses the conference fields. Found through sanctions-measurement searches. Full text: Evasion Under Blockchain Sanctions - Full text.

**Who is behind it.** Liu, Ryan and Berrang are University of Birmingham computer-security researchers; Zhou is at the University of Sydney. An academic security measurement paper, not a sanctions authority. It proposes an "impurity" metric and favors more precise enforcement. No funding disclosure was identified in the inspected text.

## Facts

- The study covers the full 957-day sanctions interval, August 8, 2022–March 21, 2025: "6.79 million Ethereum blocks and 1.07 billion transactions" (abstract; §4). Original chain analysis; this is a historical interval, not post-delisting data. ^f1
- Across four ETH pools, Table 2 (PDF p.5) reports deposit events 150,403 → 42,753 (−71.57%); unique depositing addresses 39,397 → 9,175 (−76.71%); and ETH deposited about 3.49 million → 1.01 million (−71.03%). Quote: "post-sanction deposit volume fell to only 28.97% of pre-sanction levels" (§4.3.1). Original measurement comparing 966 pre-sanction days with 957 sanctioned days. Table row/column alignment was visually checked against rendered PDF page 5; raw totals are not daily rates. As of 2026-04-12 (source date). ^f2
- Among 80 recorded Ethereum incidents, nine returned funds and 11 retained assets without active laundering; Tornado was used in 47 of the remaining 60: "attackers used TC as their primary laundering method in 47 cases" (§4.3.2, PDF pp.5–6). Original classification using a BlockSec incident snapshot at March 21, 2025; 78.33% is conditional on this selected active-laundering sample, not all incidents or all stolen value. ^f3
- Filtering direct pool calls did not exclude all derived funds: rsync built 734,343 blocks without a direct call to the four pools, yet its share of blocks involving senders scored fully derived from Tornado was about its overall share (§4.1, PDF pp.3–4). Quote: "fail to scrutinize transactions involving addresses that previously received sanctioned funds". Original measurement through March 21, 2025, conditional on the authors' tracing metric; not a judicial finding of violations. ^f4
- Individual 2024 inflow spikes persisted: on August 8, 2024, the attributed Nomad exploiter supplied 14,509.30 of 14,581.70 ETH deposited that day (99.50%): "constituting nearly the entirety (99.50%)" (§4.3.2, PDF p.6). Original incident-linked tracing. A large dollar or ETH spike need not mean broad user recovery. ^f5

## Views

- Liu and colleagues distinguish bypassable interface/RPC denial from token-contract blacklisting: an alternative interface cannot override an on-chain token refusal (§4.2.1). They recommend proportionate risk metrics over binary contamination rules, partly because dusting can deny services to innocent recipients. Their proposed score is not validated legal attribution or ground truth of common ownership. ^v1

## Summary

The paper extends early sanctions work across the whole designation period. Sanctions substantially reduced deposits, depositing addresses and deposited ETH, but approximately one million ETH still entered the four ETH pools over the sanctioned interval. That is direct evidence against interpreting the action as neutralization of the contracts. The decline in distinct depositing addresses was somewhat larger than the decline in deposited ETH, consistent with remaining activity becoming more concentrated.

At the settlement layer, filtering was fragmented. Several large producers excluded direct pool interactions while still processing transactions by addresses holding funds traced from the pools. Other producers continued including direct interactions. At the application layer, a hosted interface or RPC policy can be circumvented by a different route; a stablecoin issuer's smart-contract blacklist instead changes what the token permits. Even there, timing and address rotation matter. The paper's enforcement-delay proxy uses midnight on the designation date rather than a reliably observed press-release timestamp, limiting precise response-time claims.

The incident sample shows sophisticated attackers continuing to use Tornado. Its 78.33% statistic is easy to overgeneralize: it applies only to 60 actively laundering incidents from a selected database, rather than all hacks, all users or the share of illicit value. Named exploiters dominate some residual peaks. The results establish substantial surviving activity and gaps in filters, while leaving the effect of each provider action unresolved.

## Key numbers

- Deposit events −71.57%; distinct depositing addresses −76.71%; deposited ETH −71.03%, Table 2 PDF p.5; f2.
- 47/60 actively laundering incidents used Tornado, §4.3.2; f3.
- 957 days of designation, §4; f1.

## Methods and limits

Full-chain historical analysis with event-level measurements, known service labels, a BlockSec exploit sample and a proportional fund-contamination model (§§3–5). Pre/post windows are near equal, not identical; no untreated causal control for aggregate decline. The tracing score follows value through account balances and is not evidence that every downstream holder is a criminal. ETH-denominated volume differs from deposit-time USD value. This version ends on delisting and cannot measure subsequent rebound, prosecution-specific effects, or marginal reductions caused by a particular front end or issuer.
