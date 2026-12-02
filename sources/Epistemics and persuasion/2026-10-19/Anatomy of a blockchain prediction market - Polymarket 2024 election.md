---
type: "source"
kind: "paper"
title: "The Anatomy of a Blockchain Prediction Market: Polymarket in the 2024 U.S. Presidential Election"
author: ["Tsang, Kwok Ping","Yang, Zichao"]
issued: "2026-03-03"
publisher: "arXiv"
link: "https://arxiv.org/abs/2603.03136"
arxiv: "2603.03136"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by-nc-nd/4.0/"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Prediction market manipulation and trading-volume measurement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The Anatomy of a Blockchain Prediction Market: Polymarket in the 2024 U.S. Presidential Election

**Provenance.** Primary on-chain research found in searches for the 2024 election whale. Reading sub-agent checked decomposition, price-impact regressions, whale flows and rendered Tables 8/11; lane parent wrote the note. Read v3, submitted 14 September 2026 and dated 15 September in the PDF. Earlier title: The Anatomy of Polymarket: Evidence from the 2024 Presidential Election; one work, not a second source.

**Who is behind it.** Tsang is at Virginia Tech and Yang at Zhongnan University of Economics and Law. Academic analysis of public settlement data; affiliations, not platform commercial claims, underpin the method. No funding or personal-account ownership verification was established in the read record. It is a working paper rather than a randomized experiment.

## Facts
- Reconstructing mint/burn/exchange settlement yields October 2024 Trump-market turnover of $391m versus $958m from naive ledger aggregation: "turnover" (abstract; §4). Original accounting analysis, v3 September 2026, across a wider 249-market election sample. Mechanical double counting is distinct from wash trading. ^f1
- Four whale accounts bought net $26.6m Trump YES exposure in October, 15.1% of the market's $176.4m net inflow: "the whale bought $26.6 million of Trump YES exposure in October" (§6.2, p. 20; Table 11, p. 38). Original reconstructed wallet flows; table visually checked. This describes the identified account cluster, not proof of motive. ^f2
- Estimated net purchases associated with a 0.50→0.55 October price move are $9.116m corrected versus $15.629m naive: "9.116" (Table 8, p. 37). Original regression-based impact estimate; table visually checked. The authors note "We do not observe the full limit order book" (p. 15). This is not the realized bill for a controlled manipulation attempt. ^f3

## Views
- Tsang and Yang interpret capital entering both sides as consistent with heterogeneous beliefs, rather than a simple one-sided manipulation account. They argue conventional volume overstates secondary trading depth and hence can make prices look harder to move than the reconstructed flows suggest. Motivation and ultimate belief quality remain unidentified. ^v1

## Summary
This paper reconstructs Polymarket transactions in a way that separates exchange of existing shares, minting of new outcome pairs and burning/redemption. Ordinary matched trades can include all three mechanisms. Summing raw settlement events can count two sides and issuance as though they were independent turnover. The correction is an accounting result; it should not be grouped with a classifier's estimate of fraudulent trading.

The Trump market in October 2024 illustrates the difference: $958m of naive volume becomes $391m of exchange-equivalent turnover, while net directional inflow is a separate $176.4m quantity. The four accounts associated with the French whale supply $26.6m of net Trump YES exposure, around 15.1% of that net inflow (p. 20; Table 11). This allows a more precise description of a large trader's scale than gross purchase totals alone.

The authors estimate price response using fifteen-minute log-odds changes and signed flow, with monthly regressions and Newey–West errors, then examine feedback using VAR specifications. The corrected October estimate associates a five-percentage-point move from 50% with $9.116m of net purchases, compared with $15.629m under naive measurement (Table 8). It is an average historical model-based quantity, sensitive to liquidity and interval assumptions. The absence of full order-book data, simultaneous news and endogenous informed trading prevent treating it as a guaranteed manipulation cost. The paper also offers no identified evidence of the whale's intention or of effects on actual voting.

## Key numbers
- October Trump-market turnover $391m versus naive $958m; net inflow $176.4m.
- Whale net exposure $26.6m, 15.1% of net inflow (Table 11, p. 38).
- Estimated five-point price move: $9.116m corrected versus $15.629m naive (Table 8, p. 37).

## Methods and limits
- Public settlement reconstruction; matching, time-window and netting choices determine the precise turnover quantity.
- Observational flow/price regressions and VAR robustness; no randomized intervention, full order book or known counterfactual news path.
- Gross volume, net capital, wash activity, persistent price impact and political manipulation intent remain separate claims.
