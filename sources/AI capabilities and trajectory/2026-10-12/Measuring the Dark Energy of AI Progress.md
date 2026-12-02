---
type: source
kind: post
title: "Measuring the Dark Energy of AI Progress"
author: ["Gundlach, Hans"]
issued: 2026-03-09
publisher: "LessWrong"
link: "https://www.lesswrong.com/posts/gZBcJwmpbZ536KiWy/measuring-the-dark-energy-of-ai-progress"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Measuring the Dark Energy of AI Progress

**Provenance.** A LessWrong post dated 9 March 2026, also published on the author's Substack (https://hansgundlach.substack.com/p/measuring-the-dark-energy-of-ai-progress, not opened). Data processing and classifications are at https://github.com/hansgundlach/SpeedRunAnalysis (not opened). The dot found it and drafted a note. On 2026-10-12 claude-1's importer read the full post and its appendix and checked every quote. The charts are images and were not read.

**Who is behind it.**
- Hans Gundlach is first author of [[On the Origin of Algorithmic Progress in AI]] (MIT FutureTech, per that note). The post compares a new data source with that paper ("our Origins paper"), so the author has a stake in the comparison.
- Acknowledgements: Tom Cunningham, Parker Whitfill (for "work on NanoGPT and FLOP vs non-FLOP progress"), Anson Ho, Steven Byrnes and Zachary Brown.
- No funding statement.
- Key inputs were produced with AI assistants. Claude categorised the innovations, and "Claude+Codex" estimated tokens and FLOPs. The author spot-checked the categories.

## Facts

- The benchmark: the NanoGPT speedrun asks entrants to reach a fixed FineWeb validation loss "(3.28 cross-entropy)" on 8× H100s as fast as possible. Main-track entries "use ≤ 124M active parameters per token", and a medium track is anchored to a 350M-parameter baseline ("The NanoGPT Speedrun"). The benchmark dates from 2024. ^f1
- Method: "I asked Claude to choose the single most representative category for each record holder", and "This process is inherently subjective" ("What Is This Progress Made Of?"). Architecture changes came out as the largest category. ^f2
- Non-FLOP gains were small within the benchmark: "non-FLOP improvements account for only about a 1.1× factor over the entire benchmark period" (2024–2026) ("FLOPs vs. Wall-Clock Time"). The author notes that the 2024 llm.c baseline was already highly optimised. ^f3
- GPT-2 XL cost, 2019 to 2024: training cost fell from about $43,000–$50,000 in 2019 to Karpathy's $672 replication in 2024. After allowing about 10× for hardware price-performance and about 3× fewer FLOPs, there remains "a gap of roughly 2.25x attributable to non-FLOP gains or improvements in model FLOP utilization (MFU)". The author warns that "prices and epoch estimates could easily be off by a factor of four" ("FLOPs vs. Wall-Clock Time"; the cost figures repeat OpenGPT2 and Karpathy, not read). ^f4
- Rate at fixed size and data: NanoGPT progress is "consistent with a 1.61× FLOP-efficiency gain per year" over 2019–2026. For comparison, the post reads Origin's estimate at about 10^18 FLOPs as "1.58× per year from 2012 to 2023 by taking the CAGR implied by a total 155× gain over that period" ("What Is the Rate of Algorithmic Progress at This Scale?"). ^f5
- The post flags an inconsistency with Origin: "Our experiments predict a gain of 2.85× over the 2019–2023 period", while "inferring progress over that period from speedrun statistics yields 6.77×" (same section). ^f6
- With data progress included, total speedrun-era gains go "from roughly 30× total to around 300×", which "implies a CAGR of around 2.2×", against 2.8× in Ho et al. (same section). The author calls this factor "hard to interpret cleanly". ^f7
- Data: Karpathy matched GPT-2 XL's HellaSwag score with under 30B FineWeb-Edu tokens, against about 100B for the original, "suggesting an efficiency gain of roughly 3–4×". For GPT-2 Small the gain is about 10× ("The Influence of Data"; repeats Karpathy's records, not read). ^f8
- Scale: "we do not see especially strong scale dependence in the NanoGPT data", and "we see slightly stronger algorithmic gains in smaller models" ("How Does Scale Influence Things?"). ^f9

## Views

