---
type: source
kind: paper
title: "People are skeptical of headlines labeled as AI-generated, even if true or human-made, because they assume full AI automation"
author: ["Altay, Sacha", "Gilardi, Fabrizio"]
issued: 2024-10-01
publisher: "PNAS Nexus"
link: "https://doi.org/10.1093/pnasnexus/pgae403"
doi: "10.1093/pnasnexus/pgae403"
accessed: 2026-10-18
license: "CC BY 4.0"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["AI identity disclosure and persuasive intent"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI headline labels: missing and noisy labels and spillover tests

**Provenance.** Found through implied-truth/AI searches. Read publisher JATS via [Europe PMC](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11443540/fullTextXML); direct PMC helper fetch returned a challenge page. Journal DOI verified; preprint DOI 10.31234/osf.io/83k9r is another edition of this work. Full text: AI headline labels - Missing and noisy labels and spillover tests - Full text.

**Who is behind it.** University of Zurich political-communication researchers; ERC grant 883121 funded the project. Authors declare no competing interests. The conclusions favour specifying what AI use means and distinguishing origin from harmfulness.

## Facts

- The abstract reports two US/UK experiments, "N = 4,976". As of October 2024; original research. The methods contain inconsistent recruited/excluded counts and a Study 2 date typo; do not infer precise final arm sizes from the abstract total. ^f1
- Study 1 included control, correct, missing, noisy, and false-label arms. Missing labels means "only four out of eight AI-generated headlines are labeled"; noisy labels also mislabel four human headlines (Study 1, Design and procedure). Original 16-headline task with true/false and human/AI items; labels are absent entirely on the remaining items. As of the 2024-10-01 publication. ^f2
- The Study 1 spillover comparison found "no statistically significant effect on unlabeled headlines" for either human or AI origin (Results, RQ3-exploratory). Original immediate accuracy/sharing ratings; this exploratory analysis is not a demonstrated zero effect. As of the 2024-10-01 publication. ^f3
- In Study 2 the unlabelled comparison was b=0.04, 95% CI [−0.04, 0.11], p=.34: again "no statistically significant effect" (Results, RQ4). Original pooled accuracy/sharing analysis, not separate coefficients for the two endpoints. As of the 2024-10-01 publication. ^f4
- Direct label effects on accuracy were b=−0.21 [−0.33, −0.08], p=.002 in Study 1 and −0.12 [−0.20, −0.04], p=.002 in Study 2. Corresponding sharing estimates were −0.12 [−0.34, 0.10], p=.27 and −0.10 [−0.21, 0.02], p=.085: "only the decrease in perceived accuracy was statistically significant" (Study 2, H1; Study 1, H1). Original six-point outcomes. As of the 2024-10-01 publication. ^f5
- Study 2 explicitly told everyone: "If you see AI-generated headlines, they will be explicitly labeled as such" (Design and procedure). Original complete-coverage instruction; its unlabelled rest is human content, unlike Study 1’s missing-label arm. As of the 2024-10-01 publication. ^f6

## Views

- Altay and Gilardi infer that generic AI labels evoke full automation: weaker definitions involving editing or a first draft attenuate the adverse ratings, whereas describing whole-article generation resembles giving no definition (Study 2, RQ1; Discussion). They recommend clear definitions; these mechanism tests concern labelled content. ^v1

## Summary

Study 1 varies both whether labels miss AI headlines and whether they incorrectly flag human headlines. All arms contain true and false material of both origins. Participants assess either accuracy or willingness to share, allowing these outcomes to be distinguished. Direct labelling lowers accuracy ratings; separately estimated sharing effects are less precise, despite the abstract’s broader language.

The authors also compare the unlabelled rest across environments. They report no detectable spillovers in Study 1, whose spillover question was exploratory. Study 2 again reports no detectable spillover, but it labels all AI content and tells participants AI items will be labelled. It therefore does not replicate the missing-label manipulation. Study 2 also changes the procedure: each person reports sharing first and accuracy second for ten headlines, rather than being assigned one outcome.

The paper crosses factual truth with AI involvement, but its main AI-label effects are similar across true and false headlines. A reduction in all accuracy ratings is not automatically improved truth discernment. Neither study tests cryptographic credentials or a delay after exposure. The accessible main article reports combined spillover estimates or qualitative nulls; separate accuracy-versus-sharing spillover coefficients in the supplement were not checked in this run.

## Key numbers

- Missing arm: four of eight AI headlines labelled (f2).
- Study 2 spillover: b=.04 [−.04, .11], p=.34 on six-point responses (f4); this is not a percentage-point estimate.
- Direct belief and sharing estimates are separately retained in f5.

## Methods and limits

- Source names were removed from Facebook-format stimuli, but AI labels remained on selected items. This does not isolate absent C2PA credentials under known incomplete provenance coverage.
- Study 1’s reported methods do not establish an explicit participant briefing that labels are incomplete. Study 2’s stated briefing instead promises full AI labelling.
- Mixed models include participant, headline and news-set random effects. Data and preregistrations are linked, but not reanalysed here. Main-text spillover analyses pool outcome types; no delayed or observed sharing endpoint.
