---
type: source
kind: paper
title: "It Works When It Works: Measuring the Direct and Indirect Effects of AI Labels on Political Images"
author: ["Sanderson, Zeve", "Tucker, Joshua A", "Zhong, Wei"]
issued: 2025-10-29
publisher: "Center for Open Science"
link: "https://doi.org/10.31235/osf.io/nf785_v1"
doi: "10.31235/osf.io/nf785_v1"
accessed: 2026-10-18
license: "CC BY 4.0 (OSF record and linked licence)"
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

# It Works When It Works

**Provenance.** Found through unlabelled-provenance searches; read the October 29, 2025 OSF v1 preprint, especially pp. 9–13 and 17–27. Retrieved its primary file through the OSF API and verified the linked CC BY 4.0 licence. Bib verified. The PDF orders the byline Sanderson, Zhong, Tucker and names the first two as co-first authors; frontmatter retains bib’s author ordering. Full text: It Works When It Works - Direct and indirect AI image label effects - Full text.

**Who is behind it.** NYU Center for Social Media and Politics researchers. Its disclosed supporters include NSF, Knight, Charles Koch, Hewlett, Craig Newmark Philanthropies, Siegel Family Endowment and NYU (p. 1). This is a preprint, not verified here as a peer-reviewed publication.

## Facts

- The authors recruited "752 respondents in Study 1" and "788 in Study 2" through Qualtrics, restricted to US adults (p. 13). Study 1 ran September 19–30, 2024; Study 2 April 18–25, 2025 (pp. 10–12). Original quota-balanced surveys. As of the 2025-10-29 preprint. ^f1
- Study 2 compares two preceding labelled synthetic images versus two preceding unlabelled synthetic images, then one unlabelled synthetic image in both arms: "it is always presented without a label" (p. 11). Original sequential partial-labelling manipulation. As of the 2025-10-29 preprint. ^f2
- Direct labels reduced perceived human origin by −.304 on a five-point scale, but had no detectable veracity effect (b=−.037, SE=.026) or sharing effect (b=.006, SE=.024): "no statistically significant effect" (p. 20). Original Study 1 outcomes, with sharing distinguished from origin attribution. As of the 2025-10-29 preprint. ^f3
- The Study 2 veracity spillover was b=.055, SE=.079, adjusted p=.585: "no statistically significant effect" (pp. 23–24). Unlabelled sharing was b=−.084, SE=.103, adjusted p=.585 (p. 24). Original immediate intention and factual-occurrence judgments, not observed posts. As of the 2025-10-29 preprint. ^f4
- Unlabelled perceived-human-origin spillover was b=.163, SE=.117, adjusted p=.550, "not statistically distinguishable from zero" (p. 23). Original preregistered test; it differs from factual truth in f4. As of the 2025-10-29 preprint. ^f5
- The alternative pathway analysis is explicitly "exploratory (non-preregistered)" (p. 25). Its positive direct and negative mediated effects concern provenance; neither pathway was significant for veracity or engagement (p. 26). Original analysis, not randomized mediation. As of the 2025-10-29 preprint. ^f6

## Views

- Sanderson, Zhong and Tucker propose that a presence/absence cue raises perceived humanness while heightened AI awareness lowers it, partially cancelling. They expressly condition this account on post hoc modelling and sequential ignorability (pp. 25–27); it is a mechanism hypothesis rather than a positive total truth/sharing spillover result. ^v1

## Summary

This preprint distinguishes human-versus-AI origin, whether an image’s implied event really happened, and intentions to like, share, comment or seek information. Study 1 crosses actual image origin with presence of Meta-style Made with AI labels, including incorrect labels. Matched political-image pairs seek to reduce confounding from arbitrary stimulus selection. Labels shift perceived production method, but the study finds no detectable direct effect on factual occurrence ratings or sharing.

Study 2 gives the unlabelled-rest question a particularly clear counterfactual: everyone’s last image is synthetic and has no label; only prior exposure to labels differs between arms. The preregistered total effects are not significant for origin, veracity or sharing. This is informative null evidence, rather than confirmation of an adverse sharing spillover. Participants were not experimentally assigned information quantifying label incompleteness, and no cryptographic credential was shown or removed.

The exploratory mediation result motivates the title’s more nuanced account: inferred humanness might increase directly but be counterbalanced by a skeptical baseline after earlier labelled images. That account does not establish improved or impaired truth discernment, and the corresponding truth and engagement pathways were not significant. The paper’s narrative should therefore be read alongside its preregistered total effects. There is no delayed retention test or observed sharing.

## Key numbers

- 752 and 788 respondents (p. 13; f1).
- Study 2: veracity .055 (SE .079); sharing −.084 (SE .103); human-origin attribution .163 (SE .117), all nonsignificant (pp. 23–24; f4–f5).

## Methods and limits

- Political images, quota rather than probability sampling, simulated social media posts and self-reports. Separate outcome scales cannot be treated as comparable percentage changes.
- Study 2’s preregistration was amended before fielding after a platform-policy change (p. 12, n. 6).
- The Study 2 model description includes participant fixed effects alongside a between-person exposure indicator while the stated target is each person’s final image (p. 19). Code was not inspected here; identification/implementation needs checking before treating that specification as independently validated.
- CC BY grant verified for OSF v1; neither raw participant data nor inferential code was replicated in this run.
