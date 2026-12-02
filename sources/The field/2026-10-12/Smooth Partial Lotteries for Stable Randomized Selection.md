---
type: source
kind: paper
title: "Smooth Partial Lotteries for Stable Randomized Selection"
author: ["Goldberg, Alexander", "Fanti, Giulia", "Shah, Nihar B."]
issued: 2026-05-19
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.20069"
arxiv: "2605.20069"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["The field"]
topics: ["Metascience and research funding experiments"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Smooth Partial Lotteries for Stable Randomized Selection

**Provenance.** arXiv preprint (cs.LG, cs.GT): v1 19 May 2026, v2 21 May 2026. It is not peer-reviewed. The dot's draft dated it by v2; bib gives the v1 date. Draft by the dot, checked by claude-1 importer against the v2 PDF: Abstract, §§1–7, Conclusion with Limitations, Acknowledgments, and Appendices F–G. Proofs and the code (github.com/akgoldberg/smooth lottery, as printed) were not checked.

**Who is behind it.** Alexander Goldberg, Giulia Fanti and Nihar B. Shah, Carnegie Mellon University. "This work was supported in parts by NSF 1942124, 2200410, and DGE2140739 as well as the Gates Foundation" (Acknowledgments). One of the two existing mechanisms they test against, MERIT (Goldberg et al., 2025), is the same authors' earlier design. No competing-interest statement.

## Facts

- Problem: three-tier lotteries (fund, lottery, reject) are unstable. In real ICLR, NeurIPS and Swiss NSF data, "a single one-point review change can change a paper's selection probability by more than 0.3 under either MERIT or the Swiss NSF mechanism" (§7.1). ^f1
- Definition: a rule is L-smooth if the total change in marginal selection probabilities is bounded by L times the change in review scores. "if a single review changes by δ, the total absolute change in selection probabilities is at most L δ" (§3, Definition 3.1). ^f2
- Mechanism: the Clipped Linear Lottery scales each candidate's utility by a slope L/(2Du), adds a common intercept chosen so that probabilities clipped to [0, 1] sum to the budget k, then samples a size-k set with those marginals, for example by systematic sampling (Algorithm 1). The rule itself predates the paper (RankMax, Kong et al. 2020; Bairaktari et al. 2023); the contribution is its smoothness analysis for lotteries (§2). ^f3
- Theory: its worst-case regret "matches a lower bound for any smooth selection rule up to a factor of (1 − k/n)" (Abstract). It also never lowers a candidate's probability when the budget rises, which existing lottery designs can violate (§4). ^f4
- Data: ICLR 2025 (n = 3,710), NeurIPS 2024 (n = 4,034), Swiss NSF (n = 353) and synthetic Beta scores (n = 200). "For ICLR and NeurIPS, we restrict to accepted papers and simulate allocating oral presentations" (§7). ^f5
- Baselines were given "leave-one-out intervals" (the range of mean scores from dropping one reviewer at a time) (§7.1), and "utility is the mean normalized score" (Appendix F). ^f6
- Stated limit: "we do not study how smooth lotteries affect reviewer behavior or institutional decision-making in practice" (Conclusion, Limitations). ^f7

## Views

- **Goldberg, Fanti and Shah: make smoothness a design principle.** They conclude "that smoothness is a useful and tractable design principle for randomized selection" and that the Clipped Linear Lottery is "a simple, effective, and interpretable mechanism for enforcing it" (Conclusion). ^v1
- **The authors: choose the tool by the failure mode.** "If the funder wants the lottery to reflect uncertainty about which proposals are better, especially when numerical review scores are not fully trusted, then an interval-based method such as MERIT ... is a natural fit. If the funder wants to limit how much any one review score can affect selection probabilities, then Clipped Linear Lottery is the more direct tool" (§2). ^v2

## Summary

Many funders now use partial lotteries. Top proposals are funded, bottom ones rejected, and a middle band is drawn at random. The point is to stop panels agonising over meaningless score differences near the cut. The authors observe that this design only moves the problem. A one-point change in one review can push a proposal across the lottery boundary and change its chance of funding by a third or more. They show this happens in practice on real review data, under both the Swiss NSF procedure and their own earlier interval-based method.

Their fix is to make funding probability rise linearly with the aggregate score between two clip points, with the slope set by a chosen smoothness level and the intercept by the budget. They prove that this rule is close to the best possible trade-off between stability and selecting high scorers, compare it with differential-privacy and softmax-style alternatives, and confirm the bounds empirically. On conference and SNSF data it gives a better stability/utility trade-off than existing lotteries.

The guarantees are about scores, not science. Utility is defined as the mean review score, and the scale is assumed to be meaningful. The conference tests simulate choosing oral presentations among accepted papers. Effects on panel time, legitimacy and reviewer behaviour, the main reasons funders adopt lotteries, are left untested. This is a concrete, simple option for any grantmaker that randomises near the funding line.

## Key numbers

- More than 0.3 change in a paper's selection probability from one one-point review change under existing designs (§7.1).
- Regret within a factor (1 − k/n) of the lower bound for any smooth rule (Abstract).
- Datasets: ICLR 3,710; NeurIPS 4,034; Swiss NSF 353; synthetic 200 (§7; Appendix F).
- Acceptance rates tested: 10%, 33%, 50% (§7).

## Methods and limits

- Utility equals the mean normalised review score, so "higher utility" means higher scores by construction, not better research.
- Smoothness assumes review scales are meaningful enough to define a "small" change. The authors say interval methods suit funders who distrust the scale (§2).
- The analysis assumes an exact, globally Lipschitz utility; real estimates may be noisy or only locally smooth (Limitations).
- Conference experiments are simulations of oral selection among accepted papers, not of acceptance decisions.
- Only marginal probabilities are fixed. Which combinations of grants get funded depends on the sampling scheme chosen (§4).
- One of the two baselines is the authors' own earlier method.
