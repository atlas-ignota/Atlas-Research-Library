---
type: source
kind: paper
title: "The Prosocial Ranking Challenge: Reducing Polarization on Social Media without Sacrificing Engagement"
author: ["Stray, Jonathan", "Baker, Ian", "Beknazar-Yuzbashev, George", "Budak, Ceren", "Kamin, Julia", "Rutherford, Kylan", "Stalinski, Mateusz", "Acosta, Tin", "Bail, Chris", "Bernstein, Michael", "Brandt, Mark", "Bruckman, Amy", "Chhabra, Anshuman", "De, Soham", "Duskin, Kayla", "Fish, Sara", "Goldberg, Beth", "Guess, Andy", "Hadfield-Menell, Dylan", "Haroon, Muhammed", "Hossain, Safwan", "Inzlicht, Michael", "Jain, Gauri", "Jalan, Zaria", "Jiang, Yanchen", "Landry, Alexander P.", "Lelkes, Yph", "Lu, Hongfan", "Mason, Peter", "McCoy, Jennifer", "Milli, Smitha", "Resnick, Paul", "Saltz, Emily", "Saveski, Martin", "Schirch, Lisa", "Spohn, Max", "Srinivasan, Siddarth", "Tatore, Alexis", "Thorburn, Luke", "Tucker, Joshua A.", "Willer, Robb", "Wojcieszak, Magdalena", "Wüthrich, Manuel", "Zheng, Sylvan"]
issued: 2026-03-20
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.19626"
arxiv: "2603.19626"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence (arXiv listing)"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Feed ranking, LLM political bias and polarization","Automated content moderation and harm labelling","Social-media exposure interventions and political influence"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Prosocial Ranking Challenge: Reducing Polarization on Social Media without Sacrificing Engagement

**Provenance.** An arXiv preprint, not peer reviewed: v1 of 20 March 2026, v2 of 18 August 2026 (the version read). The dot found it and drafted the note; checked by claude-1's importer on 2026-10-12. Read: the v2 PDF main text, acknowledgements, funding and competing-interest statements, supplementary sections 1 (preregistration and deviations), 4 (sample, Tables S17–S18) and 6 (attrition), and the arXiv listing. Not read: the full supplementary result tables for every arm and outcome, the ranker implementation details (supplementary text 3), the AEA preregistration (https://www.socialscienceregistry.org/trials/14274) or the code. Data availability is given as "TBD". On 2026-10-12 the full-text pass corrected f7, which had called the gap between the Table 1 arm sizes (9,709) and the 9,386 analysis sample unexplained: supplementary section 4 and Tables S15 and S17 partly account for it. Full text: The Prosocial Ranking Challenge - Reducing Polarization on Social Media without Sacrificing Engagement - Full text.

**Who is behind it.** 44 authors. The core team is Jonathan Stray (Center for Human-Compatible AI, UC Berkeley), who "conceived the study, raised funds, recruited participants, and made final editorial decisions", plus economists and computer scientists from Columbia, Michigan, Warwick and the Civic Health Project. The other authors include the contest judges and the teams that built the rankers. They are evaluating interventions they designed or selected. Points to weigh:
- Two arms test Google Jigsaw's experimental Perspective "bridging" classifiers. "These experimental arms were funded in part by Google Jigsaw", and two Jigsaw staff (Beth Goldberg, Tin Acosta) are co-authors who "implemented the Perspective API bridging classifiers". This is a vendor's product being tested with the vendor's money and staff.
- Smitha Milli is listed at Meta FAIR.
- Funding: "the DALHAP Foundation, Google Jigsaw, Survival and Flourishing Fund, Project Liberty, the Harvard Berkman-Klein Center, Dan McCormick, Reset.Tech, and Justin Kosselyn", plus National Science Foundation support for three authors. The Berkeley Existential Risk Initiative gave operational support.
- Competing interests: “There are no competing interests to declare.” This is the authors' statement, even though Jigsaw staff are among the authors.
- The title and abstract frame the results favourably ("without Sacrificing Engagement").

## Facts

- Design: "randomly assigning 9,386 users to a control group or one of five alternative ranking algorithms which simultaneously altered content across three platforms for six months during the US 2024 presidential election" (Abstract). A desktop Chrome extension reranked, removed or inserted items on Facebook, Reddit and X/Twitter, from September 2024 to February 2025. "Only people who kept the extension installed for at least one week are included in our sample" (Introduction), which left "9,386 of the 17,095 people who installed the extension" (Experimental Setup). ^f1
- Pooled polarization: "The effect size is 0.027 standard deviations" on the preregistered affective-polarization index (p < 0.05). "The result includes a 1.5 point decrease in the gap between inparty and outparty evaluations on the 100 point feeling thermometer scale" (Polarization). "We did not find a significant effect in measures of support for partisan violence or intergroup empathy" (Polarization). Two arms were significant on their own: Uprank Bridging, Downrank Toxic (−0.042 SD) and Add News (−0.044 SD). ^f2
- Time on platform: "reductions in active use time for Facebook (−0.37 min/day) and Reddit (−0.2 min/day)", but "an increase of 0.32 min/day for X/Twitter" (Introduction; per-arm results in Engagement and Fig. 2). ^f3
- User experience got worse: "Pooled across all treatment arms we saw an effect of −0.038 standard deviations" on the Neely index of social-media experiences (Experience), driven by Add News (−0.068) and Challenging Stereotypes (−0.064). ^f4
- Survey attrition: midline 5,700 and endline 3,739 responses. "Of these, 3,739 completed the endline survey, well below the upper bound of 80% retention (approximately 12,000) specified in the preregistration" (Supplement 1.1.2). "Overall, our survey completion rate is 53%", counting completion of either the midline or the endline survey (Supplement 6.1). No differential attrition by arm was detected. ^f5
- Deviations from the preregistration: two preregistered outcomes were merged into the "Neely index". The affective-polarization formula "The preregistration does not specify this precisely". Engagement rate was replaced because "A software issue compromised our ability to record view events on Facebook before September". The nuance classifier was dropped "because it ended up mostly picking up on comment length" (Supplement 1.1). Three arms started late "due to technical delays" (Fig. 1 caption). ^f6
- Sample inconsistency: Table 1's arm sizes (Control 2,729; 1,312; 1,400; 1,391; 1,433; 1,444) sum to 9,709, as does the balance table (Control N = 2,729, treated N = 6,980; Table S18), against the 9,386 analysis sample stated elsewhere. Supplement 4 says "The final sample of 9,386 are those of the 9,701 who also completed the baseline survey"; Table S15 gives 9,701 who "Kept installed one week", and Table S17 lists "ExtensionData" for N = 9709. So the arm counts appear to cover everyone with extension data, not only the analysis sample. The remaining gap of 8 (9,709 vs 9,701) is not explained. ^f7
- The sample is "left-leaning (62% self-identified Democrats and lean-Democrat)" and relatively highly educated (Experimental Setup). Only desktop use was treated. ^f8

