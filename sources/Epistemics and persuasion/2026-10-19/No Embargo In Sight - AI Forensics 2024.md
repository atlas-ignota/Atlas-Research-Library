---
type: "source"
kind: "report"
title: "No Embargo In Sight: Meta lets Pro-Russia Propaganda Ads Flood the EU"
author: ["Bouchaud, Paul","Faddoul, Marc","Çetin, Raziye Buse"]
issued: "2024"
publisher: "AI Forensics"
link: "https://aiforensics.org/uploads/No_Embargo_in_Sight_AI_Forensics_Report_ad7ede416b.pdf"
accessed: "2026-10-19"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Influence-operation reach and AI adoption"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# No Embargo In Sight: Meta lets Pro-Russia Propaganda Ads Flood the EU

**Provenance.** Original AI Forensics report, found through EU DisinfoLab's Doppelganger reach hub and read in the publisher PDF. The cover credits and report credits identify the authors; the PDF establishes 2024, while the publisher's indexed work listing dates release to April 17. Related technical article: [hal-04541571](https://hal.science/hal-04541571), not independently read in this pass. Full text: No Embargo In Sight - AI Forensics 2024 - Full text.

**Who is behind it.** AI Forensics is an external algorithmic-accountability research organization. Paul Bouchaud led the research; Marc Faddoul and Raziye Buse Çetin coauthored the report. Named method reviewers and ad annotators are credited on p. 3. It advocates stronger platform moderation and regulatory enforcement, which should be separated from its observed ad-repository data. It credits Meta's relatively comprehensive repository; no report-specific funding statement was identified.

## Facts

- The headline reach is an additive per-ad metric: the authors identify 3,826 pro-Russian ads and report "more than 38 million accounts" in France and Germany since August 2023 (p. 13). Crucially, footnote 28 defines it as "Sum of the reach of each ads, some accounts may have seens ads multiple time" (p. 13; original spelling). As of March 2024; original external analysis of Meta Ad Library data, not 38 million deduplicated people, voters or authentic accounts. ^f1
- For August 17, 2023–March 31, 2024, the authors report mean daily reach of 138,590 accounts in France and 37,326 in Germany: "138 590 accounts in France and 37 326 accounts in Germany" (p. 14). Original ad-repository analysis as of March 31; the per-ad aggregation caveat in f1 remains relevant. No breakdown between authentic and inauthentic viewers is supplied. ^f2
- The broad political-ad method uses "30 millions ads" launched in January–February 2024 in 16 countries (p. 6); the campaign reach series extends through March 31 (p. 14). Original methods, April 2024 edition. These are different analysis windows and populations, not one uniform sample. ^f3
- The report explicitly distinguishes scam activity from political propaganda: "128 millions accounts in 10 EU countries" concerns financial scams in January–February 2024 (p. 1), not the Doppelganger political-ad reach numerator. Original external analysis; no campaignwide unique-audience or causal persuasion estimate. ^f4

## Views

- AI Forensics argues the operation persisted despite prior disclosures and recommends durable neutralization and European Commission action (pp. 21–22). Its claim of scale five to ten times earlier reports compares detection coverage; it is not an experimental estimate of AI's effect on audience reach. No numerical Breakout Scale category is assigned. ^v1

## Summary

The report supplies an important external measurement of paid distribution, which observes a different route to audiences from unpromoted bot posts. Researchers used Meta's expanded EU ad repository, a multilingual text classifier, manual labels and links between semantically similar ads to identify coordinated campaigns. They connected a pro-Russian cluster to previously exposed Doppelganger activity through its content and operational similarities. Their estimated cumulative reach exceeds 38 million across 3,826 ads. The accompanying footnote makes this a sum of individual ads' reach, allowing repeat exposure of the same account; it should never be restated as that many distinct people.

The report associates bursts of advertising with geopolitical events, but those temporal descriptions do not establish effects on beliefs or voting. Nor does it identify what share of reached accounts were real people, or what share of these particular ads used generative AI. It is evidence about a distribution channel used by an AI-assisted operation, not an AI-versus-human reach comparison. Its broad classifier audit and narrower pro-Russian ad series use different periods. The separate 128-million scam statistic must remain outside the political-campaign numerator.

## Key numbers

- 3,826 pro-Russian ads; over 38 million summed per-ad account reach, France/Germany, August 2023–March 2024 (f1).
- Mean daily reported reach: France 138,590; Germany 37,326, August 17–March 31 (f2).

## Methods and limits

External analysis of platform-provided ad metadata, not an independent audience panel. Semantic linkage and manual attribution can miss or misgroup assets. No deduplicated campaign audience, measured authentic-viewer fraction, organic-engagement comparison, belief/vote endpoint or quantified incremental AI effect. Graphs were read with the prose; no unverified figure values were inferred.
