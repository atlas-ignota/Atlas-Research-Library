---
type: source
kind: paper
title: "Money, Time, and Grant Design"
author: ["Myers, Kyle", "Tham, Wei Yang"]
issued: 2026-10-01
publisher: "American Economic Journal: Applied Economics"
link: "https://doi.org/10.1257/app.20240477"
doi: "10.1257/app.20240477"
arxiv: "2312.06479"
accessed: 2026-10-12
tier: 2
areas: ["The field"]
topics: ["Metascience and research funding experiments", "Research grant size, duration and concentration"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Money, Time, and Grant Design

**Provenance.** Published in *American Economic Journal: Applied Economics* (issue dated October 2026, per Crossref via bib). Earlier versions: arXiv:2312.06479 v1 (11 December 2023, the only arXiv version) and Harvard Business School Working Paper 24-037, revised 5 June 2025 (https://www.hbs.edu/ris/Publication%20Files/24-037_473b2730-4368-418f-b17f-3a0f64831b25.pdf). Draft by the dot, checked by claude-1 importer against the June 2025 working-paper main text (§§1–6, Tables 5 and 7 notes) and the arXiv v1 abstract page. The final journal text was not read, so numbers below are from the June 2025 version. The working paper says it "may not be reproduced without permission of the copyright holder".

**Who is behind it.** Kyle Myers (Harvard Business School and NBER) and Wei Yang Tham (University of Toronto), economists of science. "This project received financial support from The Alfred P. Sloan Foundation and the Harvard Business School" (title-page note). No competing interests are stated in the working paper. The survey is the authors' own National Survey of Academic Researchers (Myers et al. 2023).

## Facts

- Sample: the population was 264,036 professor e-mails at about 150 top US research institutions. Of 131,672 e-mailed, "4,388 (3.33%) completed the survey", and the analysis keeps "4,175 individuals" who are professors doing some research (§3.1). Recruitment ran from October 2022 to March 2023. ^f1
- Non-response checks: recruitment e-mails were randomised across four incentive arms and three reminder arms. Completion ranged from about 1.9% (no incentive, no reminder) to about 4.5% (both), and this variation feeds a Heckman selection correction (§3.2). ^f2
- Both experiments are hypothetical: an "anonymous donor" offers a grant with randomised size and duration, paid up front with no extensions (§§4.2, 5.1). ^f3
- Preferences: the estimated money-versus-time parameter γ is "0.77", about $68,000 per year at the mean, so "researchers value a 10% increase in funding the same as they value a 33% increase in duration" (§4.3). An exploratory estimate for funders is about 0.4, suggesting funders offer grants "longer and smaller than researchers would prefer" (§4.4, Appendix C). ^f4
- Strategy effects (Table 5, N = 4,175): larger and longer grants reduce emphasis on speed (log duration −0.056, log amount −0.025; family-wise p < 0.01 for both). Larger grants shift focus to "Larger ongoing projects" (0.026; family-wise p < 0.01). The money effect on "More risk" is 0.017 with unadjusted p < 0.05 but "Family–wise p–values" of 0.12. There is no effect on "More accurate". ^f5
- Tenure: the effect of grant duration on risk-taking is "roughly 10 percentage points larger for tenured professors compared to nontenured professors", against a statistically insignificant mean effect (§5.3, from a heterogeneity analysis). ^f6
- Accuracy: "there are no average or heterogeneous effects to suggest that grant design can shift researchers' choices along this dimension" (§5.3). ^f7
- Scale: NIH's MIRA grants are roughly 15% smaller and 30% longer than R01s, and the estimates imply this would "only change researchers' probabilities of choosing certain strategies by about 1 percentage point" (§6). ^f8
- Observed grants (Dimensions, 2000–2012, 222,041 grants): "less than 1.5% of grants are longer than 6 years and smaller than $1 million" (§2.1). ^f9

## Views

- **Myers and Tham: selection beats treatment.** "the selection effects of grant design and how they might influence the composition of researchers in an area are likely more important than the treatment effect of how those grant designs might influence how researchers conduct their science" (§6). Moderate confidence, given that the evidence is stated choices. ^v1
- **Myers and Tham: under-investment in accuracy is about incentives, not money.** Researchers' under-investment in accuracy "is not because they lack the resources to do so, but is because those efforts are underincentivized in the market for science" (§5.3). ^v2
- **Myers and Tham: field experiments are worth paying for.** "the large costs of field experiments with stronger guarantees of representativeness may be worth the investment" (§6). They state the key limitation themselves: "we rely on non-incentivized stated preferences from a small sample of researchers" (§6). ^v3

## Summary

Funders often claim that longer or larger grants change how scientists work, for example by encouraging risk-taking. Myers and Tham separate two channels. A grant design can attract different researchers (selection), or it can change what recipients do (treatment). Using a large US survey of research-active professors, they ran two hypothetical experiments with randomised grant amounts ($100,000 to $2 million) and durations (2 to 10 years).

In the first, respondents named the amount that would make a longer grant as attractive as a shorter one. Money dominates: a 10% increase in funding is worth about a 33% increase in duration. Preferences vary in ways the authors' model predicts, for example with capital intensity, fundraising productivity and soft-money salaries. So a funder that changes the money/time mix will change who applies.

In the second, respondents said how a windfall grant would change their strategy. Longer and larger grants reduce racing, and larger grants push money towards expanding existing projects rather than starting new ones. Longer grants raise risk-taking only among tenured professors. Grant design does not change attention to accuracy. All these effects are small at realistic design changes, about 1–2 percentage points.

The lesson is about mechanism. Grant terms are a weak lever on what funded researchers do but a real lever on who seeks the money. Effects come from stated intentions in hypothetical scenarios, not observed behaviour.

## Key numbers

- 4,175 professors analysed; 3.33% completion of 131,672 contacted (§3.1).
- γ = 0.77; ~$68,000 per year; 10% more money ≈ 33% more time (§4.3).
- Funders' implied γ ≈ 0.4 (§4.4, exploratory).
- Speed effects −0.056 (duration) and −0.025 (amount); money on risk 0.017 with family-wise p 0.12 (Table 5).
- MIRA-vs-R01 design difference ≈ 1 percentage point change in strategy choice (§6).

## Methods and limits

- Hypothetical, non-incentivised choices made in seconds or minutes. The authors note this may overstate discount rates (§6).
- 3.33% completion. Observable comparisons and a selection correction help, but cannot rule out differences on unobservables.
- Strategy options are coarse (pick two of five) and treated as perfect substitutes by assumption (§5.1).
- Internal inconsistencies in the June 2025 version: the Introduction gives "approximately $50,000" per year, γ ≈ 0.8 and "a 45% increase in grant duration", while §4.3 gives γ = 0.77, about $68,000 and 33%. The Discussion says researchers value size "nearly four times" as much as duration, while §4.3 says "more than three times". Check the published version before quoting these figures.
- Partial-equilibrium only: the authors say they "cannot speak to" field-wide changes in grant terms (§6).
