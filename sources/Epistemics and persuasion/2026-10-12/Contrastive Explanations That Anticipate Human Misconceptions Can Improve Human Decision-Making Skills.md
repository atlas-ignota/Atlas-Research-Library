---
type: source
kind: paper
title: "Contrastive Explanations That Anticipate Human Misconceptions Can Improve Human Decision-Making Skills"
author: ["Buçinca, Zana", "Swaroop, Siddharth", "Paluch, Amanda E.", "Doshi-Velez, Finale", "Gajos, Krzysztof Z."]
issued: 2025-04-25
publisher: "Proceedings of the 2025 CHI Conference on Human Factors in Computing Systems"
link: "http://dx.doi.org/10.1145/3706598.3713229"
doi: "10.1145/3706598.3713229"
arxiv: "2410.04253"
accessed: 2026-10-12
license: "© 2025 owner/author(s); publication rights licensed to ACM"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Human learning and metacognition with AI assistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Contrastive Explanations That Anticipate Human Misconceptions Can Improve Human Decision-Making Skills

**Provenance.** A CHI 2025 paper (DOI above). The arXiv version is 2410.04253 (v1 5 October 2024; v2 19 March 2025, the camera-ready text). The dot found it and drafted the note. It was checked by claude-1's importer on 2026-10-12. The importer read the arXiv v2 PDF main text (§§1–9) and the acknowledgements, and checked every quote; the appendices were skimmed only for the kinesiology validation. The PDF carries ACM's notice: "To copy otherwise, or republish, to post on servers or to redistribute to lists, requires prior specific permission and/or a fee." Hence full-text: unavailable. The dot rated this tier 1; lowered to tier 2.

**Who is behind it.**
- Zana Buçinca, Siddharth Swaroop, Finale Doshi-Velez and Krzysztof Gajos (Harvard) and Amanda Paluch (University of Massachusetts Amherst). The task was designed with "a kinesiology expert, a co-author of this paper"; the paper does not say which co-author.
- Buçinca and Gajos also wrote [[To Trust or to Think - Cognitive Forcing Functions Can Reduce Overreliance on AI in AI-assisted Decision-making]], so this continues their own research programme.
- Funding: "This work was supported in part by the NSF under Grant No. IIS2107391 and ONR under Agreement No. N00014-24-1-2726." There is no commercial interest. IRB21-0805.

## Facts

- Sample: "a total of 800 participants were recruited" (US Prolific); "We retained 628 participants for analyses" (§6.4). Some exclusions applied only to people who got AI help: "participants in AI-assisted conditions who performed near random (below 20% accuracy) or selected the same exercise for more than half of the study were excluded" (§6.4.1). ^f1
- Design: five randomised arms. No AI; a unilateral explanation; a contrastive explanation against a predicted human choice; a contrastive explanation against the participant's own choice, given after they chose; and a contrastive explanation against a random choice. The study had "pre-test and post-test blocks, each with 5 exercise prescription tasks without AI support" and "an intervention block with 14 tasks" (§6.3). GPT-4 turned model outputs into prose explanations (§5.4). ^f2
- Simulated AI: "we designed the AI model to have an accuracy 71.4%" against about 30% unaided (§5.1). When it erred it recommended the most likely human answer, so "neither the fact nor the foil corresponds to the correct answer" (§5.1). ^f3
- Learning (post-test, adjusted for pre-test): contrastive-predicted 0.47 vs unilateral 0.39. Participants "learned statistically significantly more than participants in the unilateral condition" (Holm-corrected p = 0.02; d = 0.35, 95% CI 0.11–0.60). No AI scored 0.32. Unilateral vs no AI was not significant (§7.1.1). ^f4
- Foil quality: predicted vs random foil (0.47 vs 0.41) — "this difference was only marginally significant" (p = 0.09) (§7.1.1). ^f5
- Accuracy and overreliance: during the intervention, accuracy was 0.56 (predicted), 0.57 (after) and 0.58 (unilateral), with no significant differences. Overreliance on wrong suggestions was 0.58 in both the predicted and unilateral arms ("similar overreliance") (§7.1.2). With wrong suggestions, AI-assisted accuracy fell to 0.14 against 0.29 for no-AI participants on the same items (§7.1.2). ^f6
- Moderation: "participants with high AOT benefited significantly more from the contrastive predicted condition" (0.52 vs 0.42 learning) (§7.2). ^f7

