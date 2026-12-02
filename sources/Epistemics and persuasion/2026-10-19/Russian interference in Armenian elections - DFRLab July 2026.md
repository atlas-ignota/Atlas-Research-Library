---
type: "source"
kind: "report"
title: "Uncovering the digital infrastructure behind Russian interference in Armenian elections"
author: ["Sjöstedt, Andreas","Gigitashvili, Givi","Grigoryan, Ani","Aleksejeva, Nika"]
issued: "2026-07-29"
publisher: "Digital Forensic Research Lab, Atlantic Council"
link: "https://dfrlab.org/2026/07/29/uncovering-the-digital-infrastructure-behind-russian-interference-in-armenian-elections/"
accessed: "2026-10-19"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Influence-operation reach and AI adoption"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Uncovering the digital infrastructure behind Russian interference in Armenian elections

**Provenance.** Original joint DFRLab, CivilNet and Erebus investigation, found through Storm-1516 reach searches. Read the complete article, with particular attention to On X and its measurement/technical-method caveats. Metadata from the displayed date and byline.

**Who is behind it.** DFRLab researchers Givi Gigitashvili and Nika Aleksejeva collaborated with CivilNet journalist Ani Grigoryan and Erebus analyst/developer Andreas Sjöstedt. The investigation uses Meltwater and the Erebus forensic toolkit, which is also described and promoted. It relies on earlier attribution work by VIGINUM, ISD and Clemson; technical infrastructure similarity alone is expressly not treated as proof of a named operator. No article-specific funding statement was identified.

## Facts

- The original X collection contains "over 1,650 original posts across forty-five campaigns" targeting Armenia between June 2025 and June 2026 (On X). Original joint investigation, reported July 29, 2026. Posts and campaigns are production/distribution inventory, not people reached. ^f1
- A selected 15-campaign subset generated "over 149.5 million views and 175,781 interactions across 475 posts" (On X). Original analysis using X/Meltwater, with Claude among the listed tools. This subset must not be substituted for all 45 campaigns; displayed cumulative views are not deduplicated or authenticity-adjusted audience counts. ^f2
- Narrative totals differ: the territory-handover story had 24.13 million views, the 250,000-refugees story 15.86 million and the Jesus-statue-ban story 14.93 million. The source states "The territory handover campaign recorded the highest views at 24.13 million" (On X). Original subset analysis as of June 2026; multiple post counters can overlap in viewers. ^f3
- Geographic/language data describe post authors and texts, not viewers: "over 52 percent of all posts came from accounts with no identifiable country" and "English posts accounted for 91 percent of the total posts" in the 15-campaign sample (On X). Original Meltwater-derived analysis, July 2026 report; no resulting Armenian-voter exposure denominator is supplied. ^f4

## Views

- DFRLab assesses with moderate confidence that some amplifiers may be paid; an alleged payment screenshot remains unconfirmed (On X). High-volume retweet behavior and overlaps with a commercial-amplifier network support suspicion, not a numerical bot or paid-view fraction. ^v1
- Authors infer that the campaign primarily shaped external perceptions because Armenian-language content occurred in only two sampled campaigns (On X). This is a targeting inference, not evidence of measured belief or vote effects. No numerical Breakout Scale rating is provided. ^v2

## Summary

This investigation adds a later, comparatively large displayed-view dataset for Storm-1516 activity around Armenia. Researchers collected more than 1,650 original X posts across 45 campaigns over a year. To examine verified-account amplification they selected 15 campaigns, whose 475 posts had more than 149.5 million cumulative views and 175,781 interactions. The article distinguishes total views from interactions and notes that different narratives show very different engagement rates. A high view count does not establish endorsement or persuasiveness.

The report also traces amplification accounts and associated websites. It identifies suspicious posting patterns and possible commercial distribution but does not quantify the authentic portion of audience counters. Location estimates concern accounts posting messages; over half lacked a country, and English dominated the sampled posts. These observations support an interpretation of external/diaspora targeting rather than a direct estimate of effects on Armenian voters. Its technical methodology uses multiple corroborating signals and explicitly warns that shared hosting or text similarity alone is insufficient to establish coordination or named-operator attribution.

## Key numbers

- Full collection: over 1,650 original posts, 45 campaigns, June 2025–June 2026 (f1).
- Selected subset: 475 posts, 15 campaigns, over 149.5 million cumulative views and 175,781 interactions (f2).
- Post language: 91% English; over 52% of post authors lacked identifiable country (f4).

## Methods and limits

Selected campaign sample, public counters and Meltwater analysis, not randomized exposure. No unique/authentic-view decomposition; interaction components are not fully enumerated. TF-IDF similarity comparisons used some machine translation, which authors warn can inflate similarity. No causal AI, belief or electoral outcome estimate.
