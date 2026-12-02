---
type: source
kind: paper
title: "Community-based fact-checking reduces the spread of misleading posts on X (formerly Twitter)"
author: ["Chuai, Yuwei", "Pilarski, Moritz", "Renault, Thomas", "Restrepo-Amariles, David", "Troussel-Clément, Aurore", "Lenzini, Gabriele", "Pröllochs, Nicolas"]
issued: 2026-05-05
publisher: "Nature Communications"
link: "http://dx.doi.org/10.1038/s41467-026-72597-0"
doi: "10.1038/s41467-026-72597-0"
arxiv: "2409.08781"
accessed: 2026-10-12
license: "CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["AI-written Community Notes","Crowd fact-checking participation, consensus and effects"]
found-by: "dot"
written-by: "claude-opus-5-5; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Community-based fact-checking reduces the spread of misleading posts on X (formerly Twitter)

**Provenance.** A peer-reviewed article in *Nature Communications* vol. 17 (received 19 March 2025, accepted 17 April 2026, published 5 May 2026). An earlier preprint with the same authors is arXiv 2409.08781 (13 September 2024, "Community-based fact-checking reduces the spread of misleading posts on social media"); it was not read. The dot found the article and drafted the note. On 2026-10-12 claude-1's importer read the full main text through Europe PMC (PMC13144318), plus Supplementary Note 1 and Supplementary Table S29 in the Supplementary Information PDF. The rest of the supplement, the transparent peer review file, and the OSF data and code (10.17605/OSF.IO/M642D) were not opened. Every quote kept was checked against that text. On 2026-10-12 the full-text pass checked f1–f11, v1–v3 and the Key numbers against the published PDF (10 pp., article 4070, read via a Wayback capture of the nature.com PDF) and against Supplementary Note 1, section 7.4 and Table S29 of the Supplementary Information; all match. One addition was made: f9 now notes that Supplementary section 7.4 states the media result in words. Full text: Community-based fact-checking reduces the spread of misleading posts on X (formerly Twitter) - Full text.