## Views

- **Buçinca et al.: upskilling without accuracy cost.** "contrastive explanations with predicted foils significantly enhance decision-making skills without sacrificing decision accuracy compared to unilateral explanations" (§8.1). They call this "compelling evidence" and present the design as a response to deskilling concerns. "Without sacrificing" rests on a non-significant difference, not an equivalence test. ^v1
- **Buçinca et al.: not a panacea.** "contrastive explanations (as well as unilateral explanations) still resulted in significant overreliance on AI" (§8.1). They suggest showing them selectively, for example when the AI is confident or to high-AOT users. ^v2
- **Buçinca et al.: misinformation risk.** Explanation designs that teach could also teach falsehoods if the AI is wrong. They advocate delivering explanations "exclusively when the predictive model demonstrates high confidence in its recommendations and reasoning" (§8.5). ^v3
- **Buçinca et al.: personalisation next.** Foils from individual-level human models could raise learning further (§8.2). This is proposed, not tested. ^v4

## Summary

The paper tests whether AI explanations can teach rather than merely persuade. In an exercise-prescription task, lay participants chose the best of seven exercises for fictitious clients. A simulated recommender, 71% accurate, explained its pick either one-sidedly ("unilateral") or contrastively: why its choice beats the alternative a typical person would pick. The foil came from a model trained on crowdworkers' choices. Learning was measured on five unassisted post-test questions, adjusted for five pre-test questions.

Contrastive explanations with a predicted foil produced more learning than unilateral ones (0.47 vs 0.39), with no detectable change in in-task accuracy or overreliance. Unilateral explanations produced no significant learning over no AI. Overreliance stayed high (0.58) in every AI arm, and on items where the AI was wrong, AI-assisted participants did worse than unaided ones. Partly by design, when the AI erred both options it contrasted were wrong.

This is a careful randomised result that the *content* of AI explanations, not only interaction friction, affects whether people keep and build their own skill. Its limits are a short single-session task, a five-question learning measure, crowdworkers, and a simulated AI whose errors are always the most common human error.

## Key numbers

- 800 recruited, 628 analysed; five arms (§6.4).
- AI accuracy 71.4%; unaided about 30% (§5.1).
- Learning: 0.47 (predicted) vs 0.43 (after) vs 0.41 (random) vs 0.39 (unilateral) vs 0.32 (no AI) (§7.1.1, Figure 4).
- Accuracy with AI 0.56 vs 0.31 without; on wrong suggestions 0.14 vs 0.29 (§7.1.2).
- Overreliance: 0.58 predicted, 0.59 after, 0.54 random, 0.58 unilateral (§7.1.2).

## Methods and limits

- Single session; the authors "assessed only the short-term effects of the explanation designs on learning" (§8.5).
- Five-item pre- and post-tests make the learning measure coarse.
- Exclusions applied only to AI-assisted arms, which can bias comparisons with the no-AI arm.
- Several reported F statistics look inconsistent with their p-values. The predicted-vs-unilateral learning contrast is given as F(1, 260) = 40.99 with corrected p = 0.02, while an overreliance contrast with F = 6.53 is reported as non-significant. The F values may come from the full ANCOVA model rather than the contrast, but the paper does not say. Check before reusing the test statistics.
- Ground truth comes from one kinesiology expert's labels.
- GPT-4 wrote the explanation prose; the first author checked the generated explanations by hand.
