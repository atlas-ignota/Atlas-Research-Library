---
type: "source"
kind: "report"
title: "Regulating Decentralized Systems: Evidence from Sanctions on Tornado Cash"
author: ["Brownworth, Anders", "Durfee, Jon", "Lee, Michael Junho", "Martin, Antoine"]
issued: "2024-08"
publisher: "Staff Reports (Federal Reserve Bank of New York)"
link: "https://www.newyorkfed.org/research/staff_reports/sr1112.html"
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
doi: "10.59576/sr.1112"
report-number: "1112"
---

# Regulating Decentralized Systems: Evidence from Sanctions on Tornado Cash

**Provenance.** New York Fed Staff Report 1112, found by searching for deposit and unique-address measurements. Read the publisher PDF, especially §§4–5 and Tables 2–5. DOI metadata verified with the library helper. The SNB working-paper edition is the same work, not independent evidence. Full text: Regulating Decentralized Systems - Tornado Cash Sanctions - Full text.

**Who is behind it.** Durfee and Lee were at the New York Fed, Martin at the Swiss National Bank, and Brownworth at Radius. The paper is preliminary research, expressly not institutional policy. Publisher disclosure statements report no relevant material financial interests. Its policy interest is whether decentralized settlement actors cooperate with regulation.

## Facts

- For the January 2020–December 2023 dataset, weekly deposits fell from about 1,184 to 307, a 74% decline: "307 weekly deposits from a pre-sanction average of about 1184 weekly deposits" (§4.4, p.15). Original on-chain analysis of active Ethereum ETH pools; this measures deposit events, not ETH value or distinct people. ^f1
- Deposit and withdrawal events together declined 72%; withdrawals declined 69% (§4.4, pp.15–16): "a drop in average weekly transactions by 72%". As of December 2023; original measurement. The sanction-period activity remained depressed, not absent. ^f2
- Table 4 (printed p.31) reports a pre-period mean of 296.8 **new weekly depositing addresses**, with post coefficient −226.5; implied post mean 70.3 (about 76.3% lower, my arithmetic). Exact labels: "Deposit Addresses" and "new weekly deposit addresses". Original analysis, as of December 2023. Row/column alignment visually checked against a separately rendered PDF page (PDF page 32, printed p.31). These are newly seen addresses, not a count of human users or all recurring unique depositors. ^f3
- Outstanding net deposits recovered in most denominations despite reduced turnover: "with the exception of the largest pool of 100 ETH deposits" (§4.4, p.18). Original analysis, as of December 2023. The authors define net volume as cumulative deposits less withdrawals (Table 3); this is a stock and does not establish restored gross inflows. ^f4
- After the August 17, 2023 district judgment, builders responsible for 89% of validated blocks ceased including Tornado transactions toward late August (§4.5, p.21): "block builders accounting for 89% of blocks validated". Original observational measurement. Titan and briefly Faith then supplied over half of blocks containing Tornado transactions; this is a concentration finding, not complete exclusion. ^f5
- Settlement continued throughout: "Tornado Cash transactions are continuously settled throughout our sample period" (§5, p.25). Original on-chain finding through December 2023; the paper finds neither a chain-level halt nor rejection of already-valid blocks. ^f6

## Views

- Brownworth and colleagues regard resistance to censorship as fragile because a small set of builders carries the remaining inclusion capacity (§§4.5–5). They interpret the change after the district judgment as evidence that perceived legal clarity affects filtering. This is a reasoned interpretation of timing, not randomized identification of legal fear. ^v1
- The authors infer philosophical rather than monetary motives for non-cooperation because blocks containing Tornado transactions earn lower priority fees (§4.7). The fee comparison weakens a simple bounty explanation; it does not directly observe actors' beliefs or exclude every other motive. ^v2

## Summary

This is the clearest reviewed source for separating persistence of the code, reduced demand, outstanding funds, and concentration of transaction inclusion. The 2022 sanctions coincided with a large, sustained fall in gross deposits, withdrawals and newly depositing addresses. Activity stayed substantially below its earlier average through December 2023. Yet the contracts remained useful: transactions continued to settle, and unspent deposits rebuilt in most pool sizes. A growing outstanding balance should therefore not be reported as a recovery in new usage.

The paper follows builders and proposers separately. Builders select transactions, whereas proposers can select builders or relays without seeing a full block before committing. Filtering intensified among major builders after the initial August 2023 ruling upholding the designation. Remaining inclusion depended heavily on a few builders. That created a plausible pressure point, but the observed system still admitted transactions. Cooperation generally weakened farther from the user-facing transaction: the authors observed no effort by validating nodes to reject otherwise valid blocks containing Tornado activity.

The website shutdown and exchange blocking are proposed mechanisms for the demand decline, not separately estimated causal effects. This evidence supports friction and deterrence around immutable contracts, with important residual capacity. It does not show that these measures would neutralize a hostile autonomous deployment.

## Key numbers

- Weekly deposit events: approximately 1,184 → 307 (−74%), §4.4 p.15; f1.
- New weekly depositing addresses: 296.8 → implied 70.3 (−76.3%), Table 4 p.31; f3. Arithmetic is mine.
- Builder cohort accounting for 89% of blocks changed posture in August 2023, §4.5 p.21; f5.

## Methods and limits

Dune event data, AWS public blockchain block data and CoinGecko prices; active ETH pools only, January 2020–December 2023 (§4.2). Before/after and pool regressions, builder identity comparisons, and a court-date event comparison; no provider-specific causal decomposition. Only four pool-size clusters underlie some regressions, whose printed standard errors are extraordinarily small. Addresses can rotate, and a person can control many. "Cooperation" is the authors' behavioral classification, not proof of legal sanctions compliance; nationality and location are unknown (§4.1). The study predates the appellate reversal and delisting.
