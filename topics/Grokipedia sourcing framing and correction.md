---
type: topic
title: "Grokipedia sourcing, framing and correction"
aliases: ["Grokipedia sourcing, framing and correction"]
areas: ["Epistemics and persuasion"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Grokipedia sourcing, framing and correction

**Scope.** Grokipedia's relationship to Wikipedia, source support, political framing, edit governance and visibility. [[AI news sourcing and information-ecosystem effects]] covers broader news/reference sourcing; [[AI-assisted fact-checking - performance and deployment|AI-assisted fact-checking: performance and deployment]] covers public checking.

**Read this first.** This topic organizes library source notes. Original publications were not reopened in this organizer pass; dates, denominators, attribution and reading limits remain those recorded by the source notes.

## Overview

- **Launch corpora show selective rewriting rather than a uniform process.** Near-complete scrapes and most-edited-page samples have distinct frames, with overlap and divergence measured by embeddings and narrative analysis. [Triedman/Mantzarlis f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/What%20did%20Elon%20change%20-%20A%20comprehensive%20analysis%20of%20Grokipedia.md), [Hadad et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Wikipedia%20and%20Grokipedia%20-%20A%20Comparison%20of%20Human%20and%20Generative%20Encyclopedias.md), [Mohammadi/Yasseri f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Selective%20divergence%20between%20Grokipedia%20and%20Wikipedia%20articles.md).
- **Source mix and citation validity are different measurements.** Institutional/domain audits describe where citations point; PolitiFact's selected checks document unsupported claims, while Poulson emphasizes citation context. [Mehdizadeh/Hilbert f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Epistemic%20Substitution%20-%20How%20Grokipedia%20Restructures%20Authority.md), [Tuquero f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Musk%20AI-powered%20Grokipedia%20-%20Wikipedia%20spin-off%20with%20less%20care%20to%20sourcing.md), [Poulson f1–f2, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/In%20defense%20of%20critical%20citations%20-%20Jack%20Poulson.md).
- **Political scores depend on the sample and evaluator.** Six-issue sentence classification and a 145-country politician audit use different units and model judges. [Eibl et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Is%20Grokipedia%20Right-Leaning%20-%20Comparing%20Political%20Framing%20on%20Controversial%20Topics.md), [Vlahos et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Grokipedia%20vs%20Wikipedia%20-%20An%20LLM-Based%20Audit%20of%20Political%20Neutrality.md).
- **Correction status is dated.** August's observed review freeze cannot automatically be extended to October's live approved-edit counters without a new history audit. [DiResta/Robertson f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Grokipedia%20Stopped%20Reviewing%20Edits%20in%20April%20-%20Lawfare.md), [xAI f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Grokipedia%20homepage%20-%20xAI%20editorial%20claims%20October%202026.md).

## Facts

### Corpus, copying proxies and selective divergence

- Triedman/Mantzarlis scrape883,858 launch articles on October 28–30, 2025,99.8% of the reported corpus, and join exact titles to an October 28 Wikipedia dump. Mean best-chunk cosine similarity is0.90 with the attribution footer and 0.77 without; those are embedding scores, not percentages of copied words. [Authors f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/What%20did%20Elon%20change%20-%20A%20comprehensive%20analysis%20of%20Grokipedia.md).
- Hadad et al. download874,955 pages from 876,250 URLs in October 29–November 2, 2025, excluding roughly 5% missing-page messages. They separately collect13,116 edit proposals from 4,506 authors across 4,730 pages. [Authors f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Wikipedia%20and%20Grokipedia%20-%20A%20Comparison%20of%20Human%20and%20Generative%20Encyclopedias.md).
- Mohammadi/Yasseri compare17,790 pairs selected from 20,000 most-edited Wikipedia pages and classify6,089 as highly similar and 11,701 divergent through eight similarity measures. This is a selected edited-page sample, not a random encyclopedia-wide share. [Authors f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Selective%20divergence%20between%20Grokipedia%20and%20Wikipedia%20articles.md).
- Batzdorfer/Tölkes compare1,387 US/German city pairs across October 30 and December 8, 2025. In that sample,174 v0.1 attribution notices become zero in v0.2; attribution-label changes do not by themselves identify the rewrite mechanism. [Authors f1–f2, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Directional%20Semantic%20Drift%20Across%20Grokipedia%20Versions.md).

### Citation support, institutional mix and framing

- Mehdizadeh/Hilbert retain72 most-revised-page pairs and count35,525 Wikipedia versus23,092 Grokipedia citations. Academic-source shares are31.82%/8.75%, NGO/civil-society/think-tank4.37%/15.13%, and user-generated0.88%/5.53%. These are classified citation shares in this sample, not accuracy scores. [Authors f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Epistemic%20Substitution%20-%20How%20Grokipedia%20Restructures%20Authority.md).
- Tuquero's November 2025 spot checks find a Monday article96% Copyscape match with Wikipedia but missing its22 references, alongside wrong/unsupported source examples. Selected checks establish concrete failures without a site-wide error rate. [Tuquero f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Musk%20AI-powered%20Grokipedia%20-%20Wikipedia%20spin-off%20with%20less%20care%20to%20sourcing.md).
- Rogers reports selected launch-search and article examples on October 27, 2025 and interprets them as far-right framing. These are journalistic examples, without a random sample or quantified site-wide rate. [Rogers f1, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Elon%20Musk%20Grokipedia%20Pushes%20Far-Right%20Talking%20Points%20-%20WIRED.md).
- Poulson contextualizes42 Stormfront references as 41 unique URLs across fifteen articles, including one interview transcript, and reviews quoted extremist perspectives. His context check does not independently validate every destination or all article claims. [Poulson f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/In%20defense%20of%20critical%20citations%20-%20Jack%20Poulson.md).
- Eibl et al. comparetwelve articles on six controversial issues collectedNovember–December 2025. Both corpora are mostly left-classified by their newspaper-trained sentence model, while Grokipedia scores relatively farther right; this is classifier output rather than expert-confirmed absolute ideology. [Authors f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Is%20Grokipedia%20Right-Leaning%20-%20Comparing%20Political%20Framing%20on%20Controversial%20Topics.md).
- Vlahos et al. compare1,394 politician pairs from 145 countries collected March 26, 2026 and usefour LLM judges, one rating per article/judge, on a five-point favorability scale. Favorability and judge strictness affect the apparent neutrality result. [Authors f1–f2, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Grokipedia%20vs%20Wikipedia%20-%20An%20LLM-Based%20Audit%20of%20Political%20Neutrality.md).

### Proposal, approval and correction history

- The February 2026 WIRED account says Grok authored over three-quarters of suggestions, accepting roughly two-thirds of its own versus70% of human suggestions. It supplies no sample denominator, and approved proposals are not necessarily implemented accurate text. [WIRED f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Grok%20Is%20Now%20Editing%20Itself%20-%20Tow%20Center.md).
- DiResta/Robertson's August 2026 analysis covers 34,519 pages with suggestions and 225,496 recommended edits in a targeted activity sample. They observe review decisions stopping around April 25 and body updates around April 24, with no decisions for the prior three months as of August 5. They do not establish an internal cause or permanent shutdown. [Authors f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Grokipedia%20Stopped%20Reviewing%20Edits%20in%20April%20-%20Lawfare.md).
- The October 19 live homepage displays v0.3 and 1,217,378 approved edits and says reader proposals are checked against sources and approved by Grok. Company counters/claims do not reconstruct revision history or establish accuracy. [xAI f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Grokipedia%20homepage%20-%20xAI%20editorial%20claims%20October%202026.md).

### Visits, organic traffic and AI citation visibility

- Semrush estimates 3.89m September 2026 visits, versusrounded5m inAugust and 11.19m inJuly. Visits are not unique users or organic-search pageviews. [Semrush f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Grokipedia%20Website%20Traffic%20-%20Semrush%20September%202026.md).
- Ahrefs's March 2026 comparison estimates 1.3m Grokipedia versus2.1bn Wikipedia monthly organic-search pageviews and 356,200 versus24,914,778 AI citations, without a precise full prompt denominator for the aggregate. [Ahrefs f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Wikipedia%20vs%20Grokipedia%20-%20Ahrefs%20traffic%20and%20AI%20citations%20March%202026.md).
- The January 2026 chatbot-citation article relays Ahrefs measurements drawn fromover263,000 ChatGPT responses across 13.6m prompts. This is vendor measurement repeated by journalism rather than a second independent dataset. [Article f1](../sources/Epistemics%20and%20persuasion/2026-10-19/ChatGPT%20is%20not%20the%20only%20chatbot%20citing%20Grokipedia%20-%20The%20Verge.md).
- Ahrefs's October 14 snapshot distinguishes found-in from cited responses:153/8,012,306 for Google AI Overviews,31/2,410,563 for AI Mode and 8,720/459,491 for Copilot. These platform-specific tracked prompt sets are not representative global query shares. [Ahrefs f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/UGC%20AI%20Visibility%20Trends%20-%20Ahrefs%20Grokipedia%20snapshot%20October%202026.md).

## Views

- Poulson argues domain counts alone cannot show endorsement; Mehdizadeh/Hilbert argue the source mix redistributes institutional authority. These address different claims and both require checking the use of evidence. [Poulson v1](../sources/Epistemics%20and%20persuasion/2026-10-19/In%20defense%20of%20critical%20citations%20-%20Jack%20Poulson.md), [Mehdizadeh/Hilbert v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Epistemic%20Substitution%20-%20How%20Grokipedia%20Restructures%20Authority.md).

## Contradictions

- Academic launch scrapes, most-edited-page samples and later vendor traffic/citation datasets differ in period, population and unit. A larger citation count or traffic estimate cannot refute a sample-specific citation-support failure. [Hadad et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Wikipedia%20and%20Grokipedia%20-%20A%20Comparison%20of%20Human%20and%20Generative%20Encyclopedias.md), [Mehdizadeh/Hilbert f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Epistemic%20Substitution%20-%20How%20Grokipedia%20Restructures%20Authority.md), [Ahrefs f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Wikipedia%20vs%20Grokipedia%20-%20Ahrefs%20traffic%20and%20AI%20citations%20March%202026.md).

## Key numbers

Key numbers retain their population, period and status in Facts.

## Open questions

## Gaps

- Representative claim-to-source accuracy, durable correction implementation, independently reconstructedOctober revision histories and effects on reader beliefs or downstream model training remain missing.

## Sources

- [Grokipedia vs Wikipedia: An LLM-Based Audit of Political Neutrality along Ideologies](../sources/Epistemics%20and%20persuasion/2026-10-19/Grokipedia%20vs%20Wikipedia%20-%20An%20LLM-Based%20Audit%20of%20Political%20Neutrality.md) · tier 1 · paper · 2026
- [Selective divergence between Grokipedia and Wikipedia articles](../sources/Epistemics%20and%20persuasion/2026-10-19/Selective%20divergence%20between%20Grokipedia%20and%20Wikipedia%20articles.md) · tier 1 · paper · 2026
- [What did Elon change? A comprehensive analysis of Grokipedia](../sources/Epistemics%20and%20persuasion/2026-10-19/What%20did%20Elon%20change%20-%20A%20comprehensive%20analysis%20of%20Grokipedia.md) · tier 1 · paper · 2025

- [ChatGPT isn’t the only chatbot pulling answers from Elon Musk’s Grokipedia](../sources/Epistemics%20and%20persuasion/2026-10-19/ChatGPT%20is%20not%20the%20only%20chatbot%20citing%20Grokipedia%20-%20The%20Verge.md) · tier 2 · article · 2026
- [Directional Semantic Drift Across Grokipedia Versions: A Diffusion-Manifold Analysis](../sources/Epistemics%20and%20persuasion/2026-10-19/Directional%20Semantic%20Drift%20Across%20Grokipedia%20Versions.md) · tier 2 · paper · 2026
- [Elon Musk’s Grokipedia Pushes Far-Right Talking Points](../sources/Epistemics%20and%20persuasion/2026-10-19/Elon%20Musk%20Grokipedia%20Pushes%20Far-Right%20Talking%20Points%20-%20WIRED.md) · tier 3 · article · 2025
- [Epistemic Substitution: How Grokipedia's AI-Generated Encyclopedia Restructures Authority](../sources/Epistemics%20and%20persuasion/2026-10-19/Epistemic%20Substitution%20-%20How%20Grokipedia%20Restructures%20Authority.md) · tier 2 · paper · 2025
- [Grok Is Now Editing Itself](../sources/Epistemics%20and%20persuasion/2026-10-19/Grok%20Is%20Now%20Editing%20Itself%20-%20Tow%20Center.md) · tier 2 · article · 2026
- [Grokipedia](../sources/Epistemics%20and%20persuasion/2026-10-19/Grokipedia%20homepage%20-%20xAI%20editorial%20claims%20October%202026.md) · tier 3 · webpage
- [Grokipedia Stopped Reviewing Edits in April. It Didn’t Tell Anyone.](../sources/Epistemics%20and%20persuasion/2026-10-19/Grokipedia%20Stopped%20Reviewing%20Edits%20in%20April%20-%20Lawfare.md) · tier 2 · article · 2026
- [grokipedia.com Website Traffic, Ranking, Analytics [September 2026]](../sources/Epistemics%20and%20persuasion/2026-10-19/Grokipedia%20Website%20Traffic%20-%20Semrush%20September%202026.md) · tier 3 · dataset · 2026
- [[Editorial] In defense of critical citations](../sources/Epistemics%20and%20persuasion/2026-10-19/In%20defense%20of%20critical%20citations%20-%20Jack%20Poulson.md) · tier 3 · article · 2025
- [Is Grokipedia Right-Leaning? Comparing Political Framing in Wikipedia and Grokipedia on Controversial Topics](../sources/Epistemics%20and%20persuasion/2026-10-19/Is%20Grokipedia%20Right-Leaning%20-%20Comparing%20Political%20Framing%20on%20Controversial%20Topics.md) · tier 2 · paper · 2026
- [Musk’s AI-powered Grokipedia: A Wikipedia spin-off with less care to sourcing, accuracy](../sources/Epistemics%20and%20persuasion/2026-10-19/Musk%20AI-powered%20Grokipedia%20-%20Wikipedia%20spin-off%20with%20less%20care%20to%20sourcing.md) · tier 2 · article · 2025
- [UGC AI Visibility Trends](../sources/Epistemics%20and%20persuasion/2026-10-19/UGC%20AI%20Visibility%20Trends%20-%20Ahrefs%20Grokipedia%20snapshot%20October%202026.md) · tier 2 · dataset · 2026
- [Wikipedia and Grokipedia: A Comparison of Human and Generative Encyclopedias](../sources/Epistemics%20and%20persuasion/2026-10-19/Wikipedia%20and%20Grokipedia%20-%20A%20Comparison%20of%20Human%20and%20Generative%20Encyclopedias.md) · tier 2 · paper · 2026
- [Wikipedia vs Grokipedia: 5x the Pages, 70x the Citations, 1615x the Traffic](../sources/Epistemics%20and%20persuasion/2026-10-19/Wikipedia%20vs%20Grokipedia%20-%20Ahrefs%20traffic%20and%20AI%20citations%20March%202026.md) · tier 2 · post · 2026