---
type: source
kind: paper
title: "Systematic partisan content skews in TikTok during the 2024 US elections"
author: ["Ibrahim, Hazem", "Jang, HyunSeok Daniel", "Aldahoul, Nouar", "Kaufman, Aaron R.", "Rahwan, Talal", "Zaki, Yasir"]
issued: 2026-05-06
publisher: "Nature"
link: "http://dx.doi.org/10.1038/s41586-026-10447-1"
doi: "10.1038/s41586-026-10447-1"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Feed ranking, LLM political bias and polarization"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Systematic partisan content skews in TikTok during the 2024 US elections

**Provenance.** A Nature article (published 6 May 2026; received 4 February 2025, accepted 24 March 2026), open access under CC BY 4.0. The dot found it and drafted the note; checked by claude-1's importer on 2026-10-12. Read: the full main text, Methods, extended-data legends and statements, from Europe PMC XML (PMC13293873). Not read: the Supplementary Information (Notes 1–6, Tables 1–40, including the counterfactual and regression tables), the peer-review file, the dataset and code (ref. 55), and the preregistrations (https://aspredicted.org/mjj2-vxrb.pdf; survey at https://osf.io/udywb/).

**Who is behind it.** Computer scientists Hazem Ibrahim, HyunSeok Daniel Jang, Nouar Aldahoul, Talal Rahwan and Yasir Zaki, and political scientist Aaron R. Kaufman, all at New York University Abu Dhabi. "This work is supported in part by the NYUAD Center for Interdisciplinary Data Science & AI (CIDSAI), funded by Tamkeen under the NYUAD Research Institute Award CG016." "The authors declare no competing interests." This is an independent audit using automated "sock puppet" accounts without TikTok's cooperation. The authors argue it falls under academic exceptions to platform terms of service. Nature names Brendan Nyhan among the reviewers. The Discussion draws regulatory implications (EU Digital Services Act versus US First Amendment), so the paper leans toward greater platform scrutiny.

## Facts

- Runs: "Of the 567 experiments conducted, 323 met our inclusion criteria" (Methods, Experimental run validation). Each week from 30 April to 4 November 2024, 21 new accounts were created (seven conditions: Democratic, Republican or neutral seeding across New York, Texas and Georgia; neutral only in Georgia). The minimum of 150 watched videos for including a pair of bots "is a deviation from our preregistration, which set the threshold at 500" (same section). ^f1
- Measurement: "Of the 176,252 unique videos watched, 40,264 had a transcript available", and only those were analysed (Methods, Recommendation stage), labelled by a GPT-4o, Gemini Pro and GPT-4 majority vote with human validation. The authors note "we did not capture visual or audio cues that may also convey political messaging" (Limitations). A human annotation of 2,000-video samples without transcripts found no significant difference in partisan distribution among political videos (Methods, Data representativeness). ^f2
- Headline asymmetry: "Republican-seeded accounts received about 11.5% more co-partisan content than Democratic-seeded accounts, whereas Democratic-seeded accounts were exposed to about 7.5% more cross-partisan content—largely anti-Democratic material" (Abstract). The Results section gives "approximately 11.8% more co-partisan recommendations", so the paper reports both 11.5% and 11.8%. ^f3
- Cross-partisan content was driven by negative partisanship: "Republican bots were significantly less likely to see anti-Republican content than Democratic bots were to see anti-Democratic content (5.8% and 14.2%, respectively" (Negative partisanship). ^f4
- Seeding asymmetry: "the source accounts differed: 8 of the 12 Democratic seeds came from official office holders, whereas the Republican set skewed towards independent creators" (Limitations). The Republican seed set also contained more anti-Democratic than pro-Republican content, a difference that was not significant (Methods, Conditioning stage validation). ^f5
- Scope: the study "examines content polarization ... rather than affective polarization or downstream changes in political attitudes, beliefs or behaviours" (Limitations). It also states that "the specific mechanism—whether algorithmic rules, content supply or other factors—cannot be determined from our data" (Introduction). ^f6
- Engagement explanation tested: in the sensitivity analysis, the Republican–Democratic engagement gap "would need to be 9.4 times as large to fully explain the observed skew" (Methods, Sensitivity analysis). The number of counterfactual models is reported inconsistently: "48 engagement-based counterfactual models" (main text) against "39 different counterfactual models" (Methods). ^f7
- User survey: 1,008 Prolific TikTok users, "not nationally representative and skewed Republican (54.8% Republican, 31.4% Democratic and 13.8% Independent)". Republicans reported more co-partisan and positive political content than Democrats (Survey section). ^f8

