---
type: "source"
kind: "paper"
title: "Affecting policy by manipulating prediction markets: Experimental evidence"
author: ["Deck, Cary","Lin, Shengle","Porter, David"]
issued: "2013-01"
publisher: "Journal of Economic Behavior & Organization"
link: "https://doi.org/10.1016/j.jebo.2012.10.017"
doi: "10.1016/j.jebo.2012.10.017"
accessed: "2026-10-19"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Prediction market manipulation and trading-volume measurement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Affecting policy by manipulating prediction markets: Experimental evidence

**Provenance.** Found through manipulation-experiment citations. Reading sub-agent read the [December 2011 author manuscript](https://cz.cerge-ei.cz/pdf/events/papers/120206_t.pdf), recovered after Chapman URLs returned page-not-found HTML. Parent checked principal results in fetched text. Bib verifies final January 2013 journal publication; the read manuscript is an earlier edition of the same work.

**Who is behind it.** Deck (Arkansas/Chapman), Lin (Berkeley Haas) and Porter (Chapman ESI) are experimental researchers. Funding from Chapman ESI and Arkansas's Information Technology Research Institute is acknowledged on the manuscript title page. Their design deliberately favors manipulators, rather than representing typical market conditions.

## Facts
- The study has "one session per treatment" across Baseline, Liquidity and Manipulation conditions, each with twenty three-minute periods (§3, pp. 4, 10). Eight traders per session; ten forecasters in each control, thirty in the manipulation session; four experienced manipulators alternate across periods. Original December 2011 manuscript design, not thirty independent manipulated markets. ^f1
- Manipulators know the true outcome, control one-third of liquidity and are "not paid in any way for their market earnings" (§3.3, p. 8). They are instead rewarded for inducing forecasters' wrong investments. Original induced incentive, not observed commercial manipulation cost. ^f2
- In the manipulation session, correlation between average transaction price and the Bayesian benchmark is −0.02, p=.923: "indistinguishable from zero" (§4.2). Novice forecasters' investments correlate −0.51 with actual truth, p=.023 (p. 19). Original within-session analysis; reported correlations do not supply replicated session-level treatment estimates. ^f3

## Views
- Deck, Lin and Porter interpret the results as showing that a sufficiently favored, informed manipulator can destroy the price signal used by outside decision makers. They also find value in outstanding bid/ask information. This contrasts with resistance under the earlier known-direction experiment, without establishing which setting dominates in the field. ^v1

## Summary
This experiment studies downstream decisions, not only whether a closing price is near an outcome. Traders receive clues about an induced state, while outside forecasters choose investments using the market information. The control conditions establish how the market works without manipulation and with extra liquidity. In the manipulation condition, an experienced participant knows the true state, has considerable liquidity and is paid only for causing poor decisions by forecasters; trading losses do not reduce that payoff.

Average transaction prices in that session cease to correlate with the Bayesian information benchmark, and novice forecasters' investments become negatively correlated with the actual state. Those observations illustrate an attack mechanism when a price is used to guide consequential actions. They do not imply a platform-wide accuracy or wash-volume estimate. The information in quotes and the order book can differ from the information in average executed prices.

The experiment is intentionally favorable to manipulation and has only one session in each condition. Twenty repeated periods and thirty manipulated-session forecasters do not replace independent treatment replication. Correlation tests within the realized session should therefore be treated as evidence of feasibility in this induced setting, with substantial limits on causal generalization across markets. This older manuscript should also not be silently substituted for an unread final journal version if exact design details changed.

## Key numbers
- Three sessions total; twenty periods each. Manipulation arm: eight traders, thirty forecasters, four alternating manipulators.
- Manipulated price/Bayesian benchmark correlation −.02; novice investment/truth correlation −.51 (§4.2).

## Methods and limits
- Nonlinear investment payoff for forecasters, not Brier scoring. Fully informed experienced manipulators, subsidized losses and one-third liquidity favor the attack.
- One independent market session per treatment; repeated periods and individual forecasters are dependent observations.
