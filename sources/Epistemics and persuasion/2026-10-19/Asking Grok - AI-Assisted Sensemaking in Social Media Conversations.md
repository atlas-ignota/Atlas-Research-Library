---
type: "source"
kind: "paper"
title: "Asking Grok: AI-Assisted Sensemaking in Social Media Conversations"
author: ["Bobek, Michelle","Demirel, Emma","Pröllochs, Nicolas"]
issued: "2026-05-19"
publisher: "arXiv"
arxiv: "2605.19720"
link: "http://arxiv.org/abs/2605.19720"
tier: 2
bib: "verified"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["AI-assisted fact-checking: performance and deployment"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Asking Grok: AI-Assisted Sensemaking in Social Media Conversations

**Provenance.** Original arXiv v1 study, found through Grok checking-use searches. Read HTML data collection, annotation, empirical results, discussion and limitations; arXiv bibliography verified. The text cites earlier Renault estimates, which should not be substituted for the newer primary working-paper edition.

**Who is behind it.** Academic social-media research using X API collection, Gemma 3 annotations and a two-assistant human validation exercise. Affiliations/funding were not established from the sections read. This is a preprint and measures usage/timing, with no direct evaluation of Grok answer truth.

## Facts

- Original collection: "169,137" complete prompt–reply pairs survived retrieval/exclusion from 452,045 collected Grok posts, covering March 7–May 28, 2025; they targeted 69,157 distinct posts (Data and Methods, Data Collection). This is an analyzed successful-pair sample, not a platform census. Reported as of 2026-05-19. ^f1

- Original single-intent classification: "Verification" accounts for 17.8% of prompts, versus 36.6% information requests (Empirical Analysis, Characterizing Grok Usage). The combined 54.4% includes ordinary information-seeking and cannot all be called claim checking. Reported as of 2026-05-19. ^f2

- Original interaction measurement: "76.8" percent of users in this observation window invoked Grok once; median response time was 2.68 minutes and median reply reach 44 impressions (Characterizing Grok Usage, User adoption; Timing & reach). Counts are window-specific and conditional on captured pairs. Reported as of 2026-05-19. ^f3

- Original validation: mean balanced accuracy for model-coded intent was "0.767" on a stratified 500-pair sample labeled by two assistants (Data Annotation, Validation). The authors explicitly state "we do not directly assess the accuracy of Grok’s responses" (Discussion, Limitations & future research). Reported as of 2026-05-19. ^f4

## Views

- Bobek and colleagues interpret Grok as an early complementary layer of sensemaking operating largely in parallel with Community Notes. They propose clearer uncertainty communication and better coordination; their temporal and regression associations do not establish that Grok changes subsequent correction behavior (Discussion). ^v1

## Summary

This multilingual early-adoption study narrows broad claims about public chatbot fact-checking by distinguishing verification from general information requests, debate and content explanation. It reconstructs immediate conversational context and uses a single intent label per invocation, unlike the multi-label classification in Grok in the Wild. Its 17.8% verification share therefore need not conflict with that paper’s 21.7% fact-checking share: the observation windows, included interactions and label schemes differ.

Most observed users appear only once, and typical replies receive modest reach despite fast response. Linking targeted posts with Community Notes suggests that AI responses often arrive earlier while the two systems have limited overlap. This establishes the temporal availability of AI-generated context, not its accuracy or its effects on belief. The authors explicitly leave those questions open. The public-data sampling and retrieval exclusions also mean that shallow use within this window cannot be treated as a lifetime adoption pattern.

## Key numbers

- March 7–May 28, 2025; 169,137 complete pairs and 69,157 targeted posts (Data Collection).

- 17.8% verification / 36.6% information requests, single-intent coding (Empirical Analysis).

- 76.8% one invocation in-window; median 2.68-minute response, 44 impressions (Empirical Analysis).

## Methods and limits

Preprint; early and short observation window; deletion/retrieval exclusions; model-coded intents; single assistant. No accuracy audit, causal correction effect, trust measurement or observed sharing outcome.
