---
type: source
kind: paper
title: "Engagement, user satisfaction, and the amplification of divisive content on social media"
author: ["Milli, Smitha", "Carroll, Micah", "Wang, Yike", "Pandey, Sashrika", "Zhao, Sebastian", "Dragan, Anca D"]
issued: 2025-02-27
publisher: "PNAS Nexus"
link: "http://dx.doi.org/10.1093/pnasnexus/pgaf062"
doi: "10.1093/pnasnexus/pgaf062"
arxiv: "2305.16941"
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

# Engagement, user satisfaction, and the amplification of divisive content on social media

**Provenance.** A PNAS Nexus research article (vol. 4, issue 3; Crossref issued date 27 February 2025; the Europe PMC record gives publication on 5 March 2025; received 24 April 2024, accepted 22 January 2025), open access under CC BY 4.0. Earlier versions are on arXiv as 2305.16941 (v1 26 May 2023 to v6 7 December 2024). The dot drafted from arXiv v6; this note cites the journal version. The dot found it and drafted the note; checked by claude-1's importer on 2026-10-12. Read: the full journal main text and statements (Europe PMC, PMC11894805), and supplementary sections S1.1–S1.2 (procedure, exclusions, deviations) in the arXiv v6 appendix. Not read: the rest of the supplement, the preregistration (https://osf.io/upw9a) and the code (http://github.com/smilli/twitter).

**Who is behind it.** Computer scientists Smitha Milli (Cornell Tech), Micah Carroll, Sashrika Pandey, Sebastian Zhao and Anca Dragan (UC Berkeley EECS) and Yike Wang (University of Washington). "This study was financially supported by the UC Berkeley Center for Human-Compatible AI"; Carroll also had an NSF Graduate Research Fellowship. "The authors declare no competing interests." The study was approved by the UC Berkeley IRB, and the editor was Jay Van Bavel. The authors favour putting more weight on stated preferences in ranking. Milli has earlier work on measuring value beyond engagement, and is listed at Meta FAIR in the later [[The Prosocial Ranking Challenge - Reducing Polarization on Social Media without Sacrificing Engagement]].

## Facts

- Sample: "Our final data set consisted of 1730 responses from 806 unique participants" (arXiv v6 appendix S1.1, Data exclusions), collected over two weeks in February 2023 on CloudResearch Connect. For each participant, the top 10 tweets of the engagement-ranked timeline and of the reverse-chronological timeline were collected at the same moment. The tweets were shown in random, interleaved order for rating (Results). This compares rankings at one point in time; it does not assign people to feeds over time. ^f1
- Amplification: relative to reverse-chronological, the engagement algorithm "amplified tweets that exhibited greater partisanship" (+0.24 SD) and more out-group animosity (+0.24 SD). Its tweets made users feel worse about their out-group (−0.17 SD) and better about their in-group (+0.08 SD) (Results, Political outcomes). Among political tweets, anger expressed by authors rose 0.75 SD (Amplified emotionality). ^f2
- Stated preference: overall, "tweets shown by the engagement-based algorithm are rated slightly higher" (+0.06 SD, P = 0.022). But "the political tweets recommended by the engagement-based algorithm led to significantly lower user value than the political tweets in the reverse-chronological timeline" (−0.18 SD, P = 0.005) (Results, User’s stated preference). ^f3
- The exploratory stated-preference timeline re-ranked "the approximately twenty unique tweets that each user was surveyed about" (Results, Ranking by stated preferences). Its lower partisanship and animosity are "due almost entirely to reducing the number of tweets from the reader’s out-group, and by reducing animosity directed toward the reader’s in-group" (same section). ^f4
- Limits stated by the authors: "it is unclear whether ranking algorithms have lasting effects on users’ attitudes and affective polarization" (Discussion). The sample was younger and more Democratic than Twitter users in ANES 2020: "53% of our study were aged 18–34 years old, compared to 33% in the ANES study" and "56% Democrat in our study vs. 43% in the ANES study" (Limitations). ^f5
- Deviation: data collection stopped at the budget limit, "at around 1700 pairs of timelines" rather than the target of 2,000 (arXiv v6 appendix S1.2). ^f6

## Views

- **Milli, Carroll et al.: engagement ranking serves revealed but not stated preferences on politics.** "the engagement-based algorithm seems to be catering to users’ revealed preferences (in terms of engagement and usage patterns) but not to their stated preferences" for political content in particular (Discussion). They link this to internal Twitter A/B tests showing that engagement ranking increases time on platform. ^v1
- **The authors: more stated-preference signal, with caution.** "our findings suggest that greater integration of stated preferences into social media ranking algorithms could promote better online discourse, though potential trade-offs also warrant further investigation" (Abstract). They warn that "ranking by stated preferences could heighten users’ exposure to content that reinforces their preexisting beliefs" (Discussion). ^v2
- **The authors: support for the social-learning-bias theory.** The study "provides evidence for the theory of Brady et al." that ranking algorithms exploit biases towards moralized, emotional content (Discussion). For a field test of that theory, see [[Redesigning algorithms to intervene on social norm misperceptions during a national election]]. ^v3

## Summary

The study asks whether engagement-optimized ranking selects content that users would not choose on reflection. In February 2023 the authors used a Chrome extension to capture each participant's top ten "For You" tweets, and the Twitter API to capture the top ten reverse-chronological tweets from accounts the participant follows, at the same moment. Participants then rated each tweet, in random order, on partisanship, out-group animosity, the author's emotions, their own emotions, how they felt about their in- and out-groups, and whether they wanted to see tweets like it. Twenty-six preregistered outcomes were tested; GPT-4 labels were used as a robustness check.

The engagement algorithm amplified angry, partisan, out-group-hostile content beyond what users' follow choices alone produced, and made users feel worse about the other side. Users slightly preferred the algorithm's tweets overall but disliked its political tweets. An exploratory "stated preference" timeline, built by re-ranking the same ~20 tweets by users' own ratings, reduced anger and hostility. It did so mainly by dropping out-group content, which raises an echo-chamber risk the authors acknowledge.

This is one of the few audits that separates algorithmic selection from users' own follow choices and compares engagement with stated preference. That matters for proposals to align AI-driven ranking with reflective preferences. It measures reactions to single tweets at one point in time, not lasting attitude change.

## Key numbers

- 806 participants, 1,730 responses; summed across the four waves, 2,504 consents, 2,065 data collections and 2,026 completed surveys (arXiv v6 appendix S1.1, Tables 1–2).
- Partisanship +0.24 SD; out-group animosity +0.24 SD; out-group feeling −0.17 SD; in-group feeling +0.08 SD (Results).
- Anger in political tweets: authors' +0.75 SD, readers' +0.37 SD (Results).
- Stated preference: all tweets +0.06 SD (P = 0.022); political tweets −0.18 SD (P = 0.005) (Results).
- 26 outcomes tested (Results).

## Methods and limits

- One snapshot per wave of the top ten tweets per timeline. No sustained exposure and no attitude measure beyond immediate reactions to each tweet.
- Reader-judged labels depend on the reader's own views. GPT-4 labels are a cross-check that sees text only.
- A convenience sample from a crowd-working platform, younger and more Democratic than Twitter users; it ran before the X rebrand and later algorithm changes.
- The stated-preference timeline could choose only from about 20 tweets, about half of them selected for engagement.
- The paper says that because all significant results survive an FDR of 0.01, "Thus, in expectation, none of our discoveries are false discoveries" (Results). Controlling the false discovery rate at 1% bounds the expected share of false discoveries; it does not make the expected number zero. Checker's note, not the authors' view.
