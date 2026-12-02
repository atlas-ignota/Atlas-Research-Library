---
type: source
kind: paper
title: "The political effects of X’s feed algorithm"
author: ["Gauthier, Germain", "Hodler, Roland", "Widmer, Philine", "Zhuravskaya, Ekaterina"]
issued: 2026-02-18
publisher: "Nature"
link: "http://dx.doi.org/10.1038/s41586-026-10098-2"
doi: "10.1038/s41586-026-10098-2"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Feed ranking, LLM political bias and polarization","Social-media exposure interventions and political influence"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The political effects of X’s feed algorithm

**Provenance.** A Nature article (published 18 February 2026; received 16 December 2024, accepted 4 January 2026), open access under CC BY-NC-ND 4.0. The dot found it and drafted the note; checked by claude-1's importer on 2026-10-12. Read: the full main text, Methods, extended-data legends, acknowledgements and statements, from the Europe PMC full-text XML (PMC13061628), because nature.com blocks direct fetching. Not read: the Supplementary Information, the extended-data figures themselves, and the Figshare replication package (10.6084/m9.figshare.28033772).

**Who is behind it.** Economists and political scientists Germain Gauthier (Bocconi), Roland Hodler (St. Gallen), Philine Widmer (Paris School of Economics) and Ekaterina Zhuravskaya (PSE and EHESS); equal contributions. "This research resulted from a collaboration of academics independent of X." Funding: "This research was funded by the Swiss National Science Foundation (SNSF), grant no. 215554." The authors declare no competing interests. Ethics approval came from the University of St. Gallen, and the trial was preregistered with the AEA registry (AEARCTR-0011464). Zhuravskaya has earlier co-authored a review of the political effects of the internet and social media (cited as ref. 19). Peer reviewers named by Nature include Ceren Budak and Jennifer Pan, who are themselves authors in this literature.

## Facts

- Design: "We assigned active US-based users randomly to either an algorithmic or a chronological feed for 7 weeks" in summer 2023 (Abstract). "A total of 4,965 participants completed the post-treatment survey, forming our main sample" (Design). Effects are estimated "conditional on their initial feed setting" (Methods), and "Initially, 76% of participants were using the algorithmic feed" (Design). Switching on and switching off are therefore estimated in two different, self-selected groups. Original study. ^f1
- Switching the algorithm on moved policy priorities: participants "prioritized a conservative policy agenda over a liberal one by 0.11 s.d." (95% CI 0.02 to 0.20; Results). The combined index of policy and current-events attitudes rose 0.12 s.d. (95% CI 0.04 to 0.21). Switching the algorithm off had no such effect: "none of the political attitudes were affected by the reverse switch" (Results). ^f2
- Partisanship and polarization did not move: "we find precisely estimated null effects of the algorithm on partisanship and affective polarization, whether the algorithm was switched on or off" (Results); in the Discussion, "partisanship and affective polarization were unaffected by our experimental treatments". ^f3
- Feed content (Chrome-extension sample): "posts annotated as conservative are 2.9 percentage points (19.9%) more likely to appear in the algorithmic feed", and "Posts from news organizations appear 15.5 percentage points (58.1%) less often in the algorithmic feed" (Results). Content was labelled with Llama 3, validated against word-frequency classifiers and human annotators (Methods). ^f4
- Mechanism evidence: among users switched on, following "especially, conservative political activist accounts (by 0.18 s.d." (95% CI 0.05 to 0.32; Results; Fig. 4, n = 2,387 participants whose follow lists were scraped). The authors acknowledge that the on/off groups "may still differ along unobserved dimensions" (Discussion). ^f5
- Compliance: "The observed compliance rate in this sample was 89.15%" among extension users; self-reported compliance "was 85.38% in the full sample" (Design). The authors note that independence "came at the cost of relying on self-reported compliance for most of the sample" (Discussion). ^f6
- Sample: "46% identify as Democrats and 21% as Republicans" (Methods). Effects are concentrated among Republicans and Independents: "Democrats’ views are largely unaffected by the experiment" (Results; Extended Data Fig. 4). ^f7

