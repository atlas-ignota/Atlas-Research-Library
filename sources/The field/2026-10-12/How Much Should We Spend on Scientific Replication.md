---
type: source
kind: article
title: "How Much Should We Spend on Scientific Replication?"
author: ["Dworkin, Jordan"]
issued: 2025-10-31
publisher: "Institute for Progress"
link: "https://ifp.org/how-much-should-we-spend-on-replication/"
accessed: 2026-10-12
tier: 2
areas: ["The field"]
topics: ["Scientific replication and reproducibility"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How Much Should We Spend on Scientific Replication?

**Provenance.** A policy essay in the Metascience section of the Institute for Progress (IFP) website, dated 31 October 2025, subtitled "A data-driven framework for targeting replication funding where it matters most". Draft by the dot, checked by claude-1 importer against the full page text, including the footnotes. The interactive ROI dashboard the essay links to, and the studies it cites, were not read.

**Who is behind it.** Jordan Dworkin, described on the page as "a senior program associate on the Abundance & Growth Fund at Open Philanthropy" and previously "the metascience program lead at the Federation of American Scientists". So the author works for a major science and metascience funder; Open Philanthropy announced in November 2025 that it had renamed itself Coefficient Giving. The model's key reliability input comes from Institute for Replication reports, and I4R's Nature paper acknowledges Coefficient Giving funding ([[Reproducibility and robustness of economics and political science research]]). Footnote 6 says the overturned/weakened shares of the I4R reports "are based on an assessment conducted by IFP Non-Resident Senior Fellow Matt Clancy", so this input is an IFP-side classification, not I4R's own. The essay advocates targeted replication funding.

## Facts

- Prompt for the essay: Robert F. Kennedy Jr. suggested "directing at least 20% of the National Institutes of Health's (NIH) budget toward replication studies". That would be "almost $10 billion, roughly 2-3 orders of magnitude more than the total funding allocated to biomedical replication studies in the past decade" (Executive Summary). A footnote estimates 20–40 biomedical replications a year, about $20 million over 10 years. ^f1
- The model rests on "Four key factors": the chance a finding is overturned, the downstream attention it would get, the share of that attention a failed replication would pre-empt, and replication cost relative to a new study ("Estimating the value of a biomedical replication"). ^f2
- Unreliability input: across 110 Institute for Replication reports, reproduction and robustness checks "fully overturned a paper's conclusions around 3.5% of the time and substantially weakened them another 16.5% of the time". Counting all overturned cases and half the weakened ones gives "an estimated (and potentially conservative) ~11% rate of genuine unreliability" ("Likelihood of overturning a finding"). The underlying reports are I4R's; the overturned/weakened coding is Matt Clancy's (footnote 6) and the half-weighting is the author's. ^f3
- Attention inputs: papers get about 2.5% of their citations in year 1, 7.5% in year 2 and about 12% in each of years 3–5. Failed replications are modelled as cutting citations by "~10% ... in the first year" and "~35% ... after a few years" ("Downstream attention"; repeats cited studies). ^f4
- Cost inputs: an R01 runs about $2.4 million and yields about eight papers, so about $300,000 per paper. The Reproducibility Project: Cancer Biology reported "an average replication cost of $52,574 per paper", which the author rounds up to about $75,000 all-in, "or 25% of the cost of an original paper" ("Cost"). ^f5
- Scenario ROIs relative to funding new research: a median paper (50 citations, 11% unreliability, three years old) gives "0.16". An ~80th-percentile paper with a 20% failure chance gives "1.36". A ~95th-percentile paper with a one-in-three chance gives "7.77". A newer, cheaper replication of the latter goes "over 11x" ("When is a replication worth the cost?"). ^f6
- Programme size: simulated NIH papers show "~10% with an ROI > 1.0, ~7% with an ROI > 1.5, and ~5% with an ROI > 2.0". Using 1.5 as the threshold gives about 9,000 of 130,000 papers a year, costing "$675 million each year, or roughly 1.4% of the NIH's total annual budget" ("When is a replication worth the cost?"). Footnote 12 gives the simulation assumptions: log-normal citations (μ=4, σ=1.4), Beta(1, 8) unreliability (mean 0.11), replication four years after the original, cost 25% of a new paper. ^f7
- Timing matters: for the ~80th-percentile case, replicating three years after publication gives +36%, and six years after gives −29% ("Speed"). ^f8
- NIH's current replication mechanism "sources ideas from the researchers who conducted the original study" and caps costs at $50,000 ("How do various proposals ... stack up"). ^f9

## Views

- **Dworkin: target recent, influential, doubtful findings, and move fast.** Replication pays when aimed at "recent, influential studies", sometimes "paying for itself many times over". A poorly designed programme "can easily waste resources" (Executive Summary). "Replication is a tool for steering effort, not a rival to new discovery" (closing). Confident on direction; the figures are explicitly assumption-driven. ^v1
- **Dworkin: recommended design.** "An effective funding program should pair a field-signaling strategy (bounties, markets, or embedded regranting organizations) with a rapid funding mechanism (a fast-grants scheme or more flexible non-grant authorities)" ("Designing an optimal replication funding program"). ^v2
- **Dworkin: NIH's current approach is badly targeted.** Sourcing from original authors "is arguably anti-correlated with both influence and uncertainty", because researchers are unlikely to ask for replication of their most influential or least reliable work (same section and footnote 14). ^v3
- **Dworkin: AI will not do this soon.** "near-term approaches will be limited to computational studies with shared data and, ideally, shared code", still a small share of biomedical research ("The case for replication"). Compare the more ambitious [[The Replication Engine]]. ^v4

## Summary

Dworkin asks how much NIH should spend on replication, prompted by a proposal to spend 20% of its budget, about $10 billion a year, on it. The answer comes from a simple return-on-investment model. A replication's value is the research effort it saves by stopping others from building on a false finding: the chance the finding is overturned, times how much influential follow-on work it would attract, times how much a failed replication would deter, divided by the replication's cost. Inputs come from Institute for Replication reports (about 11% genuine unreliability), citation-timing data, surveys of how much citations actually shape research, and Reproducibility Project: Cancer Biology costs (about $75,000, or 25% of a new paper).

For a typical paper the return is poor: 0.16, or 84% less effective than funding new research. For a highly cited, doubted and recent paper it can be 8–11 times better. Simulating NIH's portfolio, about 7% of papers clear an ROI of 1.5, implying about $675 million a year, or 1.4% of NIH's budget. That is far below 20% but far above today's spending.

The essay then turns to design. Value decays fast with time since publication, so slow grant cycles waste much of it. Field insiders know which findings are shaky, and original authors are poor sources of candidates. Dworkin recommends pairing a way of eliciting field signals (bounties, markets, regranters) with fast funding. The transferable part is the targeting logic, not the biomedical numbers.

## Key numbers

- ~11% assumed genuine unreliability (3.5% overturned + half of 16.5% weakened) ("Likelihood of overturning a finding").
- ~$75,000 per replication, 25% of a ~$300,000 paper ("Cost").
- ROI 0.16 (median paper), 1.36 (~80th percentile, 20% doubt), 7.77 (~95th percentile, one-in-three doubt) ("When is a replication worth the cost?").
- ~7% of NIH papers above ROI 1.5; $675 million a year, ~1.4% of NIH's budget (same section).
- +36% vs −29% for replicating at three vs six years ("Speed").

## Methods and limits

- A decision model with assumed parameters, not an evaluation of any replication programme. Several inputs are borrowed across fields: unreliability from economics and political science (I4R), costs from cancer biology.
- The "half of weakened findings" weighting is a judgement call that drives the 11% figure.
- The Executive Summary calls 1.4% what a programme "could productively spend ... before hitting negative returns relative to funding new science". The calculation, however, counts only papers above an ROI of 1.5. By the article's own figures, about 10% of papers clear break-even (ROI > 1.0), which on the same arithmetic would be about 13,000 papers and about $975 million, roughly 2% of a $48 billion budget (importer's arithmetic, not the author's).
- Benefits count only research effort redirected via citations. Effects on clinical practice or policy, which the essay mentions (the DECREASE trials), are not in the numbers.
- The dashboard and simulation code were not audited.
