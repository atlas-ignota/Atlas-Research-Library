---
type: topic
title: "Prediction market manipulation and trading-volume measurement"
areas: ["Epistemics and persuasion"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Prediction market manipulation and trading-volume measurement

**Scope.** Experimentally induced and observed market-price changes, attacker assumptions, volume-accounting inflation and suspected wash activity. Neighbors: [[Prediction market accuracy and aggregation]] and [[Prediction market regulation and state preemption]].

**Read this first.** This organization uses source notes. Causal price-shock persistence, observed concentrated trading, mechanical double counting, suspicious wash patterns and intent are distinct claims. Play-money/laboratory results retain their transfer limits.

## Overview

- **Some induced price shocks persist in the studied setting.** The randomized Manifold experiment retains a 5.59-point active-arm difference at day sixty, using mainly noncashable Mana ([Rasooly and Rozzi f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/How%20manipulable%20are%20prediction%20markets.md)).
- **Laboratory findings depend on design and attacker knowledge.** A one-session-per-treatment design finds disruption; a different eight-session design finds no significant deterioration under publicly known incentives ([Deck et al. f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Affecting%20policy%20by%20manipulating%20prediction%20markets%20-%20Experimental%20evidence.md); [Hanson et al. f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Information%20aggregation%20and%20manipulation%20in%20an%20experimental%20market.md)).
- **Reported volume inflation has multiple mechanisms.** Polymarket ledger double counting is distinct from a detector's suspected wash share; neither by itself establishes manipulative intent ([Tsang and Yang f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Anatomy%20of%20a%20blockchain%20prediction%20market%20-%20Polymarket%202024%20election.md); [Sirolly et al. f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Network-Based%20Detection%20of%20Wash%20Trading.md)).

## Facts

### Intervention designs and persistent effects

- Deck, Lin and Porter's December 2011 manuscript has one session per treatment. A fully informed manipulator with one-third liquidity and subsidized losses destroys the average-price/Bayesian-benchmark correlation in its session; twenty periods do not supply replicated treatment-level markets ([Deck et al. f1–f3, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Affecting%20policy%20by%20manipulating%20prediction%20markets%20-%20Experimental%20evidence.md)).
- Rasooly and Rozzi randomize 817 affordable Manifold markets to plus/minus-five-point or no-trade shocks. The initial ten-point active-arm difference remains 5.59 percentage points at day sixty, SE1.35; noncashable Mana and a smaller 110-market dollar-redeemable follow-up limit transfer ([Rasooly and Rozzi f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/How%20manipulable%20are%20prediction%20markets.md)).
- Hanson, Oprea and Porter study eight sessions/96 people with publicly known upward-manipulation incentives. Pricing-error coefficient -88.95, p=.739, is no detected deterioration, without an equivalence bound or evidence against concealed attacks ([Hanson et al. f1–f3, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Information%20aggregation%20and%20manipulation%20in%20an%20experimental%20market.md)).

### Observational concentration and accounting

- Tsang and Yang reconstruct October 2024 Trump-market turnover as USD391m versus USD958m under naive ledger accounting. Four whale accounts provide USD26.6m/15.1% of net inflow; double counting and observational price impact do not establish washing or intent ([Tsang and Yang f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Anatomy%20of%20a%20blockchain%20prediction%20market%20-%20Polymarket%202024%20election.md)).
- Sirolly and colleagues flag 24.2% of historical Polymarket share volume in November 2022–October 2025. This is shares rather than dollars; an unsupervised detector lacks ownership ground truth and abstains in three largest markets, so nondetection is not exoneration ([Sirolly et al. f1–f3, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Network-Based%20Detection%20of%20Wash%20Trading.md)).
- Rothschild and Sethi observe Trader B spending over USD375,000 sustaining Intrade prices from 7:30–9pm on 2012 election night, with convergence after withdrawal. Near-USD7m loss refers to the whole campaign; motive and sincere disagreement remain unresolved ([Rothschild and Sethi f1–f3, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Trading%20Strategies%20and%20Market%20Microstructure%20-%20Evidence%20from%20a%20Prediction%20Market.md)).

## Views

The experiment authors' conclusions are conditional on liquidity, incentives and information disclosure; observational concentration can support price-impact analysis without identifying private motive ([Deck v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Affecting%20policy%20by%20manipulating%20prediction%20markets%20-%20Experimental%20evidence.md); [Hanson v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Information%20aggregation%20and%20manipulation%20in%20an%20experimental%20market.md); [Rothschild and Sethi v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Trading%20Strategies%20and%20Market%20Microstructure%20-%20Evidence%20from%20a%20Prediction%20Market.md)).

## Contradictions

The two laboratory designs do not test the same attacker, disclosure or replication conditions. A nonsignificant pricing-error coefficient is not proof of immunity, and one subsidized session is not a general real-money effect estimate ([Deck f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Affecting%20policy%20by%20manipulating%20prediction%20markets%20-%20Experimental%20evidence.md); [Hanson f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Information%20aggregation%20and%20manipulation%20in%20an%20experimental%20market.md)).

## Key numbers

- Manifold: 817 main markets; 5.59pp day-sixty active-arm difference, SE1.35pp ([Rasooly and Rozzi f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/How%20manipulable%20are%20prediction%20markets.md)).
- Suspected wash pattern: 24.2% of share volume in the detector's dated population, without ownership ground truth ([Sirolly et al. f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Network-Based%20Detection%20of%20Wash%20Trading.md)).

## Open questions

Neighboring forecast-value and regulation topics retain wider market-use questions; no new shared Q-note is created.

## Gaps

Replicated concealed attacks in liquid real-money settings, ground-truth common ownership, causal decision effects and matched persistence measurements remain missing.

## Sources
- [The Anatomy of a Blockchain Prediction Market: Polymarket in the 2024 U.S. Presidential Election](../sources/Epistemics%20and%20persuasion/2026-10-19/Anatomy%20of%20a%20blockchain%20prediction%20market%20-%20Polymarket%202024%20election.md) · tier 1 · paper · 2026
- [How manipulable are prediction markets?](../sources/Epistemics%20and%20persuasion/2026-10-19/How%20manipulable%20are%20prediction%20markets.md) · tier 1 · paper · 2025
- [Network-Based Detection of Wash Trading](../sources/Epistemics%20and%20persuasion/2026-10-19/Network-Based%20Detection%20of%20Wash%20Trading.md) · tier 1 · paper · 2025

- [Affecting policy by manipulating prediction markets: Experimental evidence](../sources/Epistemics%20and%20persuasion/2026-10-19/Affecting%20policy%20by%20manipulating%20prediction%20markets%20-%20Experimental%20evidence.md) · tier 2 · paper · 2013
- [Information aggregation and manipulation in an experimental market](../sources/Epistemics%20and%20persuasion/2026-10-19/Information%20aggregation%20and%20manipulation%20in%20an%20experimental%20market.md) · tier 2 · paper · 2006
- [Trading Strategies and Market Microstructure: Evidence from a Prediction Market](../sources/Epistemics%20and%20persuasion/2026-10-19/Trading%20Strategies%20and%20Market%20Microstructure%20-%20Evidence%20from%20a%20Prediction%20Market.md) · tier 2 · paper · 2016
