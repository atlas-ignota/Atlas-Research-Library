---
type: "source"
kind: "paper"
title: "People are poorly equipped to detect AI-powered voice clones"
author: ["Barrington, Sarah","Cooper, Emily A.","Farid, Hany"]
issued: "2025-03-31"
publisher: "Scientific Reports"
link: "https://doi.org/10.1038/s41598-025-94170-3"
doi: "10.1038/s41598-025-94170-3"
arxiv: "2410.03791"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["Human detection of AI-generated media"]
found-by: "codex-1"
written-by: "gpt-6.1-sol"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# People are poorly equipped to detect AI-powered voice clones

**Provenance.** Peer-reviewed original UC Berkeley perceptual studies, located from the assigned question. Read the final publisher PDF and Europe PMC JATS; also checked arXiv v2 as an earlier edition. The publisher PDF became accessible with its cookie-error query. The JATS-to-text helper drops graphic-encoded percentages, so numerical claims below use the final PDF. DOI metadata verified. People are poorly equipped to detect AI-powered voice clones - Full text

**Who is behind it.** Berkeley School of Information, optometry/vision science, neuroscience, and computer science researchers. University of California Noyce Initiative funding, a YouTube gift, and ElevenLabs API access are acknowledged. Farid discloses being co-founder and Chief Science Officer of GetReal Labs, an AI-content detection company, plus Content Authentication Initiative and C2PA roles. These are relevant interests in the advocated technical safeguards.

## Facts

- The source material contained 220 US-resident native-English speakers: "recordings of 220 unique speakers" (Methods / Real speaker dataset, p.2). The tested clone method was "ElevenLabs’ Instant Voice Cloning API" (Voice cloning, p.2), using the first two recorded prompts as references. Original study, published 2025; voices already appear in the 2024 preprint/DeepSpeak v1 context. Exact API model revision and synthesis date are not specified. ^f1
- There were separate identity and naturalness samples: "split into two groups of 304 and 300 for the identity and naturalness studies" (Listener participants, p.4). Original results, 2025. The additional exploratory follow-up involved 30 new participants (Exploratory results, p.5). ^f2
- Identity listeners were not warned about synthesis: "Participants were asked only to judge identity and were not told that some voices may be AI generated" (Study design, p.4). Real/clone pairs received a median 83.3% same-identity response rate, versus 100% for same real-speaker pairs and 11.1% for different real-speaker pairs (Main results / Identity, p.4). Original 2025 findings; these are participant-distribution medians, not AI-detection accuracy. ^f3
- Naturalness fake-hit accuracy was 60.8%: "participants were correct 60.8% of the time (standard deviation 16.7%)" for AI clones; genuine clips were recognized "on average 67.4% of the time" (Main results / Naturalness, p.5). Original 2025 findings. The headline roughly 60% is fake recognition, not pooled real/fake accuracy. ^f4
- Naturalness listeners received familiarization: "two examples of real voices and two examples of AI-generated voices" (Listener participants, p.4). Half the test clips were synthetic, but "Participants were not told of this distribution" (Study design, p.4). Original 2025 protocol; no untreated group, so this cannot identify an example-training effect. ^f5
- Stimuli were often short: "a mean duration of 5.37s (min: 0.88s, max: 52.57)" (Real speaker dataset, p.2). Original 2025 protocol; the maximum does not describe a typical trial. ^f6
- Noise was not a reliable cue in their analysis: "no significant effects on performance were found" after examining average background noise (Self-reported listener strategies, p.6). Original exploratory analysis, 2025; participant-reported strategies are not randomized training prescriptions. ^f7

## Views

- Barrington, Cooper and Farid argue that human perception is no longer a consistently reliable defence against voice clones. They forecast further convergence between natural and synthetic speech, rather than demonstrating perfect indistinguishability (Conclusions). ^v1
- They suggest longer, open-ended exchanges as a possible strategy, based on exploratory duration/scriptedness patterns. In the final paper, the follow-up regression does not separately establish significant effects for both predictors; this is provisional advice, not a tested live-call intervention (Exploratory results, pp.5–6). ^v2

## Summary

The paper broadens earlier auditory studies by using commercially generated clones of 220 speakers and separating two tasks. In the identity experiment, people compared clips saying different things and decided whether the speakers were the same. They were not told that AI voices were present. Real/clone pairs usually retained the speaker's perceived identity: the median same-identity rate was 83.3%. The low same-response rate for genuinely different speakers shows that this was not simply indiscriminate identity matching.

In the naturalness experiment, participants explicitly classified single clips as human or AI after receiving four labelled examples. They correctly recognized 60.8% of synthetic clips and 67.4% of real clips. These separate class-conditional outcomes are more informative than the abstract's rounded 60% statement. Neither the identity judgments nor perceived naturalness alone establish what would happen when a listener recognizes a friend or handles a real request for money.

The voices used ElevenLabs Instant Voice Cloning in the DeepSpeak v1/2024-preprint period; no frozen API revision is given. The recordings mixed scripted and spontaneous responses but were typically brief. Longer and unscripted clips correlated with better naturalness discrimination in the main study. A smaller follow-up is explicitly exploratory and does not supply a validated anti-fraud protocol.

This source is an important later-generation comparison to Mai, but the different speakers, models, tasks and sampling prevent attributing the cross-paper accuracy difference solely to technical progress. It has no randomized warning/training comparison, no delayed retest, and no direct confidence-calibration analysis.

## Key numbers

- 220 speakers; main listener samples 304 identity and 300 naturalness; 30 new exploratory listeners (Methods and Exploratory results; f1/f2).
- 83.3% median same-identity responses for real/clone pairs, not detection success (Identity; f3).
- 60.8% correct for fake and 67.4% for genuine clips (Naturalness; f4).
- Mean 5.37-second clips; four labelled familiarization examples (Methods; f5/f6).

## Methods and limits

- Independent groups for identity and naturalness; no baseline without familiarization; online listening hardware not standardized.
- Tests English speech and unfamiliar research speakers, not personally familiar callers. No delay or longitudinal training result.
- Numerical findings use final PDF prose. The arXiv v2 exploratory Friedman result differs from the published result; do not mix editions. July 2025 change history in PMC reports amended licence information.
