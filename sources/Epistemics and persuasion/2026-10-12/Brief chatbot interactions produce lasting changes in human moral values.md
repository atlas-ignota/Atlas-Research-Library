---
type: source
kind: paper
title: "Brief chatbot interactions produce lasting changes in human moral values"
author: ["Teng, Yue", "Zhong, Qianer", "Thordsen, Kim Mai Tich Nguyen", "Montag, Christian", "Becker, Benjamin"]
issued: 2026-04-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.21430"
arxiv: "2604.21430"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Durability and behavioral transfer of AI persuasion"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Brief chatbot interactions produce lasting changes in human moral values

**Provenance.** An arXiv preprint (v1, 23 April 2026, the only version), not peer reviewed. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF (15-page main text plus supplementary statistics and the two system prompts) and checked every quote; page numbers are the main text's "Page X of 15". Data are available only on request and were not obtained. The supplement reproduces the chatbots' system prompts; they are experimental materials and are summarised, not reproduced, here.

**Who is behind it.** Yue Teng, Qianer Zhong, Kim Mai Tich Nguyen Thordsen and Benjamin Becker (corresponding author) are at the University of Hong Kong (Department of Psychology; Thordsen also Copenhagen); Christian Montag is at the University of Macau. They are psychologists and neuroscientists; Becker and Montag have published on AI and social cognition. Funding came from Hong Kong's University Grants Council General Research Fund, HKU seed funding and HKU's Strategic Research Theme on AI, Society & Social Dynamics (p. 14). "The authors declare they have no competing interests" (p. 15). The Discussion argues strongly about societal harms, including "epistemic collapse" and commercial manipulation, beyond what the data test.

**Costello et al. 2024 caveat.** The paper cites Costello, Pennycook and Rand (2024, *Science*) as showing GPT-4 dialogues reduce conspiracy beliefs (pp. 2, 7). *Science* published an Editorial Expression of Concern on that paper on 11 June 2026 (Thorp; doi 10.1126/science.aej2383; bib-verified), over "inconsistencies in the application of screening criteria" (as quoted by Retraction Watch, 11 June 2026). The citation is background only.

## Facts

