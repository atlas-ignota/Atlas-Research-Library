---
type: "source"
kind: "paper"
title: "Conversational Chatbot for Cigarette Smoking Cessation: Results From the 11-Step User-Centered Design Development Process and Randomized Controlled Trial"
author: ["Bricker, Jonathan B","Sullivan, Brianna","Mull, Kristin","Santiago-Torres, Margarita","Lavista Ferres, Juan M"]
issued: "2024-07-23"
publisher: "JMIR mHealth and uHealth"
link: "https://doi.org/10.2196/57318"
doi: "10.2196/57318"
accessed: "2026-10-18"
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Durability and behavioral transfer of AI persuasion"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Conversational Chatbot for Cigarette Smoking Cessation: Results From the 11-Step User-Centered Design Development Process and Randomized Controlled Trial

**Provenance.** Published development report and pilot RCT; found while tracing modern LLM cessation claims. Read Europe PMC JATS main text, pilot outcomes/Table 3, development sequence and final architecture. DOI metadata verified. The pilot and subsequently LLM-enhanced product are versions of one development work, not separate notes. The later full-scale trial's completed results were not located/read in this run.

**Who is behind it.** The Fred Hutch HABIT laboratory group developed QuitBot, with Microsoft AI for Good technical collaboration and OpenAI access/technical support acknowledged. Authors declare no competing interests. Developers assess their own product. The article's abstract emphasizes a favourable program-completer comparison, while the all-participant active-control comparison is null; those analyses should not be conflated.

## Facts

- The study had "418 randomized" and then excluded 14 cases, leaving "404 participants included in analyses" (Results, Recruitment Was Successful). The analyzed arms were 200 QuitBot, 149 SmokefreeTXT and 55 delayed access (Table 3). Original pilot, reported 2024; the program comprised "42 days of 2- to 3-minute conversations" (Abstract). (As reported 2024-07-23.) ^f1
- At three months, the "outcome survey completion rate of 96%" was high, but "cessation data were self-reported" (Results, follow-up). Original measurement; no biochemical verification. (As reported 2024-07-23.) ^f2
- Among participants providing outcomes, 30-day abstinence was "31.1% (59/190)" for QuitBot versus "34.7% (50/144)" for SmokefreeTXT; OR 0.81 [0.50, 1.29], P=.36 (Results, Engagement and Cessation; Table 3). Original three-month active-control contrast, not superiority. (As reported 2024-07-23.) ^f3
- Delayed treatment had "7% (4/54)" abstinence; QuitBot-delay OR 5.97 [2.04, 17.45], P=.002 (same section/Table 3). At three months; original complete-case comparison. Comparator choice changes the claim. (As reported 2024-07-23.) ^f4
- The favourable "63% (39/62)" versus "38.5% (45/117)" comparison selects people who completed their assigned program (same section). Original exploratory three-month subgroup; completion is not randomized and even has different demands across the two programs. (As reported 2024-07-23.) ^f5
- The development order is explicit: "adding a free-form question and answer (QnA) function, based on user feedback from pilot RCT results" (Methods, formative process). The final version uses "Fine-tuned GPT-3.5 Turbo" as a backup beyond the vetted Q&A library (Step 11). As described in 2024; the pilot outcome is not a randomized test of this later LLM feature. (As reported 2024-07-23.) ^f6

## Views

- Bricker et al. see the structured program plus open-ended questions as complementary and state their "next step is testing QuitBot’s efficacy for smoking cessation in a full-scale RCT" (Conclusions). The efficacy of the new LLM-enhanced version is prospective in this article. ^v1

## Summary

QuitBot is a useful version-control case for the behavioural-evidence question. A three-arm pilot with good outcome retention followed a six-week smoking program and assessed self-reported quitting at three months. QuitBot substantially outperformed delayed access but did not outperform the active SmokefreeTXT intervention among all outcome respondents. An apparently strong advantage appears in a subset completing all program content, but that is a selected subgroup with unequal completion demands.

The article then explains how users' frustration with the pilot's inability to answer their questions motivated a new free-form Q&A capability. The later architecture retrieves vetted answers and uses fine-tuned GPT-3.5 Turbo when needed. Therefore, the article supports the existence and development of an LLM-enabled cessation tool, but the pilot's quit-rate estimates belong to the preceding system. Citing those rates as a causal effect of its GPT component would misdate the intervention.

Three-month self-reported cessation is more consequential than intention alone, and high retention makes this pilot informative. Nevertheless, the active-control null, exploratory completer advantage, platform-blocking problems, measurement limits and post-trial feature changes all matter. A follow-up occurring after a nominal 42-day program also does not establish that the app was inaccessible thereafter; this paper does not provide a clean withdrawal experiment.

## Key numbers

- 418 randomized, 14 later excluded; analyzed arms 200/149/55. Among the retained analytic cohort, 96% outcome completion at three months (f1–f2).
- All respondents: 31.1% vs 34.7%, OR 0.81 [0.50, 1.29]; versus delayed access 7% (Results/Table 3; f3–f4).
- Completers: 63% vs 38.5%, an exploratory selection contrast (f5).

## Methods and limits

- Pilot excludes 14 participants after randomization; complete-case cessation analysis, self-report and no biochemical validation. The reported 96% retention is relative to the retained analytic cohort.
- Program completion and usage are post-randomization selections, not causal doses.
- LLM free-form feature followed pilot feedback; its efficacy requires later evidence.
- Search located the full-scale NCT04308759 record/protocol as a lead, not inspected completed efficacy results.
