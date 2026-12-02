---
type: "source"
kind: "paper"
title: "Network-Based Detection of Wash Trading"
author: ["Sirolly, Allen","Ma, Hongyao","Kanoria, Yash","Sethi, Rajiv"]
issued: "2025"
publisher: "Elsevier BV"
link: "https://doi.org/10.2139/ssrn.5714122"
doi: "10.2139/ssrn.5714122"
report-number: "Columbia Business School Research Paper 5714122"
accessed: "2026-10-19"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Prediction market manipulation and trading-volume measurement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Network-Based Detection of Wash Trading

**Provenance.** Columbia/Barnard working paper found by tracing reports of Polymarket wash trading to their original study. A reading sub-agent read the full methods and empirical results; this note was written by the lane parent from that dossier and retrieved text. The Columbia PDF is dated 6 November 2025; a landing-page January placeholder and SSRN's later revision dates do not change the edition read. Bib verifies title and four authors.

**Who is behind it.** Sirolly, Ma and Kanoria are in Columbia Business School's Decision, Risk and Operations division; Sethi is at Barnard and the Santa Fe Institute. The authors study transaction networks and market behavior; they acknowledge academic feedback. No platform employment or external funding was verified in the manuscript. This is an unsupervised research classifier, not a regulator's beneficial-ownership determination.

## Facts
- The ledger sample spans 21 November 2022–12 October 2025, with approximately 67.7 million trades, 29.0 billion shares and $15.5 billion dollar volume (§3, p. 11). The main result "flags 24.2% of historical share volume" (§6, p. 32). Original on-chain analysis, November 2025 edition; the estimate is a fraction of shares, not a demonstrated fraction of dollars or people. ^f1
- Suspected wash activity peaks around 60% of weekly share volume in December 2024, drops below 5% around May 2025, and returns to roughly 20% by early October (§6, pp. 33–34, Figure 7). Quote: "total weekly exchange volume" (p. 4). Original classifier time series through 12 October 2025; not a constant platform-wide wash rate. ^f2
- Algorithm 2 "does not detect wash trades in the three largest markets" (§6, p. 35), including Trump/Harris winner and Trump inauguration markets: no threshold passes its spillover criterion. Original method result; non-detection is not evidence that these markets had no wash trading. ^f3

## Views
- Sirolly and colleagues interpret closed trading clusters, repeated position closing and low spillover as indicative of collusive wash activity. They stress the lack of labeled ground truth and the difficulty of distinguishing some lawful strategies; their estimates identify patterns consistent with washing, not proven intent for every trade. No causal price-manipulation estimate is supplied. ^v1

## Summary
The study develops an iterative network detector for coordinated wash activity. Initial wallet scores measure how often positions are closed; these scores are then updated with counterparty information. The aim is to identify groups that repeatedly recycle positions primarily among themselves, while avoiding the simple mistake of labeling every fast market maker a wash trader. Market-specific thresholds are selected using a criterion based on trading across the putative wash and authentic groups. This supplies a reproducible method rather than relying on wallet anecdotes or a single pair trading back and forth.

Applied to the historical Polymarket ledger, the detector flags 24.2% of share volume (p. 32), with a strong rise after July 2024 and a roughly 60% weekly share-volume peak in December (pp. 33–34). These figures are often summarized as fake dollar volume, but the reported denominator is shares. They also do not identify how much any forecast price changed: volume inflation can occur without a persistent directional price distortion.

The paper's detection boundary matters for the 2024 election controversy. Algorithm 2 fails to classify wash trades in three particularly prominent markets because it cannot find an acceptable threshold (p. 35). That is an abstention by this detector, not vindication of those trades. The source also prints inconsistent wallet totals between the introduction and data section, so this note avoids the associated wallet-prevalence percentage. There is no definitive beneficial-ownership ground truth, and adversarial adaptation could change detection performance.

## Key numbers
- 24.2% of 29.0 billion historical shares flagged; sample November 2022–October 2025 (§§3, 6).
- Peak approximately 60% of weekly share volume, December 2024 (Figure 7).

## Methods and limits
- Iterative graph scores and market-specific spillover thresholding; suspicious patterns rather than adjudicated wrongdoing.
- Shares, dollar turnover and net capital are distinct denominators. No causal estimate of price impact or wash volume's effect on forecasting accuracy.
- Conflicting wallet denominators (1.26m in introduction, 1.33m in methods) are not silently reconciled.
