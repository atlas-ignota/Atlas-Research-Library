---
type: source
kind: paper
title: "Threats to the sustainability of Community Notes on X"
author: ["Arjmandi-Lari, Zahra", "Mantzarlis, Alexios", "Stafford, Tom"]
issued: 2025-10-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.00650"
arxiv: "2510.00650"
accessed: 2026-10-12
license: "CC BY-SA 4.0 (arXiv listing); the paper's footnote asserts CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI-written Community Notes","Crowd fact-checking participation, consensus and effects"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Threats to the sustainability of Community Notes on X

**Provenance.** A short arXiv preprint (v1, 1 October 2025, the only version). The arXiv comment reads "6 pages, 7 figures, submitted to ICWSM2025"; no acceptance is recorded. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF and checked every quote. The online supplementary material with the sensitivity analyses and the code at github.com/zahraarjm were not examined.

**Who is behind it.** Zahra Arjmandi-Lari (independent researcher), Alexios Mantzarlis (Cornell Tech) and Tom Stafford (University of Sheffield). Li and Bakker cite a May 2026 article by Mantzarlis in the newsletter Indicator on AI writers' share of notes ([[AI Fact-Checking in the Wild - A Field Evaluation of LLM-Written Community Notes on X]]). The acknowledgements thank three individuals; no funding or competing-interest statement appears. The framing is critical of the platform: it calls X "a private platform owned by a mercurial billionaire" (§2).

## Facts

- Display rate: the proportion of notes rated helpful, and so shown, "is low, 10%, and declining" (Abstract). Helpful notes as a share of the total have been "broadly declining since May 2024" (§4.3). ^f1
- Size: "930 thousand users contributed or rated at least one note to the feature, now called Community Notes, by December 2024" (§1). From the second half of 2024 the base "had stabilized at around 40,000 MAAs" (monthly active authors), or 605,000 including raters (§4.1). ^f2
- Concentration: "In 2024, the top 1% of Community Notes authors wrote 32% of all helpful notes, and the top 7.5% were responsible for 50% of all helpful notes" (§4.1). ^f3
- Churn: "Fewer than half (46%) of the authors who contributed to Community Notes in the first half of 2023 were still active one year later, and only 29% by the first half of 2025." Year-on-year persistence worsened, "with 40% of first-time authors in H2 2023 still contributing in H2 2024 and 34% of first-time authors in H1 2024 active in H1 2025" (§4.2). The share of new authors who write a second note within four months has been falling, apart from a bump in late 2024 (§4.2, Figure 4). ^f4
- Publication effect (regression discontinuity): first-time notes from 2024, cutoff at the 0.4 helpfulness threshold, window ±0.05; "This window leaves 5,999 observations in the analysis (3,007 below the cutoff, 2,992 above)". "The local average treatment effect was 0.052 (SE = 0.03), with a p-value of 0.04 (t = 2.03)", 95% CI [0.002, 0.101] (§4.3). The outcome is binary, so this is 5.2 percentage points; the authors call it "a 5% increase". ^f5
- Robustness: placebo cutoffs at 0.3 and 0.5 showed no effect, and windows of 0.025, 0.1 and 0.2 gave comparable estimates (§4.3). Reported in a supplement not read here. ^f6
- Outage: during a May 2025 period when notes were not visible on X, "contributors dropped to 57% of their usual range, but didn't completely cease" (§4.3). ^f7
- Data handling: scores were recalculated with the unmodified open-source algorithm; "Where relevant, we restrict our analysis to the 78% of Notes published due to scores derived from the core algorithm". "No Notes Needed" notes were excluded from the publication analysis on the assumption that their authors are not motivated by publication (§3). ^f8

## Views

- **Arjmandi-Lari, Mantzarlis and Stafford: falling publication threatens the contributor base.** "Having a note published increases first-time author retention by 5%; if the rate of published notes keeps decreasing, that will reduce the incentive for second-time authors further. All in all, this speaks to risks to the sustainability of the Community Notes system" (§5). They call the effect "small, but robust" (§4.3). ^v1
- **The authors: the effect of AI notes is unknown.** On X's announcement, made while they were writing, that AI-authored notes would join Community Notes: "It is not clear if this is a response to a perceived decline in human participation, nor is it clear how competition with AI-authored notes will affect human Note authors" (§5). ^v2

## Summary

A brief descriptive and quasi-experimental look at the people who write Community Notes on X, written just as AI writers arrived. Authorship grew to about 40,000 monthly active authors in 2024 and then levelled off once the programme was open worldwide. Output is concentrated: the top 1% of authors wrote about a third of helpful notes. Many authors drop out after one note, and persistence has weakened.

The central result uses the fixed 0.4 publication threshold. First-time authors whose note scored just above it were about 5 percentage points more likely to write again than those just below, an effect the authors call small but robust. Since only about one note in ten is shown, and that share is falling, they argue that the programme is losing one of its few incentives.

The relevance is indirect. AI writers add notes that compete for the same scarce human raters (see [[How Human Feedback Shapes AI-generated Community Notes]]) and may outcompete human authors for publication. This paper is the baseline for asking whether that erodes the human community; it does not test it.

## Key numbers

- About 10% of notes shown (Abstract).
- About 40,000 monthly active authors from H2 2024; 605,000 including raters; 930,000 contributors by December 2024 (§§1, 4.1).
- Top 1% of authors: 32% of helpful notes; top 7.5%: 50% (§4.1, 2024).
- One-year persistence: 46% (H1 2023 cohort), 40% (H2 2023), 34% (H1 2024) (§4.2).
- RDD: n = 5,999; effect 0.052, 95% CI [0.002, 0.101], p = 0.04 (§4.3).

## Methods and limits

- The running variable is described inconsistently: the text uses a note's maximum ("max score at or above 0.4"), while Figure 7 plots the "Final Note Score". The outcome is described both as "the probability of an author going on to write subsequent notes" and as "future note publication by that author (0 or 1)". Which was used affects the interpretation.
- The follow-up window for the RDD outcome is not stated; the four-month window applies to the separate persistence indicator.
- No density (manipulation) or covariate-balance tests are shown in the main text.
- The estimate is local to first-time authors near the threshold. It says nothing about raters, repeat authors, or a change in the threshold itself.
- Cohort persistence figures are descriptive. Data end before AI writers became significant.
