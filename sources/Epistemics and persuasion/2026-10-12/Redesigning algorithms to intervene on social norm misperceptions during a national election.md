---
type: source
kind: paper
title: "Redesigning algorithms to intervene on social norm misperceptions during a national election"
author: ["Brady, William J.", "Doyle, Meriel", "Elnakouri, Abdo", "Finkel, Eli J.", "Jackson, Joshua Conrad", "Kteily, Nour", "Parker, Victoria", "Puryear, Curtis", "Spelman, Trevor", "Teeny, Jacob", "Torres, Mark"]
issued: 2026-05-27
publisher: "Nature"
link: "http://dx.doi.org/10.1038/s41586-026-10536-1"
doi: "10.1038/s41586-026-10536-1"
accessed: 2026-10-12
license: "Springer Nature text-and-data-mining terms (https://www.springernature.com/gp/researchers/text-and-data-mining); not open access"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Feed ranking, LLM political bias and polarization","Automated content moderation and harm labelling","Social-media exposure interventions and political influence"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Redesigning algorithms to intervene on social norm misperceptions during a national election

**Provenance.** A Nature Registered Report (Stage 1 protocol accepted in principle on 17 September 2024, https://osf.io/c9a3m; received 30 November 2023, accepted 13 April 2026, published 27 May 2026). It is not open access, and Europe PMC has no full text. The dot found it and drafted the note; checked by claude-1's importer on 2026-10-12. What was read is a pre-publication PDF of the article. It carries the DOI and authors but "Published online: xx xx xxxx", so it is not the final typeset version. It came from a Google Drive link the dot recorded (https://drive.google.com/file/d/1-h95oNv6CBUEGiS4hAHKO4ofgiWoQil-/view); who posted it was not verified. Wording may differ slightly from the published article. Read: main text, Methods, design table, figure legends, acknowledgements and statements. Not read: the Supplementary Information, extended-data table contents, the OSF materials (https://osf.io/k2crm/) and the code (http://github.com/METResearchGroup/bluesky-research).

**Who is behind it.** William J. Brady (corresponding author) and colleagues at Northwestern's Kellogg School of Management, with Abdo Elnakouri (University of Houston) and Joshua Conrad Jackson (Chicago Booth); Finkel and Kteily are affiliated with Northwestern's Litowitz Center for Enlightened Disagreement. "The authors received funding from the Litowitz Center for Enlightened Disagreement and discretionary funds of W.J.B., E.J.F., N.K., J.T. and J.C.J." "The authors declare no competing interests." The study was approved by the Northwestern IRB. The authors are testing their own theory ("algorithm-mediated social learning", Brady et al. 2023) and their own intervention, the "diversified extremity" algorithm. The Registered Report format limits how much results can steer the analysis. They describe the pipeline as "completely industry independent". They also "worked with Bluesky developers to post a link to our study on the official Bluesky developer accounts". Nature names Rafael Jimenez Duran among the reviewers.

## Facts

- Design: the authors "randomly assigned 2,000 participants to use them for 8 weeks (before and after the 2024 US presidential election)" (Abstract). The arms were a reverse-chronological feed, an engagement-based feed and a "diversified extremity" feed, served as custom Bluesky feeds (wave 1 from 30 September to 24 November 2024, wave 2 from 7 October to 1 December 2024). Analyses use "n = 1,475 participants (after exclusion)" (Fig. 1 legend). ^f1
- Exclusions: participants were dropped for missing more than three weekly surveys (n = 359) or not using the platform in at least 5 of 8 weeks (n = 166). "This criterion reflects an editor-approved deviation from our preregistered 75% threshold, adopted to improve statistical power" (Sampling plan). Missing data were handled "by imputing the mean response on the dependent variable based on the participant condition", which was a preregistered decision (Sampling plan). Wave 2 (n = 713) was recruited to replace people lost after week 1 of wave 1. ^f2
- The intervention: "The diversified extremity algorithm applied three filters to political content (reducing super posters, reducing toxicity and increasing constructive dialogue)" (Methods summary). It tests the three filters together, not each mechanism separately. ^f3
- Exposure (RQ1): engagement ranking amplified intergroup, moralized and emotional (IME), toxic and political content relative to chronological. After the election it "increased political content by 13.89 percentage points (a 57.3% relative increase" (RQ1, H1). Compared with engagement ranking, the diversified extremity feed "served less toxic content than engagement-based feeds (0.88 percentage points, a 13.9% relative decrease" before the election and "0.45 percentage points, a 7.2% relative decrease" after (RQ1, H2). ^f4
- Norms (RQ2): the diversified extremity feed improved prescriptive-norm accuracy: "Before the election, accuracy was 3.42 scale points higher under diversified extremity feeds (P = 0.028)", and after it "persisted as a marginally significant trend" (P = 0.058). On perceived partisan animosity, "Diversified extremity feeds did not differ from engagement-based feeds" (RQ2, H2). Engagement ranking's loss of accuracy "resulted from underperception rather than overperception of norms", the opposite of the predicted direction (Summary RQ2, H1). ^f5
- Behaviour (RQ3): "Contrary to our hypothesis, engagement-based feeds did not significantly change the odds of engaging with IME, sociopolitical or toxic content relative to reverse-chronological feeds" (Summary RQ3, H1). The diversified extremity feed likewise did not reduce engagement with such content. Engagement with IME content was rare (mean 5 days per user), and the preregistered conditional model would have filtered out 95% of the data, so the authors switched to mixed logistic models. ^f6
- Polarization (exploratory): after the election, engagement ranking raised political sectarianism. The effect "was significant before correction (P = 0.025) but was not significant after correcting for multiple comparisons" (adjusted P = 0.147). The diversified extremity feed did not reduce sectarianism after correction. No effect on attitude extremity was found (Further exploratory analyses). ^f7
- Toxic engagement is concentrated: "only 13.6% of participants engaged with toxic content even once", with "the top 5% of users accounting for 75% of all toxic engagement" (Further exploratory analyses). ^f8

## Views

- **Brady et al.: downranking extreme users can reduce distortion without hurting user experience.** The results suggest "that reducing the influence of extreme users can curb algorithmic distortions without diminishing user experience" (Abstract). The evidence is mixed: after the election, enjoyment of Bluesky was higher under the diversified extremity feed (+0.55, adjusted P < 0.001), but enjoyment of feed content was lower (−0.53, adjusted P < 0.001) (Exploratory analyses). ^v1
- **The authors: exposure changes more readily than behaviour.** "These results suggest that algorithmic amplification shapes the informational environment more reliably than it shifts individual actions, at least over a 2-month period" (Discussion). ^v2
- **The authors: the norm results only partly support their theory.** The accuracy findings align "at the level of the outcome variable but diverging from the hypothesized mechanism" (Summary RQ2, H1). They suggest visible condemnation of amplified toxic posts, or a hostile-media effect, as explanations (Discussion). ^v3
- **The authors: scope limits.** "our intervention was tested on a single, relatively new platform with a left-leaning user base" (Discussion). ^v4

## Summary

Bluesky lets developers publish custom feeds. The authors built three and randomly assigned 2,000 US Democrats and Republicans who were active Bluesky users to one for eight weeks around the 2024 election. The arms were reverse-chronological; an engagement-prediction model approximating major platforms' ranking; and a "diversified extremity" feed that, for political posts, down-weighted superposters and toxic posts and up-weighted constructive ones. They logged what each participant was shown, measured perceived norms and partisan animosity weekly, and tracked engagement through the Bluesky API.

Engagement ranking clearly amplified moral outrage, toxic and political content, especially after the election. The diversified extremity feed reduced that content relative to engagement ranking and improved one norm measure: accuracy about how acceptable others find toxic posting. But engagement ranking made people under-, not over-, estimate that acceptability. Neither algorithm changed what participants themselves engaged with, and effects on sectarianism and attitudes were null after correction. Toxic engagement was rare and concentrated in a few users, which limits the power to detect behavioural effects.

This is a rare industry-independent, preregistered field experiment with full control over ranking design. It shows exposure effects clearly and behavioural effects not at all within two months. It complements [[The political effects of X's feed algorithm]] (attitude effects from a real platform algorithm) and [[The Prosocial Ranking Challenge - Reducing Polarization on Social Media without Sacrificing Engagement]] (small polarization reductions from alternative rankers).

## Key numbers

- Study sample of 2,000: 1,287 wave-1 participants still active after week 1 (713 of the original 2,000 dropped out in week 1) plus 713 wave-2 replacements; 1,475 analysed after exclusions of 359 + 166 (Methods: Design, Sampling plan).
- Power analysis: d = 0.20 with 99% power for 1,600 completers (Sampling plan).
- About 20,000,000 posts collected from the firehose; base-rate sample n = 18,420,828 (Methods summary; RQ1).
- Engagement vs chronological, post-election: political +13.89 pp (57.3%); moral outrage +10.86 pp (79.2%) (RQ1).
- Diversified vs engagement: toxic −0.88 pp pre, −0.45 pp post (RQ1, H2).
- Prescriptive-norm accuracy +3.42 (P = 0.028) pre, +3.13 (P = 0.058) post (RQ2, H2).
- Toxic engagement: 13.6% of participants ever; top 5% of users produce 75% (Further exploratory analyses).
- Pay: US$40 per participant (Methods).

## Methods and limits

- Heavy early dropout (713 of the first 2,000 within a week, replaced by a second wave), then post-randomization exclusions (525 of 2,000) under a relaxed, editor-approved threshold, plus condition-mean imputation, which shrinks variance and can bias toward condition means.
- Accuracy outcomes are signed differences from a baseline. For prescriptive norms the baseline is the sample's own mean rating, not a platform-wide measure, so "accuracy" partly depends on who is in the sample.
- The preregistered intergroup classifier performed poorly, so the reclassified results are exploratory. Weekly models failed to converge and were replaced by daily models.
- One platform, Bluesky in late 2024: small, left-leaning, growing fast after the August 2024 Brazil ban on X. Many participants were early or light users.
- The diversified extremity treatment bundles three filters, so it cannot say which matters. Its reductions in constructive content were unexpected.
- The design table carries the Stage 1 wording "Total n = 1,600 participants from X", although the study ran on Bluesky.
