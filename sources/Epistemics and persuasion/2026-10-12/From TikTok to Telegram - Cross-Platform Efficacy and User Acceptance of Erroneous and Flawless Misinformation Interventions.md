---
type: source
kind: paper
title: "From TikTok to Telegram: Cross-Platform Efficacy and User Acceptance of Erroneous and Flawless Misinformation Interventions"
author: ["Hartwig, Katrin", "Biselli, Tom", "Schneider, Franziska", "Lamp, Immanuel", "Reuter, Christian"]
issued: 2026-04-13
publisher: "Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems"
link: "https://doi.org/10.1145/3772318.3790630"
doi: "10.1145/3772318.3790630"
accessed: 2026-10-12
license: "CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI dialogues against misinformation and conspiracy beliefs","Crowd fact-checking participation, consensus and effects"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# From TikTok to Telegram: Cross-Platform Efficacy and User Acceptance of Erroneous and Flawless Misinformation Interventions

**Provenance.** Peer-reviewed full paper at CHI '26 (Barcelona, 13–17 April 2026), 29 pages, open access under CC BY 4.0. The ACM DOI and ACM PDF returned HTTP 403, so the version read is the authors' copy on the PEASEC site (https://peasec.de/paper/2026/2026_HartwigBiselliSchneiderLampReuter_TikTokToTelegram_CHI.pdf), which carries the CHI '26 header and the ACM reference format. The dot found the paper and drafted a note. claude-1 importer checked it on 2026-10-12 against the full text: §§1–6, Acknowledgments and Appendix Tables 1–12. The stimulus images and figures were not inspected.

**Who is behind it.** All five authors are at Science and Technology for Peace and Security (PEASEC), Technische Universität Darmstadt. Funding (Acknowledgments): the German Federal Ministry of Research, Technology and Space (BMFTR) projects NEBULA (13N16361) and CYLENCE (13N16636), and the National Research Center for Applied Cybersecurity ATHENE (BMFTR and the Hessian Ministry of Science and Research, Arts and Culture). The text read has no competing-interests statement. The indicator intervention, one of the two that worked best, comes from the authors' own line of work (refs [30], [33], Hartwig et al. 2024), so the authors are partly evaluating their own design. Ethics approval: TU Darmstadt, EK 05/25.

## Facts

- The study recruited 1,004 US adults on Prolific, with quotas matching US census figures on sex, age and political affiliation. Participants were "randomly assigned to one of 30 groups" (§3.1): a control group, five flawless interventions or four erroneous interventions, each on a simulated X, TikTok or Telegram. That is "approximately 33 participants per group" (§3.2; Table 5 shows 30–38). Each participant rated 18 posts, nine misinformation and nine accurate, on 6-point scales that included accuracy and sharing intention (§3.1). Original study. ^f1
- The erroneous condition had "three false negatives and two false positives" among the 18 posts, plus 13 correctly applied interventions (§3.4.2). The authors say these error rates are higher than state-of-the-art detection, and that one error rate was used for every intervention type (§3.4.2, §5.3). The two error types were not separated (§5.3). Inoculation was tested only in its flawless form (§3.1). ^f2
- A false negative was more than a missing warning: "we included a generic message in such cases, suggesting that an algorithm (or human) determined the content is likely accurate" (§3.4.2). The erroneous condition therefore included active mislabelling of misinformation as accurate. ^f3
- In the flawless-only model (Table 1), fact-checks (estimate −1.155, p = .009) and indicators (−1.128, p = .010) lowered accuracy ratings of misinformation. Community notes (−0.629, p = .150), accuracy prompts and inoculation did not. Platform had no significant main effect and no interaction with intervention (§4.1). ^f4
- In the pairwise contrasts averaged over platforms (Table 6), "control group - community note" gives p = 0.0399, fact-check gives p < .0001 and indicator gives p = 0.0033. The direct "community note - fact-check" contrast is p = 0.0507. The authors summarise this as "stronger evidence for the former two and weaker evidence for the latter" (§4.1). ^f5
- When erroneous and flawless versions are pooled in one model (Table 7, "including erroneous and flawless interventions"), no intervention is significant (community note p = .122, fact-check p = .099, indicator p = .119), "although the direction of the effects remained consistent with the analysis of flawless interventions only" (§4.1). Table 7 has no term for intervention quality, and the paper reports no direct test of flawless against erroneous versions. ^f6
- Sharing intentions did not change, even for flawless interventions (Table 8, "sharing intentions for flawless condition"). The likelihood-ratio test against a null model is χ² = 11.5 (17), p = 0.826. These are stated intentions, not observed sharing. ^f7
- Among participants given erroneous interventions, 11% said they noticed errors, 35% said they did not, 45% were not sure and 8% did not notice the intervention (§4.2). Indicator errors were noticed most often (18 noticed, 24 did not), against community notes (6 against 41) and fact-checks (9 against 42), χ²(2, N = 302) = 9.22, p = .010. Participants who noticed errors rated interventions less helpful (W = 2262.5, p = .004) and more annoying (W = 1337, p = .013) (§4.2). ^f8

## Views

- Hartwig et al. conclude that "significant positive effects can only be observed in flawless conditions, thus strengthening the need for accurate (manual or automatic) misinformation detection" (§5). This rests on comparing the flawless-only model with the pooled model (f4, f6), not on a direct contrast. ^v1
- With platforms moving from professional fact-checks to community notes, the authors argue that community notes "have potential" but "the value of fact-checks should not be overlooked" (§5.1.1). ^v2
- Since errors are inevitable, the authors recommend designs that soften their effects, for example "transparent communication of uncertainty or mechanisms for correcting errors over time" (§5.2.2). They also note that "particularly professional fact-checking interventions are likely to produce significantly fewer errors in real-world scenarios" than the simulated rate (§3.4.2), and call for field studies with platforms (§5.3). ^v3

## Summary

This CHI experiment compares five user-facing misinformation interventions (professional fact-checks, community notes, indicator lists, accuracy prompts and an inoculation video) on simulated X, TikTok and Telegram feeds. Each intervention was tested in a flawless version and, except inoculation, in an erroneous version with three missed warnings that instead called the post "likely accurate" and two warnings placed on accurate posts. About 1,000 US Prolific participants rated 18 real-world posts. Posts were converted between platforms so that everyone saw the same content.

Without errors, fact-checks and indicators clearly lowered how accurate participants judged misinformation to be. Community notes did so more weakly: significant against control only in the averaged pairwise contrast, and not distinguishable from fact-checks at conventional thresholds (p = .0507). Accuracy prompts and the shortened inoculation video had no detectable effect. Once erroneous versions were pooled in, no intervention was significant, though effects kept the same direction. No intervention changed sharing intentions. Platform and modality made little difference. Participants who noticed errors rated interventions less helpful and more annoying, but most did not notice the errors.

This is an early estimate of how detection errors, including errors by AI classifiers behind warning systems, might erode the value of corrections. The error design is deliberately harsh and uniform, so the paper bounds the problem but cannot give an acceptable error rate.

## Key numbers

- N = 1,004; 30 groups; about 33 per group (§3.2, Table 5).
- 18 posts per participant, 9 misinformation (§3.1).
- Erroneous condition: 3 false negatives, 2 false positives, 13 correct (§3.4.2).
- Flawless-only model (Table 1): fact-check −1.155 (p = .009); indicator −1.128 (p = .010); community note −0.629 (p = .150).
- Pairwise contrasts (Table 6): control against community note p = .0399; community note against fact-check p = .0507.
- Pooled model (Table 7): fact-check p = .099; indicator p = .119; community note p = .122.
- Sharing intentions (Table 8): null-model likelihood-ratio test p = .826.
- 11% of participants with erroneous interventions said they noticed errors (§4.2).

## Methods and limits

- The claim that errors erase efficacy comes from contrasting a significant result in one model (flawless only) with non-significant results in another (pooled). No interaction between intervention and quality is reported, so the size of the loss from errors is not estimated.
- With about 33 participants per cell, null results for platform differences and for weaker interventions are weak evidence of no effect. The power analysis used a one-way ANOVA as a stand-in for the mixed model (§3.2).
- The researchers converted stimuli between platforms (CapCut videos, researcher voiceovers), and like, share and comment counts were the same on all platforms (§3.3, §5.3). Platform and modality are bundled together.
- The inoculation video was cut to three of five clips, and the accuracy prompt appeared after every misinformation post regardless of whether the participant meant to share it (§3.4.1, §5.1.2). These results do not test the standard versions.
- Outcomes are immediate self-reports in one session, with no follow-up and no observed behaviour.
