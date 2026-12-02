---
type: source
kind: paper
title: "How AI Impacts Skill Formation"
author: ["Shen, Judy Hanwen","Tamkin, Alex"]
issued: 2026-01-28
publisher: "arXiv"
link: "https://arxiv.org/abs/2601.20245"
arxiv: "2601.20245"
accessed: 2026-10-19
license: "https://creativecommons.org/licenses/by-nc-nd/4.0/"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Human learning and metacognition with AI assistance"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# How AI Impacts Skill Formation

**Provenance.** Later experimental source found by searching AI skill formation and following references. Read v2 methods, main results, qualitative coding and limitations; arXiv helper verifies title/authors. v2 dated1February2026; first submission28 January. Preregistration: https://osf.io/w49e7 . Earlier pilot results in the same paper are not independent replications of the final main study.

**Who is behind it.** Shen worked through Anthropic's Fellows Program; Tamkin is at Anthropic. The Anthropic Safety Fellows Program supported the study, with internal review. Vendor affiliation matters for a study of AI coding assistance; the tested chat model is GPT-4o rather than a comparison of marketed coding products.

## Facts

- The main analyzed sample is 52, 26/arm: "52 participants completed the task" (§4.3, p. 7). Section5.2 explains53 completed all parts and one was disqualified under preregistered criteria. As of v2, 2026-02-01; original randomized crowdworker experiment, distinct from pilots. Participants knew Python but not Trio. ^f1
- The skill quiz has "14 questions for a total of 27 points" (§3.2, quiz design). Coding tasks teach seven concepts in the unfamiliar asynchronous Python library; the quiz tests concepts, code reading and debugging without AI. As of v2; original immediate assessment, not production code quality. ^f2
- The main AI-control gap is a "4.15 point difference" and d=.738, p=.010 (§5.2.2, p. 9). Adjusting for warm-up time gives d=.725, p=.016. As of v2; original result. The same passage calls this a "17% score difference" on a27-point quiz; 4.15/27 is approximately 15.4%, so the headline conversion is not transparent and is not silently repaired here. ^f3
- Main-study completion time did not significantly improve: "did not significantly improve task completion time" (§5.2.2, p. 9). As of v2; original main result. Significant pilot productivity results must not be substituted for this main-study estimate. ^f4
- The observation window is "over a one-hour period" (§7.1, p. 19). As of v2; original limitation. No delayed retention or longitudinal workplace outcome. ^f5

## Views

- Shen and Tamkin argue productivity is not a shortcut to competence and recommend preserving cognitive engagement. Their six usage patterns suggest explanation-seeking or conceptual inquiry can coexist with good learning; these user-selected patterns are observational, not randomized interventions. ^v1

## Summary

The preregistered main experiment assigns developers with Python experience to solve two tasks using an unfamiliar asynchronous library, either with GPT-4o chat or without AI. Participants then take an unaided conceptual, reading and debugging quiz. The main52-person sample shows lower quiz scores with AI, without a statistically established speed benefit. The gap survives the reported warm-up-time adjustment. Smaller preliminary studies helped develop tasks and the assessment and should remain separate from the main result.

Screen recordings permit detailed interpretation of interaction styles. Some users delegate heavily or progressively increase reliance; others ask conceptual questions or combine generation with explanations. Those patterns help generate design hypotheses, but selection by prior skill, motivation or strategy prevents assigning causality to the patterns themselves. The experiment measures acquisition of a specific new library during about an hour. It does not demonstrate decay of previously established professional competence, nor persistence of the measured deficit days later.

## Key numbers

- Main n = 52, 26/arm; quiz14 questions/27 points (§§3.2, 4.3; f1/f2).
- AI deficit4.15 points, d=.738, p=.010; adjusted d=.725, p=.016 (§5.2.2; f3). Source headline17% does not directly match4.15/27.

## Methods and limits

Randomized/preregistered immediate skill-acquisition experiment; small selected crowdworker sample, one library, short time limit and chat interface. Qualitative usage groups are nonrandomized. No long-term retention endpoint; no statistically clear main-study speed benefit. Source quiz-percentage conversion is unresolved.