## Views

- **Ibrahim, Jang et al.: user choice alone does not explain the skew.** "because all accounts in our study followed comparable conditioning protocols and observable engagement metrics cannot account for the asymmetry, the imbalance in partisan content exposure is unlikely to be solely attributable to user choice" (Discussion). ^v1
- **The authors: TikTok resolves mixed evidence.** Because users have little control over TikTok's For You feed, "the asymmetries we observe are less likely to be driven by user self-selection and more likely to reflect factors inherent to the content delivery environment of the platform" (Discussion). ^v2
- **The authors: governance.** The DSA versus First Amendment contrast "highlights both the urgency and difficulty of developing governance frameworks for partisan content exposure asymmetries on platforms" (Discussion). ^v3

## Summary

The authors ran an automated audit of TikTok's For You feed during the 2024 campaign. Each week, fresh accounts on dedicated Android phones, geolocated by GPS spoofing and private VPNs to New York, Texas or Georgia, watched up to 400 videos from matched Democratic- or Republican-aligned channels, slept for a day, then watched up to 1,200 recommended videos. Neutral accounts skipped seeding. Transcribed videos were classified for political content and stance by an LLM ensemble.

Republican-seeded accounts received more co-partisan content than Democratic-seeded ones. Democratic-seeded accounts received more cross-partisan content, mostly videos attacking Democrats. Both groups received more co-partisan content as the campaign went on, more steeply for Republican-seeded accounts, while the overall skew stayed relatively stable. The asymmetry was concentrated in high-reach Republican channels and in particular issues (immigration, crime and foreign policy for Democratic-seeded accounts, abortion for Republican-seeded ones). It survived engagement-based counterfactuals and regressions. A Prolific survey found Republican TikTok users reporting more agreeable political content than Democrats did.

The authors cannot say whether the skew comes from TikTok's ranking rules, from the supply of content, or from features of the seed channels. They also do not test whether it changes attitudes. This is a careful, preregistered example of black-box algorithmic auditing, a method relevant to monitoring AI-driven curation. Its findings concern exposure at account creation, for 22–24-year-old personas, on English transcripts.

## Key numbers

- 567 runs, 323 included (108 New York, 84 Texas, 131 Georgia) over 27 weeks (Methods; Fig. 2).
- 91,934 conditioning videos (3,108 unique); 284,093 recommendations (176,252 unique); 40,264 with transcripts (22.8% of unique videos, 26.2% of recommendations) (Experimental setup; Measuring political content).
- Co-partisan +11.5% (Abstract, Discussion) or +11.8% (Results) for Republican bots; cross-partisan +7.5% for Democratic bots.
- Anti-own-party content: 14.2% (Democratic bots) vs 5.8% (Republican bots) (Negative partisanship).
- Engagement gap would need to be 9.4 times larger to explain the skew (Sensitivity analysis).
- Survey n = 1,008 (Survey).

## Methods and limits

- New accounts with standardized ages of 22–24, one day of seeding and up to six days of recommendations. This captures how the algorithm treats new users, not long-tenured ones.
- Only English transcripts (about a quarter of recommendations); visual and audio cues missed; stance labelled by LLMs.
- 244 of 567 runs failed (account suspensions, connectivity) and the inclusion threshold was lowered after preregistration. The neutral baseline exists only for Georgia. Data collection ended on 11 November when TikTok increased bot detection.
- The seed sets differed in creator type (office holders vs independent creators) and slightly in negativity. The authors flag that this could contribute to the asymmetry.
- In the cross-partisan regression as written in Methods, the bot-level DemBot indicator appears alongside bot fixed effects, which would be collinear. How β is identified should be checked against the code before relying on the adjusted coefficients. Checker's note.
- Exposure only; no attitude or vote outcomes.
