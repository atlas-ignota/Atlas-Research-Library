---
type: "source"
kind: "paper"
title: "How manipulable are prediction markets?"
author: ["Rasooly, Itzhak","Rozzi, Roberto"]
issued: "2025-03-05"
publisher: "arXiv"
link: "https://arxiv.org/abs/2503.03312"
arxiv: "2503.03312"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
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

# How manipulable are prediction markets?

**Provenance.** Preregistered field-experiment preprint found through searches for causal price-manipulation evidence. Reading sub-agent read venue, experimental design, persistence estimates and follow-up; parent wrote this note. The read edition is arXiv v1, not an assumed later revision.

**Who is behind it.** Rasooly and Rozzi are affiliated with Sciences Po/Paris School of Economics and the University of Siena. They themselves execute the experimental interventions. No platform employment or funding conflict was verified in the read dossier. Field intervention offers causal price evidence but depends on market selection and the venue's incentives.

## Facts
- Between December 2023 and April 2024, 817 Manifold markets were randomized to +5-point, −5-point or no-trade conditions (§4, pp. 15–16). Quote: "817" (Table 2, p. 21). Eligible markets had at least ten traders and had to be affordable to move. Original randomized field experiment, v1 March 2025; this is not a random sample of all prediction markets. ^f1
- After 60 days, the estimated YES-treatment minus NO-treatment difference was 5.59 percentage points, robust SE 1.35pp, n=817; restricting to 771 unresolved markets gave 5.86pp, SE 1.14pp. Table 2 prints "0.0559" on the probability scale (p. 21, visually checked), converted here to percentage points. Original experiment; the initial between-arm gap was ten points, not five. At seven days the reported gap was 7.48pp (Table 3, p. 22). ^f2
- The main currency could be used to support charities, but "it is not possible to convert Mana back into dollars" (§3, p. 13). A separate follow-up moved 110 dollar-redeemable Sweepcash markets by ±4 points in December 2024–February 2025, investing $1,729.20 (§6, pp. 25–28). Original intervention records, not a dollar cost estimate for Polymarket or Kalshi. ^f3

## Views
- Rasooly and Rozzi interpret the persistent treatment gap as evidence that dispersed traders do not necessarily erase even uninformed price shocks quickly. They examine liquidity/participation moderators and argue more liquid markets can be harder to influence, while those moderator relationships are not themselves randomized. ^v1

## Summary
This is unusually direct evidence because the researchers create price moves using random treatment assignment rather than infer manipulation from unusual positions. In the main Manifold experiment, markets with sufficient participation and an affordable required trade receive a five-point upward move, a five-point downward move, or no trade. The two active arms therefore initially differ by ten percentage points. The estimated between-arm gap remains 7.48 points at a week and 5.59 points after sixty days (Tables 2–3, pp. 21–22), although the exact estimand varies across persistence specifications.

The economic setting is central to interpretation. Mana is a play currency that could benefit charities but cannot be cashed out by the trader. Persistence in this setting cannot by itself establish that a sufficiently funded actor could durably move a liquid real-money national-election contract. The authors add a smaller follow-up on 110 dollar-redeemable Sweepcash markets, with ±4-point moves and $1,729.20 total invested. It has no untreated arm, and only six days of observation are available for the complete follow-up sample (§6).

Selection also matters: the main design requires at least ten traders while excluding unaffordable moves, so it selects a slice of the market-depth distribution. The intervention identifies how the induced price shock affects later prices under those conditions. It does not directly estimate accuracy loss against eventual outcomes, changes in voter beliefs, or prevalence of real manipulative actors. Despite these boundaries, it is stronger causal evidence of persistence than observational whale narratives.

## Key numbers
- Main experiment: 817 markets, ±5pp arms; initial between-arm gap 10pp.
- Day 60 gap 5.59pp (SE 1.35pp); unresolved subset n=771, gap 5.86pp (SE 1.14pp), Table 2.
- Sweepcash follow-up: 110 markets, ±4pp; $1,729.20 invested, not a realized loss measure.

## Methods and limits
- Preregistered market-level randomization supplies causal price-persistence evidence. Liquidity moderator associations do not have the same causal status.
- Manifold venue, selected affordable trades, currency regime and short dollar-redeemable follow-up limit transfer.
- Treatment-arm differences are not the same as a single arm's residual movement versus its counterfactual or a guaranteed manipulation cost.
