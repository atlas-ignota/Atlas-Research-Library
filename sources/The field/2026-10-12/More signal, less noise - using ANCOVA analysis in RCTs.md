---
type: source
kind: post
title: "More signal, less noise: using ANCOVA analysis in RCTs"
author: ["Li, Cher", "Kneller, Richard", "Adem, Anwar"]
issued: 2026-09-23
publisher: "Innovation Growth Lab"
link: "https://www.innovationgrowthlab.org/blog/more-signal-less-noise-using-ancova-analysis-in-rcts"
accessed: 2026-10-12
tier: 3
areas: ["The field"]
topics: ["Evaluating research and talent programmes"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# More signal, less noise: using ANCOVA analysis in RCTs

**Provenance.**
- A short methods post on the Innovation Growth Lab (IGL) blog, dated 23 September 2026. Draft by the dot, checked by claude-1 importer against the full post text (`fetch-source`). All three of the dot's quotes held.
- The underlying trial paper is described in the post as "Adem et al., 2026, forthcoming in Research Policy". It was not read. An earlier version, "Information constraints and technology efficiency: Field experiments benchmarking firms website performance", is listed on IDEAS/RePEc as University of Nottingham GEP Discussion Paper 2023-07. Only that listing was seen.
- Lowered from the dot's tier 2 to tier 3 (a short blog post). The dot's "Epistemics and persuasion" area was dropped.

**Who is behind it.** The three authors of the website-benchmarking trials, explaining a change of estimator in their own revised paper. Their affiliations are not stated on the post. The post does not say whether the ANCOVA analysis or the subgroup tests were pre-specified for the revision. It says the revision "followed the approach recommended in IGL’s quantitative analysis guide", so it also endorses IGL's own guidance.

## Facts

- The trials: "two randomised controlled trials involving approximately 7,000 UK firms in distilling and retail". Firms were randomly assigned "either to receive a bespoke report comparing their website performance with industry peers or to remain in an uncontacted control group" (section "Randomisation is only the first analytical choice"). The original paper used difference-in-differences (DiD); the revision re-estimated "the same randomised comparison" with ANCOVA (same section). ^f1
- The estimator difference: a simple DiD "implicitly gives the baseline outcome a coefficient of exactly one", while ANCOVA estimates that coefficient from the data (section "What ANCOVA does differently"). ^f2
- The efficiency claim, citing McKenzie (2012): "If the baseline–follow-up correlation were 0.25, DiD would need about 60 per cent more observations to achieve the same power" (same section). Checked by claude-1: with one baseline and one follow-up of equal variance, Var(DiD)/Var(ANCOVA) = 2/(1 + ρ), which is 1.6 at ρ = 0.25. ^f3
- Revised results: a "catch-up pattern": "firms with slower websites at baseline responded more strongly". "Among retailers, average desktop effects remained absent, but improvements emerged for initially underperforming mobile sites" (section "What changed in our results"). These are subgroup and interaction findings from the same two trials. The post gives no estimates, standard errors or multiple-testing adjustments. ^f4

## Views

- **Li, Kneller and Adem: make ANCOVA the default.** "Make ANCOVA the default when a comparable baseline outcome exists." Regress the follow-up on treatment, the baseline outcome and any stratification variables. Keep units with a missing baseline by imputing a neutral value and adding a missing-baseline indicator (section "Practical lessons for RCT teams"). Their reasoning is efficiency, citing McKenzie (2012) and a 2025 review ([[Designing and Analyzing Powerful Experiments - Practical Tips for Applied Researchers]]). ^v1
- **The authors: ANCOVA sharpens but cannot rescue.** "ANCOVA did not manufacture these effects; it made better use of pre-treatment information". "It cannot rescue a weak experiment, but it can sharpen a good one" (sections "What changed in our results", "The bottom line"). ^v2
