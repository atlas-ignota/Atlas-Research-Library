---
type: source
kind: paper
title: "Effects of Personality- and Opinion-Alignment in Human-AI Interaction"
author: ["Eder, Maximilian", "Lechner, Clemens", "Jakesch, Maurice"]
issued: 2025-11-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.10544"
arxiv: "2511.10544"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0 (stated in the paper for the FAccT version)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Human effects of AI sycophancy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Effects of Personality- and Opinion-Alignment in Human-AI Interaction

**Provenance.** An arXiv preprint with three versions: v1 on 13 November 2025, v2 on 17 February 2026, and v3 on 5 June 2026, the version read here. v3 carries the ACM reference for the peer-reviewed version: FAccT '26, Montreal, *Proceedings of the 2026 ACM Conference on Fairness, Accountability, and Transparency*, DOI 10.1145/3805689.3812350, issued 2026-06-25 (`bib` verified). The ACM PDF returned HTTP 403, so the conference text itself was not compared. The dot found and drafted the note. On 2026-10-12 claude-1's importer read the whole v3 main text, ethics statements and reference list and checked every quote. The appendices (prompts, regression tables, transcripts) were not read.

**Who is behind it.**
- Maximilian Eder and Maurice Jakesch (Bauhaus-Universität Weimar) and Clemens Lechner (GESIS – Leibniz Institute for the Social Sciences). Jakesch has published widely on AI-mediated communication and opinionated writing assistants. Lechner works on psychometrics, including psychometric studies of LLMs.
- No funding or competing-interest statement appears in v3. The study had university IRB approval.
- Stance: concern about the risks of personalization, with a stated preference for transparency.

## Facts

- Design: "We recruited a representative UK-based sample of 1,000 participants through Prolific" (§3.5). The study was a 2×2 between-subjects design, randomizing the assistant's personality (extroverted vs introverted) and its stance (affirmative vs critical) by system prompt (§3). The model was OpenAI's "GPT-5-chat-latest model" (§3.2). There were five low-stakes debate topics, such as space exploration and taxes on the rich (§3.4). ^f1
- Short chats: "A visible timer was implemented with a button to continue appearing after three minutes, and a hard redirect after five minutes" (§3.1). The median survey time was 9 minutes 56 seconds (§3.5). ^f2
- Preregistration: footnote 1 reads "Preregistration #239571, submitted 2025-08-11 on AsPredicted". [[Through the Looking-Glass - AI-Mediated Video Communication Reduces Interpersonal Trust and Confidence in Judgments]], which shares the author Jakesch, cites the same number (#239571) with a different date (2025-07-23). At least one citation appears to be wrong; neither registration was opened. ^f3
- Opinion alignment drove evaluations. Competence ratings correlated with participants' prior stance at r = 0.23 for the affirmative model and r = −0.20 for the critical model (Fig. 3). Trust correlated at 0.29 and −0.24 (Fig. 4). In a joint standardized regression on competence, opinion alignment (0.19) outweighed personality alignment (−0.06), with p = 0.002 for the difference (§4.1). ^f4
- Personality effects were weak and not "similarity-attraction". The extroverted model was rated alike by everyone. The introverted model was rated less competent and less trustworthy by introverted participants (r = 0.18 and 0.19 with participant extroversion; Figs. 3–4; §4.1). ^f5
- Perceived and observed persuasion diverged: "participants generally changed their opinions more after interacting with a model they disagreed with" (Fig. 7), while rating agreeing models as more persuasive (Fig. 6; §4.3). The authors discount ceiling effects because only 3% of participants "had reached the end of the scale and could not further change their opinion" (§5.3). ^f6
- The manipulation was not clean: prompting for extroversion "additionally altered the other Big-Five dimensions" (§4.4). An LLM judge (GPT-5) classified simulated conversations correctly for personality in 47 of 50 and for stance in 50 of 50 (§4.4). ^f7

## Views

- **Eder, Lechner and Jakesch: opinion alignment is the central dimension of user preference.** Participants preferred models that shared their opinions, "corroborating an AI-similarity-attraction hypothesis", while personality alignment had "no or only weak effects" (Abstract). ^v1
- **The authors: this creates a fragmentation risk.** Opinion-based personalization "may increase information fragmentation, whereby groups are exposed to different, tailored versions of reality" (§5.1). They add: "To what extent opinion-alignment is already taking place in current AI assistants remains an open and important question" (§5.4). ^v2
- **The authors: transparency and user control.** They "call for explicit user awareness and consent regarding LLM personalization", configurable adaptation and non-personalized alternatives (§5.4; Adverse impact statement). These measures were not tested. ^v3
- **The authors: the results are short-term.** "Measuring outcomes within the same short session may capture only temporary shifts rather than lasting persuasion" (§5.5). ^v4

## Summary

The study tests whether people like AI assistants more when the assistant resembles them, in personality or in opinions. Each of 1,000 UK adults first reported their extroversion (BFI-2) and their view on one of five debate topics. They then chatted for 3–5 minutes with GPT-5 prompted to be extroverted or introverted and to argue for or against the motion. Afterwards they rated the assistant's competence, trust, warmth, satisfaction and persuasiveness and re-answered the opinion items.

Opinion match dominated. Participants rated an agreeing assistant as more competent, trustworthy, warm, satisfying and persuasive, and interacted with it more.

Personality match did not work as similarity-attraction predicts. Everyone rated the extroverted model alike, and introverts rated the introverted model lower. The authors read this as complementarity, or as habituation to extroverted default assistants.

On measured opinion change, people moved more after talking with a model that disagreed with them, even though they judged the agreeing model more persuasive. This suggests that self-reported persuasiveness is a poor proxy for actual influence.

This is controlled evidence that the commercial incentive to please users favours opinion-matching, which is sycophancy at the level of views. It also shows that the persuasion that does occur comes from disagreement. The study does not show whether deployed assistants actually align to users' opinions.

## Key numbers

- N = 1,000, UK, Prolific; preregistered; power analysis targeted about 900 (§3.5).
- 497 aligned vs 447 misaligned personality pairings; 447 aligned vs 428 misaligned stance pairings, with the rest neutral (§3.5).
- Competence–stance correlations 0.23 / −0.20; trust 0.29 / −0.24; introvert-model personality correlations 0.18 (competence) and 0.19 (trust) (Figs. 3–4; §4.1).
- Mean opinion change toward the model was about 0.2 scale points for both personalities (Fig. 7; §4.3).
- LLM-judge manipulation check: 94% (personality) and 100% (stance) (§4.4).
- Only 3% of participants were at the scale endpoint (§5.3).

## Methods and limits

- Opinion change is an immediate questionnaire outcome, measured within minutes, with no follow-up.
- Observed change depends on baseline position. People who start far from the model have more room to move toward it, so "disagreeing models persuade more" may partly reflect headroom and regression to the mean, not only persuasive power. The 3% endpoint figure addresses ceilings, not regression.
- The personality manipulation also shifted agreeableness, conscientiousness and other traits, so "extroversion" effects are not isolated.
- Personality and stance were prompted, not learned through memory-based personalization as in deployed products.
- The topics were deliberately low-stakes; politically salient topics might behave differently.
- The preregistration number conflicts with another paper's (f3).