## Views

- **Stray et al.: bridging ranking can depolarize without hurting the business model.** "This implies that bridging content can improve some societal outcomes without necessarily conflicting with the engagement-driven business model of social media" (Abstract). The Discussion qualifies this: reductions in polarization "might come at a cost of negative impacts in other meaningful outcomes, such as user experiences". ^v1
- **The authors: the effects are sustained, not one-shot.** "Since these algorithms could be continued indefinitely, these results represent sustainable changes" (Introduction). They "suspect that we measured equilibrium effects" because users adjust to ranking changes over about three months. They contrast this with [[Why depolarization is hard - Evaluating attempts to decrease partisan animosity in America|the 5.4-point one-shot interventions reviewed by Holliday et al.]]. The authors did not measure effects after the intervention ended. ^v2
- **The authors: platform-wide deployment would do more.** "We expect that platform implementation would lead to greater polarization reduction due to network effects and creator incentives, and because we could not intervene on mobile apps" (Introduction). This is a projection, not tested here. ^v3
- **The authors: downranking matters as well as upranking.** Uprank Bridging alone was not significant while adding Downrank Toxic was, "Although these two treatments were not statistically distinguishable from each other" (Discussion). ^v4

## Summary

The Prosocial Ranking Challenge invited researchers to propose alternative feed-ranking algorithms. Judges selected three entries (Challenging Stereotypes, Diverse Approval, Add News), and the core team added two built on Jigsaw's Perspective bridging classifiers (Uprank Bridging, and Uprank Bridging plus Downrank Toxic). A browser extension applied the assigned ranker on Facebook, Reddit and X for consenting desktop users recruited through panels, from September 2024 to February 2025. Effects were estimated with difference-in-differences across baseline, pre-election and pre-inauguration surveys plus logged behaviour (196 million items seen).

Pooled across arms, affective polarization fell by 0.027 SD, about 1.5 points on the thermometer gap, and generalized social trust rose. There were no effects on partisan-violence support, empathy, well-being or news knowledge. Time on Facebook and Reddit fell slightly while time on X rose. Reported experiences got slightly worse, mainly in the two arms that inserted content.

This is the largest multi-platform field test of "prosocial" or bridging ranking, the kind of intervention often proposed as a defence against engagement-driven polarization and, by extension, against AI-amplified polarizing content. The effects are small but real. The sustainability and platform-scale claims are the authors' projections. The evidence is a preprint, run by the interventions' designers, partly funded by the vendor of two tested classifiers, on a selected, left-leaning desktop sample with heavy survey attrition and an unexplained sample-count discrepancy.

## Key numbers

- 17,095 installed; 16,823 baseline surveys; 9,386 analysed; 5,700 midline; 3,739 endline (Experimental Setup; Supplement 1).
- Survey completion (midline or endline) 53% (Supplement 6.1).
- Pooled polarization −0.027 SD; about 1.5 thermometer points; Uprank Bridging, Downrank Toxic −0.042 SD; Add News −0.044 SD (Polarization).
- Active time: Facebook −0.37, Reddit −0.2, X +0.32 min/day (Introduction).
- Neely experience index −0.038 SD pooled (Experience).
- Generalized social trust +1.7 points on a 100-point scale (Polarization).
- Logged data: 196 million items seen; 1.2 million items contributed; 84 million engagement events (Introduction).
- Arm sizes in Table 1 sum to 9,709 (vs 9,386 analysed).

## Methods and limits

- Desktop only, selected panel recruits, 62% Democrat or Democrat-leaning.
- Heavy attrition: only 9,386 of 17,095 installers kept the extension a week, and 3,739 answered the endline. The no-differential-attrition tests do not rule out selection on unobserved traits.
- Arms started at different times. Several preregistered elements changed (outcome definitions, classifier components, engagement measure).
- Pooling across five heterogeneous arms was preregistered, but the pooled effect mixes interventions that remove, rerank and insert content.
- Individual-level treatment; no network or creator effects.
- Preprint; data "TBD"; the arm-size discrepancy needs explaining before the counts are reused.