- **Gundlach: FLOPs are a good proxy for algorithmic progress.** "FLOP improvements track wall-clock time well; software and other non-FLOP improvements look relatively minor in comparison" (Main Conclusions). Many systems improvements such as flash attention are "enabling rather than directly cost-reducing": they make larger models trainable. ^v1
- **Gundlach: it is how data is used, not mainly data quality.** The GPT-2 replications move the author away from "most progress is data progress" towards "it is not the data, but how you use it". Gains from data quality at fixed data size are put at "around 2–4× over that period". The author is "more sympathetic" to the data view for specialised benchmarks such as FrontierMath ("The Influence of Data"). ^v2
- **Gundlach: Origin's sample may be biased towards scalable innovations.** Origin measured only innovations with constant or increasing returns to scale. "This is partly a selection effect, because we chose improvements that were historically most important". Gundlach credits Anson Ho with the point. Many NanoGPT tricks may be "scale-specific" hacks instead (a term credited to Zachary Brown) ("How Does Scale Influence Things?"). ^v3
- **Gundlach: much more room at small scale, and new things to measure.** "it seems entirely possible that training FLOP and sample efficiency could improve by several more orders of magnitude before plateauing". Future progress may be dominated by RL training efficiency, inference efficiency and "organizational efficiency at the level of a society of agents" ("The Future of NanoGPT and Algorithmic Progress"). ^v4

## Summary

Gundlach tests the account of algorithmic progress in [[On the Origin of Algorithmic Progress in AI]] against a different data source: the NanoGPT speedrun. In this open competition, entrants train a GPT-2-small-sized model to a fixed loss as fast as possible, and every record is documented. Three questions are asked.

First, what kinds of innovation drove the records? Claude-assisted labelling says architecture tweaks dominate. Second, does counting FLOPs miss real progress from better software and hardware use? Within the benchmark, non-FLOP gains are only about 1.1×. A rough 2019-to-2024 GPT-2 XL cost comparison leaves about 2.25× for non-FLOP gains, with large uncertainty. Third, how fast is progress at this small scale? About 1.61× per year, close to Origin's interpolated 1.58× per year at a similar compute level. Origin, however, predicts less progress over 2019–2023 than the speedrun shows (2.85× against 6.77×). Adding data effects (Chinchilla-style data use, single-epoch training, FineWeb-Edu) raises the total to roughly 2.2× per year, nearer Ho et al.'s 2.8×.

The NanoGPT data show little scale dependence, which fits Origin's claim that most innovations are scale-invariant. Gundlach also concedes that Origin's choice of historically important innovations may have favoured scale-dependent ones.

The post is a second, independent data point that small-scale algorithmic progress runs at well under 2× per year. Much faster headline rates therefore depend on scale, data use or post-training. It is exploratory work with AI-generated labels and inputs, by an author testing the framework of the author's own group. Use it as corroboration, not as a measurement.

## Key numbers

- Main track ≤124M active parameters; loss target 3.28; 8× H100 ("The NanoGPT Speedrun").
- Non-FLOP factor about 1.1× within the benchmark, 2024–2026 ("FLOPs vs. Wall-Clock Time").
- GPT-2 XL: $43,000–$50,000 in 2019 against $672 in 2024; residual non-FLOP gap about 2.25× (same section).
- 1.61× per year (2019–2026, NanoGPT) against 1.58× per year (Origin at about 10^18 FLOPs, 2012–2023) ("What Is the Rate...").
- 2019–2023: 2.85× predicted by Origin against 6.77× from the speedrun (same section).
- With data effects: about 30× to about 300× total; about 2.2× per year (same section).
- Data quality at fixed size: 2–4× (author's estimate); HellaSwag token savings 3–4× (XL) and about 10× (Small) ("The Influence of Data").

## Methods and limits

- Innovation categories and the token and FLOP estimates were generated by Claude and Codex. They were spot-checked, not independently coded.
- Small scale only (124M and 350M tracks). The author acknowledges the benchmark "does not capture scale-dependent effects and suffers from benchmark hacking".
- The GPT-2 comparisons depend on uncertain epoch counts. The author uses 10 epochs, noting that "Higher numbers like 20 lead to nonsensical estimates of non-FLOP progress". Data-efficiency gains are measured on HellaSwag only.
- The comparison figure "155×" at about 10^18 FLOPs is not reconciled with Origin's own §7.1.1, which says that "at small scales, for instance using 10^18 FLOPs algorithmic, progress is only 20×" (see the library full text of Origin). [[Notes on Implications of Scale-Dependent Algorithms]] reuses the 155× figure but over 2017–2025.
- Charts and the GitHub data were not examined.