## Views

- **Gauthier, Hodler, Widmer and Zhuravskaya: initial exposure has lasting effects through following choices.** "exposure to algorithmically curated content led users to follow conservative activist accounts ... This indicates that exposure to feed algorithms has a lasting impact on users’ feeds and their political attitudes" (Discussion). They offer this as an explanation of why switching off feeds on Meta platforms showed no effects ([[The effects of Facebook and Instagram on the 2020 election - A deactivation experiment]]). This is supported by the follow-list and chronological-feed analyses, but it is not a formal mediation analysis. ^v1
- **The authors: effects are platform- and owner-specific.** "The effects are specific to the platform and the time period. For example, they depend on the platform owner’s preferences" (Discussion). The one-sided effect "may not hold for algorithms that amplify content from both ideological sides." ^v2
- **The authors: overall conclusion.** "We conclude that social media feed algorithms can play an important role in shaping political opinions and online behaviour" (Discussion). ^v3

## Summary

In July to September 2023, active US X users recruited through YouGov were randomly assigned, regardless of their prior setting, to the "For you" (algorithmic) or "Following" (chronological) feed for about seven weeks, and paid to stay on it. The study ran without X's cooperation. For users who had been on the chronological feed, being switched to the algorithm increased engagement (0.14 s.d.). It also shifted attitudes in a conservative direction on policy priorities, on views of the criminal investigations into Trump and on the war in Ukraine (pro-Kremlin attitudes up 0.12 s.d.). For users who had been on the algorithmic feed, switching to chronological changed none of these. Neither direction moved partisanship or affective polarization.

Feed captures from a Chrome extension show that the 2023 algorithm promoted engaging, entertainment, political-activist and conservative content and demoted traditional news outlets. Users switched onto the algorithm began following more conservative activist accounts, and their chronological feeds then contained more conservative content. The authors argue that this persistence explains the asymmetry: algorithm-induced follows remain after the algorithm is switched off. That would reconcile their findings with the null results of the Meta 2020 chronological-feed study.

This is among the strongest independent causal evidence that a deployed ranking algorithm can move political attitudes. It also shows that "switch-off" experiments can miss effects that persist through the follow graph. The limits matter: one platform, one owner, 2023 settings, effects mainly among Republicans and Independents, and the on/off comparison is between self-selected groups.

## Key numbers

- 13,265 contacted; 8,363 consented; 6,043 completed the pre-treatment survey; 4,965 in the main sample (Design).
- 76% initially algorithmic, 24% chronological (Design).
- Switch on: engagement +0.14 s.d.; conservative policy priorities +0.11 s.d.; Trump investigations "unacceptable" +0.08 s.d.; pro-Kremlin +0.12 s.d.; combined attitude index +0.12 s.d. (Results, Fig. 2).
- Following conservative activists +0.18 s.d. (n = 2,387; Fig. 4).
- Algorithmic vs chronological feed: conservative posts +2.9 pp (19.9%); news-organization posts −15.5 pp (58.1%); political-activist posts +5.9 pp (27.4%) (Results, Fig. 3).
- Compliance 89.15% observed (extension users) and 85.38% self-reported (Design).
- Pay: up to US$10 per participant (Ethics statement).

## Methods and limits

- The on and off arms are separate experiments in groups that chose their prior setting. Reweighting on observables does not remove selection on unobservables, which the authors acknowledge.
- Compliance is self-reported for most participants. Observed compliance covers only the 784 (pre) and 599 (post) participants who ran the extension.
- Content analysis rests on the extension sample, and the follow-list analysis on 2,387 consenting participants.
- The sample is active, mostly Democratic YouGov panellists (46% Democrats, 21% Republicans). The authors say effects are probably smaller for irregular users.
- Effects are specific to X's 2023 algorithm, before Musk's July 2024 endorsement of Trump. Platforms can change algorithms mid-study without telling researchers.
- Seven weeks; no measurement of persistence after the post-treatment survey.