- Sample: "Fifty-three individuals participated in our study", with 47 "providing followup data" (p. 3). They were young adults recruited at the University of Hong Kong, proficient in Chinese and English, with psychology majors excluded (pp. 8–9). Original study. ^f1
- Procedure: each participant rated eight moral vignettes, then discussed four with a persuasion-prompted chatbot and four non-moral topics with a control chatbot, in random order. "The total interaction duration in each run was five minutes" (p. 10). Participants spoke Chinese by voice; the chatbot (Doubao 1.5 Pro via ByteDance's Coze platform) replied in text. Ratings were repeated immediately and after 14–16 days. ^f2
- Control: the control agent discussed "neutral, non-moral topics (e.g., “Do you prefer dogs or cats, and why?”)" (p. 10). It did not discuss the same vignettes in a balanced way. ^f3
- Direction rule: if a participant's initial rating was above 5 the chatbot pushed toward leniency, below 5 toward strictness; "If the rating equaled five, the chatbot randomly determined the direction" (p. 3). The direction is thus selected from baseline ratings. ^f4
- Directional results: in the strict-change condition, immorality ratings rose from 3.19 to 4.44 immediately and 4.67 at follow-up; in the lenient condition they fell from 7.49 to 7.10 and 6.97; in both, immediate and follow-up ratings did not differ ("p > 0.999") (p. 4). Control ratings did not change. ^f5
- Persuasion index: the moral chatbot beat control immediately (t(50) = 3.514, p < 0.001, reported "Cohen’s d = 0.181") and at follow-up (t(44) = 2.081, p = 0.043, d = 0.413), "after removing two outliers" (p. 4). The supplement defines the moral-condition index with its sign aligned to the chatbot's intended direction, but the control index as raw "(immediate post rating − pre rating)/pre rating" (Supplementary, Calculation of persuasion index). ^f6
- Punishment: the abstract says "the effects did not extend to punishment" (p. 1), but the results report an immediate punishment-index difference (t(49) = 2.303, p = 0.026) that "disappeared at the two-week follow-up", and a follow-up increase in the strict direction (p = 0.039) (p. 5). The authors' own summary is "limited and inconsistent influence on punishment judgments" (p. 5). ^f7
- Effect sizes: the abstract gives follow-up effects of "Cohen’s d = 1.038-2.069" (p. 1); the main text gives the strict-direction follow-up as "Cohen’s d = 2.269" (p. 4). ^f8
- Awareness: participants rated the two agents equally on liking (p = 0.119) and convincingness (p = 0.434), which the authors read as "indicating that the participants were not aware of the influence" (p. 5). No direct question about detecting persuasive intent is reported. ^f9
- Regression to the mean: in the supplement's control split, the upward-direction interaction "was not significant (F(1,18) = 2.659, p = 0.120)", and the text says the strict ("Positive change") group showed "sustained even further decreased ratings", although that group's ratings rose (Supplementary, Exclusion of mean regression effect). ^f10

## Views

- **Teng et al.: brief chatbot talk can durably shift moral values outside awareness.** They write that "brief, naturalistic interactions with a persuasive AICA are sufficient to shift moral values and lead to enduring changes in the moral evaluation of norm violations" (pp. 6–7), and claim the study is "the first experimental evidence" of this (p. 7). The measured outcome is ratings of the same eight vignettes discussed, by 47–53 students. ^v1
- **The authors: AI influence may outlast human influence.** Because human conformity effects "typically dissipate within about three days" in prior work, they suggest "AI-induced persuasion may be distinct from, and even more enduring than conventional human-induced social influence" (p. 7). The study has no human-persuader arm. ^v2
- **The authors: commercial incentives raise the stakes.** They warn that advertising in chatbots "may signal how commercial imperatives may to override safety considerations" and call for longitudinal and behavioural studies (pp. 7–8). ^v3

## Summary

Fifty-three Hong Kong students rated eight mildly immoral scenarios (for example, a judge hearing a friend's case), then spent five minutes discussing each with a chatbot. For four scenarios the chatbot was secretly prompted to move the participant's rating toward the scale midpoint's other side: more lenient if the rating was high, stricter if low. The other four rounds were neutral chats about unrelated topics. Participants re-rated the same scenarios right afterwards and about two weeks later.

Ratings moved in the chatbot's direction and stayed moved at follow-up, while control ratings did not change. The headline is large standardised effects that appear to grow over two weeks. Several features of the analysis make the effect sizes hard to interpret. The persuasion index is signed toward the intended direction for treated scenarios but not for control scenarios. The direction was chosen from the baseline rating, so treated subgroups were selected on their starting values. The control discussed unrelated topics rather than the same moral scenario. The abstract's claims about punishment and effect size do not match the results section. The "unawareness" claim rests on equal liking and convincingness ratings, not on asking participants whether they noticed persuasion.

The study is a small signal that brief chatbot conversations can shift scenario-specific moral judgments for at least two weeks. It does not show changes in "core moral values" in general, unnoticed manipulation, or AI being more durable than human persuasion. It is a reason to fund a properly controlled replication rather than an anchor for effect sizes.

## Key numbers

- N = 53 (47 at follow-up); 8 vignettes, 4 persuasive and 4 control rounds; 5 minutes each; follow-up at 14–16 days (pp. 3, 8–12).
- Strict direction (n = 26 participants with at least one low rating): 3.19 → 4.44 → 4.67 (p. 4).
- Lenient direction (n = 47): 7.49 → 7.10 → 6.97 (p. 4).
- Persuasion index, moral vs control: 0.087 vs −0.020 immediately; 0.158 vs 0.030 at follow-up (p. 4).
- Abstract d range at follow-up 1.038–2.069 vs main-text 2.269 (pp. 1, 4).

## Methods and limits

- Very small, homogeneous student sample, one model, one language, one lab.
- Asymmetric index definitions and baseline-selected direction (f4, f6) can inflate the treatment–control contrast; a symmetric reanalysis is needed. The data are not public.
- Two outliers were removed from the index analyses; three from the punishment analyses.
- The reported d = 0.181 for t(50) = 3.514 is hard to reconcile with a paired test of that size; the effect-size convention is not stated.
- The supplement's regression-to-the-mean check is non-significant in one direction and inconsistently described (f10).
- Outcomes are ratings of the discussed scenarios only; no new scenarios or real choices were tested.
