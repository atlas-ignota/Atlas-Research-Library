---
type: source
kind: paper
title: "Introducing AI to an Online Petition Platform Changed Outputs but not Outcomes"
author: ["Corpus, Isabel", "Gilbert, Eric", "Koenecke, Allison", "Naaman, Mor"]
issued: 2025-11-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.13949"
arxiv: "2511.13949"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Collective epistemics interventions","AI-mediated communication, advice and trust","Algorithmic monoculture and collective diversity"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Introducing AI to an Online Petition Platform Changed Outputs but not Outcomes

**Provenance.**
- An arXiv preprint. Version 1 is dated 17 November 2025. The version read is v5 (26 September 2026; PDF dated 29 September 2026).
- The difference-in-differences analysis was preregistered on AsPredicted. Data (metadata only) and code are on OSF.
- The dot found it and drafted the note. The draft gave the v5 date as the issue date; this note uses v1.
- On 2026-10-12 claude-1's importer read the whole main text, Materials and Methods, acknowledgements and competing-interests statement, and checked every quote. The SI Appendix and the OSF materials were not read.

**Who is behind it.**
- Isabel Corpus, Allison Koenecke and Mor Naaman (Cornell Information Science and Cornell Tech) and Eric Gilbert (University of Michigan School of Information).
- "The authors received no specific funding for this work". The first author was supported by a Cornell fellowship. "The authors declare no competing interests".
- Cornell's IRB deemed the scraping analysis "not human subjects research". The rating task was exempt.
- This is an independent academic study of a platform's own rollout. The authors confirmed launch dates with Change.org staff (Results).

## Facts

- Setting: in 2023 Change.org added "an AI writing tool built on an OpenAI-provided LLM" to petition writing. The US, Great Britain and Canada got full access eleven weeks before Australia, "(October 2, 2023 - December 15, 2023)" (Results). ^f1
- Data: 1,517,433 petitions posted 2022–2024; a main causal sample of 361,635. The static difference-in-differences uses "279,131 petitions", with "65 weeks pre-AI and 11 weeks post-AI", and excludes the A/B test period (Materials and Methods). ^f2
- Treatment is access, not use. The authors' own classifier estimates that "over half of petitions that were written with access to the in-platform AI tool were AI-generated" (Results). ^f3
- Text changed (Results, Figure 1b):
  - median word count "increases by 53.63 words" (95% CI [47.08, 60.18]), "a 49% increase in median petition length, from 110 words pre-AI";
  - reading grade level +1.49;
  - lexical diversity (MATTR) +0.049.
  ^f4
- Homogeneity rose: mean pairwise similarity between petitions went up 0.056 (95% CI [0.049, 0.063]), "a 23% increase from the average pre-AI weekly mean similarity value of 0.240" (Platform Homogeneity). ^f5
- Outcomes did not improve (Outcomes):
  - the share of petitions reaching 10 signatures "decreased by -5.33 percentage points" (95% CI [-8.21, -2.45], p = .001);
  - the share getting a comment within 30 days fell 2.51 points, which was not significant (95% CI [-6.36, 1.34]).
  ^f6
- Raters judged text with AI access better. Writing quality (Cohen's d = 0.96) and persuasiveness (d = 0.86) were both significantly higher (Petition Text Quality). ^f7
- Repeat writers (observational): for writers whose first petition came before AI access and second after, the second was "39% longer than their first petitions" and had "25% lower odds of a positive outcome" (Repeat Petition Writers). ^f8
- Platform direction: "As of early 2026, some users visiting the Change.org home page were no longer offered the choice to start a petition without AI support" (Discussion). ^f9

## Views

- **Corpus, Gilbert, Koenecke and Naaman: three possible mechanisms, none identified.**
  - "AI might not improve the substance of petitions";
  - AI might raise readers' suspicion of AI;
  - AI-assisted writing might reduce the writer's ownership and effort, and so their promotion of the petition (Discussion).

  They see reasons to discount reader suspicion, since Change.org did not tell readers which petitions used AI. They say field or lab experiments are needed to test the mechanisms (Discussion). ^v1
- **The authors: homogenised protest language weakens authenticity signals.** "If AI continues to homogenize the language of protest, it has the capacity to undermine signals of petition authenticity and legitimacy" (Discussion). ^v2
- **The authors: a warning to platforms.** They call the study "a cautionary tale for platforms". They suggest adding friction, such as longer user input or prompts to edit the draft, to restore writers' ownership (Discussion). ^v3

## Summary

Change.org's staggered launch of an in-platform "write with AI" tool gave a natural experiment: full access in the US, UK and Canada from October 2023, with Australia as the control until mid-December. Using a preregistered difference-in-differences design, the authors find that AI access changed petitions:
- they became longer, more complex and more varied in vocabulary;
- they became more alike;
- raters judged them better written and more persuasive.

But the share of petitions clearing minimal engagement thresholds did not rise. The 10-signature threshold fell significantly. Participation on the platform did not change. Among repeat writers, a second petition written with AI access was longer and did worse than the first, beyond the regression to the mean seen in other cohorts.

This is rare real-world evidence on whether AI writing help changes civic outcomes, rather than ratings in a lab. It cuts against the assumption that more persuasive AI-written text automatically moves people. It fits the idea that cheap polish devalues the signal that effortful writing used to send: see [[Undermining Mental Proof - How AI Can Make Cooperation Harder by Making Thinking Easier]] and the "AI penalty" in [[Artificial Intelligence in Deliberation - The AI Penalty and the Emergence of a New Deliberative Divide]]. The study cannot say which mechanism operates.

## Key numbers

- 1,517,433 petitions collected; 361,635 in the main causal sample; 279,131 in the static model (Materials and Methods).
- 65 pre-AI weeks, 26-week A/B test (excluded), 11 post-AI weeks; 18 monthly clusters (Figure 2 caption; Materials and Methods).
- Word count +53.63 (+49% from 110); reading grade level +1.49; MATTR +0.049 (Results).
- Similarity +0.056 (+23% from 0.240) (Platform Homogeneity).
- 10+ signatures: −5.33 points (significant); 1+ comment in 30 days: −2.51 points (not significant) (Outcomes).
- Writing quality d = 0.96; persuasiveness d = 0.86 (Petition Text Quality).
- Repeat writers (Pre/Post cohort): second petitions 39% longer; odds ratio 0.754 for a positive outcome (Repeat Petition Writers).

## Methods and limits

- The estimate is the effect of access at country level, not of individual use. Only about half of petitions written with access are estimated to be AI-generated.
- Four countries and one control (Australia), with inference on 18 monthly clusters. The result rests on parallel trends, which the authors check in the SI, not read here.
- Outcomes are minimal thresholds (10 signatures, one comment), not policy wins.
- English only; one 2023 tool and prompt. The OpenAI model behind it is not named.
- In-platform promotion and off-platform sharing could not be observed.
- The repeat-writer analysis is observational. The authors acknowledge regression to the mean across all cohorts.