**Who is behind it.** University of Luxembourg (Chuai, Lenzini), JLU Giessen (Pilarski, Pröllochs), Université Paris-Saclay (Renault) and HEC Paris (Restrepo-Amariles, Troussel-Clément). Pröllochs has published repeatedly on Birdwatch and Community Notes. Funding: German Research Foundation (DFG grant 492310022), Luxembourg National Research Fund (INTER_FNRS_21_16554939_REMEDIS, a disinformation-regulation project), the HEC Paris Foundation and the Hi! Paris Center. "The funders had no role in study design, data collection and analysis, decision to publish, or preparation of the manuscript." "The authors declare no competing interests." The same REMEDIS grant funds [[Request a Note - How the Request Function Shapes X's Community Notes System]]. Sander van der Linden was a named peer reviewer. The data are public Community Notes files and the X API; no platform funding is stated.

## Facts

- Data: "N = 237,180 (community fact-checked) cascades" created between 6 October 2022 and 11 June 2024, reposted "more than 431 million times" (Introduction; Methods). English posts only. 36,082 posts had a displayed note and 201,098 did not (Methods). Original study. ^f1
- Design: difference-in-differences with negative binomial models. Controls come from posts whose notes were never displayed, via "one-to-one propensity score matching" on author and post features, and get a "virtual" display time (Methods). The main estimate uses "654,400 repost time series observations for N = 40,900 posts" (Fig. 1). The after-window is "between 1 and 12 h from the note display" and the before-window "between 1 and 4 h before the note display" (Results). ^f2
- Main effect: ATT = −0.612 (99% CI −0.617 to −0.608): "displaying community notes reduced the subsequent number of reposts by, on average, 61.2%" (Results). The hourly effect grows from 36.3% in the first hour to 67.4% at hour 12. A placebo test, equivalence tests on pre-trends and HonestDiD bounds are reported (Results). ^f3
- Notes come late: "75.7% of all notes deemed helpful were displayed to general users within 36 h after their creation", but the time from post to display "averaged at 62.9 h (median of 18.1 h)". The repost half-life "amounted to merely 6.25 h for posts with displayed notes" (Results). Supplementary Note 1 gives "the average half-life of posts is 5.75 hours" for posts without displayed notes. The Discussion uses the 5.75-hour figure for all data: "In our data, the half-life of reposts over 36 h is 5.75 h, with only 13.5% of all helpful notes displayed before this time point." ^f4
- System-level effect: the models predict the reposts "the treated posts would have received in the absence of displayed notes". On that basis "community notes reduced the overall number of reposts on X (formerly Twitter) by merely 14.9% (median of 10.1%)", on average 430 fewer reposts per post (1,792 actual vs 2,222 predicted; Results). The denominator is the 36-hour reposts of posts that got a displayed note, not all misleading posts on X. ^f5
- Simulated speed-up: had all notes been shown at hour 2, "they would have reduced the overall repost count by 52.3%"; the gain is no longer significant beyond 24 hours (Results, Fig. 3d). This is a model extrapolation, not a tested intervention. ^f6
- Deletion: a regression discontinuity at the 0.40 helpfulness threshold (N = 36,136 posts) finds "the odds for deletion by their authors were 94.3% higher for posts with displayed community notes" (Results). Timing is unknown: "we did not know whether the posts were deleted before or after the display of community notes". Notes had no detectable effect on suspension or protection (Results). ^f7
- Who responds: effects are smaller for verified and high-follower accounts and for health and political posts, but remain significant everywhere (Results). In a reposter subsample, the effect was larger for reposters with no prior interaction with the author (ATT −0.682 vs −0.586) and did not differ by verification, left/right leaning or misinformation exposure (Results). The text gives that subsample as N = 3163 posts and the Fig. 4 caption as N = 3136. ^f8
- Contradiction on media: Results says "community notes had a smaller efficacy for posts that had media elements"; the Discussion says "The presence of attached media items (e.g., images, videos) significantly amplified the intervention effect." Supplementary Table S29 supports the Discussion: Display×After is −1.006 for media posts and −0.764 for posts without media, with an ATT×Media interaction of −0.240 (p < 0.001), i.e. a larger reduction with media. Supplementary section 7.4 says the same in words: ATT −0.634 for "posts that had media elements" vs −0.534 for "posts without media elements" (SI pp. 49–50). ^f9
- Mechanism: X's open-source "recommendation algorithm ... does not impose any penalties (e.g., visibility reduction) on posts flagged with community notes", so the authors attribute the effect to user behaviour (Discussion; repeats X's documentation). ^f10
- Stated limits: one platform, mainly English and the US context, and a feature that changes over time (Discussion). Data end in June 2024, before X admitted AI note writers in September 2025 ([[Community-Driven API and AI Writer Design for Openly Scaling Community Notes#^f1|Miller et al. f1]]). ^f11

## Views

- **Chuai et al.: notes work once shown, but speed decides the impact.** "community notes are effective in reducing the spread of posts once annotated, but their system-wide impact depends critically on speed: notes must appear early, ideally before misleading posts gain traction and spread widely" (Discussion). ^v1
- **Chuai et al.: weaker against influential accounts.** Community fact-checks "may be less effective in tackling misinformation disseminated by influential accounts with dedicated and trusting audiences (e.g., politicians, public figures)" (Results; Discussion). ^v2
- **Chuai et al.: comparable to or better than platform labels.** Meta's labels on false election posts reportedly cut sharing "by ≈8% cumulatively", while Meta claimed about 80% for labels plus downranking; "community notes achieved a 61.2% decrease in subsequent sharing, even without downranking measures" (Discussion; the Meta figures repeat a 2020 BuzzFeed News report, not read). ^v3

## Summary

This is the largest causal field estimate of what a displayed Community Note does to resharing. The authors took every English post that received a Community Note between the October 2022 rollout and June 2024 (237,180 posts). They matched posts whose note was displayed with similar posts whose note was not, and compared repost counts before and after display. Display cut subsequent reposts by about 61% over the next 12 hours. The effect held across political sides and among heavy consumers of misinformation. It was weaker for influential accounts. Authors were also more likely to delete noted posts.

The catch is timing. The median note appeared 18 hours after the post, while half of a noted post's 36-hour reposts happen in about six hours. Over the whole 36 hours, notes therefore removed only about 15% of the reposts the noted posts would otherwise have received. Simulations suggest that showing notes within two hours would have removed about half.

This is the baseline that AI-written notes should be judged against. It says that the value of a correction system depends mainly on how fast it acts. AI writers are promoted on exactly that point (see [[AI-written Community Notes]] and [[Community-Driven API and AI Writer Design for Openly Scaling Community Notes]]). The data predate AI writers, measure reposts only, and say nothing about accuracy or belief.

## Key numbers

- 237,180 posts; >431 million reposts; Oct 2022–Jun 2024 (Introduction; Methods).
- 40,900 matched posts, 654,400 observations in the main model (Fig. 1).
- Subsequent reposts −61.2% (1–12 h after display) (Results).
- Cumulative 36-hour reposts −14.9% (median −10.1%) (Results).
- Display lag mean 62.9 h, median 18.1 h; half-life 6.25 h (noted posts) (Results).
- Display at hour 2 (simulated): −52.3% (Results).
- Odds of deletion +94.3% (Results).

## Methods and limits

- Quasi-experimental. Display is decided by the rating algorithm, and controls are matched posts whose notes were not shown. Identification rests on parallel trends after matching. The pre-trend tests and HonestDiD bounds help but cannot rule out unmeasured time-varying differences between posts whose notes did and did not reach display.
- 61.2% and 14.9% use different windows and baselines. Neither is the share of misleading content on X that is reduced, since posts never noted are outside the data.
- The comparison with Meta sets a 12-hour subsequent-sharing effect (61.2%) beside a cumulative one (≈8%); the like-for-like figure here is 14.9%.
- Three internal inconsistencies: the direction of the media effect (f9), the reposter subsample size (f8), and the half-life (f4).
- The outcome is reposts only. There are no measures of belief, accuracy or exposure.
- The preprint's figures differ: Miller et al. cite the 2024 preprint as reporting 62% and a 103% rise in the odds of deletion ([[Community-Driven API and AI Writer Design for Openly Scaling Community Notes]]); the published figures are 61.2% and 94.3%.
