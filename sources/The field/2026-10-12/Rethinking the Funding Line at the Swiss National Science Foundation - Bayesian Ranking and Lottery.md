---
type: source
kind: paper
title: "Rethinking the Funding Line at the Swiss National Science Foundation: Bayesian Ranking and Lottery"
author: ["Heyard, Rachel", "Ott, Manuela", "Salanti, Georgia", "Egger, Matthias"]
issued: 2022-07-12
publisher: "Statistics and Public Policy"
link: "https://doi.org/10.1080/2330443X.2022.2086190"
doi: "10.1080/2330443x.2022.2086190"
arxiv: "2102.09958"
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

# Rethinking the Funding Line at the Swiss National Science Foundation: Bayesian Ranking and Lottery

**Provenance.** Published open access (CC BY 4.0) in *Statistics and Public Policy* on 12 July 2022 (bib). Preprint: arXiv:2102.09958, v1 19 February 2021, v3 30 May 2022. The dot's draft gave the v3 date and arXiv as publisher; the journal record now governs. Draft by the dot, checked by claude-1 importer against the full main text of arXiv v3 (Abstract, §§1–5, Acknowledgment). The journal version (Taylor & Francis returned HTTP 403) and the online supplement were not read, so section labels follow v3.

**Who is behind it.** Rachel Heyard and Manuela Ott (Data Team, Swiss National Science Foundation; Heyard also at the Center for Reproducible Science, University of Zurich), Georgia Salanti (University of Bern) and Matthias Egger (University of Bern and University of Bristol). The authors disclose: "the team carrying out this study included several researchers affiliated with the SNSF. As the researchers' expectations might influence interpretation, critical comment and review of our approach from independent scholars and other funders will be particularly welcome" (§5). The method was built for, and illustrated on, the authors' own funder. No funding statement appears in v3; the acknowledgment thanks the SNSF National Research Council "for fruitful discussions".

## Facts

- Context: the SNSF "introduced a lottery for proposals in the middle group of good but not excellent proposals" (Abstract). Background cited: two Finnish Academy panels reviewing the same proposals agreed with a kappa of 0.23 (§1, repeating Fogelholm et al. 2012). ^f1
- Method: a Bayesian hierarchical model of reviewer scores that accommodates "the fact that different assessors have different grading habits" (§5). Proposals are ranked by expected rank, which "incorporates both the magnitude and uncertainty of the estimated differences between proposals" (Abstract). ^f2
- Funding line: a provisional line is drawn at the expected rank of the last fundable proposal. Proposals whose credible intervals overlap it enter a lottery. "Note that the 50% CrI was a political choice, to ensure small random selection groups" (§2.4), because "The lottery element being controversial" led them to start with a 50% interval (§5). ^f3
- Case studies use 2020 SNSF data: the February 2020 Postdoc.Mobility call and 353 Project Funding proposals from the April 2020 call to the Mathematics, Natural and Engineering Sciences division. They "simulate recommendations" rather than report actual decisions (§3). Example: in the Medicine panel, five proposals funded, five rejected, and "Two proposals are randomly selected for funding among the four proposals ranked as sixth to ninth" (§3.1). ^f4
- Simulation: the ordinal model with heterogeneous residuals had the lowest error, but the simple normal model beat the remaining approaches. The authors recommend the simpler model (§4). ^f5
- Code and data: an R package (ERforResearch) and case-study data on Zenodo (Supplemental Materials and Data). ^f6

## Views

- **Heyard et al.: better than averages, but a support tool.** "we are confident that the method presented here is an improvement over the commonly used approaches to ranking proposals and defining funding lines". It "should not be seen as a mechanistic cookbook approach to decision making but as a tool that can provide decision support" (§5). ^v1
- **Heyard et al.: efficiency and bias.** Lengthy panel discussions over near-indistinguishable proposals raise the risk of bias; "The method proposed here avoids such discussions and thus may increase the efficiency of the process, reduce bias and costs" (§5). Hedged ("may"); no measurement is offered. ^v2
- **Heyard et al.: funders should experiment.** "We encourage other funders to conduct studies and test evaluation approaches to improve the evidence base for rational and fair research funding" (§5). ^v3

## Summary

Grant panels usually rank proposals by average reviewer score and fund down to a budget line. Near that line, scores are often nearly identical and reviewers disagree, so the cut is partly chance. This paper, by SNSF staff and academic collaborators, proposes a principled way to decide where chance should be made explicit.

A Bayesian hierarchical model estimates each proposal's latent quality while allowing for reviewers who score harshly or leniently. It then computes each proposal's expected rank with a credible interval. The provisional funding line sits at the expected rank of the last proposal the budget allows. Proposals whose intervals overlap that line are treated as indistinguishable and entered into a lottery; those clearly above are funded and those clearly below rejected. The width of the interval, and so the size of the lottery, is a policy choice. The SNSF chose a narrow 50% interval to keep lotteries small, because lotteries are controversial.

The authors illustrate the method on two 2020 SNSF calls and show by simulation that the Bayesian ranking recovers true ranks better than simple averages under their model. They present it as decision support, not automation.

The paper is the reference design for the "modified lottery" that funders now use, including the Swiss procedure. A later paper shows that interval-based lotteries like this one can jump sharply when a single review changes ([[Smooth Partial Lotteries for Stable Randomized Selection]]).

## Key numbers

- 353 Project Funding proposals (MINT division, April 2020), four panels, ~30% success rate; provisional line at the 106th proposal (§3.2).
- 50% credible interval used to define the lottery group (§2.4).
- Kappa 0.23 between two Finnish Academy panels (§1; repeats Fogelholm et al. 2012).

## Methods and limits

- Quality is a latent quantity inferred from review scores, not observed research impact. Better recovery of "true rank" is shown only under the authors' simulation assumptions.
- The first model treats ordinal 1–6 scores as continuous. The ordinal alternative is offered but not preferred (§5).
- Adjusting for reviewer severity assumes that differences between reviewers are noise rather than informative expertise.
- Case studies are simulations on past calls, not evaluations of decisions actually made with the method.
- Authors affiliated with the funder whose process is described.
