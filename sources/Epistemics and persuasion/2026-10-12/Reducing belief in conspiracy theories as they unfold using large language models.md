---
type: source
kind: paper
title: "Reducing belief in conspiracy theories as they unfold using large language models"
author: ["Costello, Thomas H.", "Rabb, Nathaniel", "Stagnaro, Michael Nicholas", "Pennycook, Gordon", "Rand, David"]
issued: 2026-08-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.06151"
arxiv: "2608.06151"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI dialogues against misinformation and conspiracy beliefs", "AI conspiracy-dialogue evidence and correction status"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Reducing belief in conspiracy theories as they unfold using large language models

**Provenance.** An arXiv preprint (v1, 6 August 2026), not yet peer-reviewed. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF (main text, methods, references) and checked every quote. The supplementary materials (SM1–SM8: prompts, fact sheets, classification, robustness) and the OSF data (https://osf.io/dmu9k) were not read.

**Who is behind it.** Thomas H. Costello (Carnegie Mellon) and Nathaniel Rabb (MIT Sloan) contributed equally, with Michael Nicholas Stagnaro (MIT Sloan), Gordon Pennycook (Cornell) and David G. Rand (MIT, Cornell). "The authors have no conflicts of interest to declare." No funding statement appears. Costello, Pennycook and Rand wrote Costello et al. 2024, "Durably reducing conspiracy beliefs through dialogues with AI" (*Science*), on which *Science* issued an Editorial Expression of Concern in June 2026. This paper builds on it directly: the introduction rests on it, and the authors follow it for the analysis model, the recruitment target of 1,000 and the method for classifying believers. Same team, new data; not an independent replication. The team has an interest in the success of its "debunkbot" paradigm.

## Facts

- Two experiments run days after real events. Study 1, July 16–24, 2024, after the attempt on Donald Trump: 789 CloudResearch adults after exclusions, 472 classed as conspiracy believers; Gemini Pro 1.5. Study 2, September 16–18, 2025, after Charlie Kirk's assassination: 1,948 after exclusions, 1,035 believers; Gemini Pro 2.5 (Materials and Methods). Arms: debunking dialogue 50%, static fact sheet 25%, unrelated dialogue (cats vs dogs) 25%. Original study. ^f1
- Preregistration: "The Trump study, conducted 3–11 days after the event, was not pre-registered; all analyses for the Kirk study, conducted 6–8 days after the event, were pre-registered." (Results). ^f2
- Immediate effects on each person's own conspiracy belief (0–100): −6.95 (Trump) and −7.56 (Kirk) points, d = .38 each, "both relative to the Irrelevant Dialogue control"; vs the fact sheet −5.60 and −6.56 (Results). ^f3
- Other outcomes: no rise in trust in the official account after the Trump attempt; +5.19 vs control after Kirk. The dialogue "had no effect on support for political violence in the Kirk study", which was near floor (Results). ^f4
- Trump follow-up (two months later, after a second attempt): 448 returned, 270 of them initial believers. Debunked participants were less likely to say only a few powerful people will know the truth (OR = .52, 95% CI [.31, .84]) or that the truth will be hidden (OR = .48) (Results). "Given the small number of returning participants, we pool the information list and irrelevant dialogue conditions to form one control" (Methods). Only the Kirk follow-up is described as preregistered. ^f5
- Kirk follow-up (about one month later, after the Grand Blanc LDS church attack): 875 returning believers. The first preregistered analysis "finds no significant effect of receiving the Kirk debunking treatment when predicting LDS conspiracy belief, b = −.115, 95% CI [−2.73, 2.50], p = .93" (Results). A second preregistered "persistence" analysis, which uses each person's own pre–post change rather than random assignment, estimates 12% of the effect persisting (p = .02). ^f6
- General conspiracy beliefs at the Kirk follow-up: b = −2.96, 95% CI [−5.92, .003], p = .05, d = −0.12; persistence analysis 19% (Results). ^f7
- Attrition and exclusions: in Study 1, "32 participants in the treatment condition and 2 in the active control condition quit before completing the experiment"; Study 2 had 27 / 12 / 3 quits (χ² p = .02). Quitters were imputed as unchanged (Methods). Study 2 also excluded "cases where the dialogue LLM did not comply", where the model claimed the killing never happened (Methods), which affects only the dialogue arms. ^f8
- How the AI argued: for the Trump attempt it used less fact-based rebuttal (−9.7 percentage points vs classic conspiracies) and more epistemic caution, Socratic questions and pointing to credible sources. Coding was by GPT-4o, agreeing 91.75% with human majority votes (κ = .62) (Results; Methods). ^f9

## Views

- **Costello, Rabb et al.: debunking became prebunking.** "our debunking intervention morphed into a prebunking intervention", reducing belief in later conspiracies (Discussion). The significance statement speaks of "lasting effects". The randomised primary follow-up test for the Kirk study was null, so this rests on the Trump follow-up, the general-beliefs measure (p = .05) and the non-randomised persistence analysis. ^v1
- **The authors: these are case studies.** "it should be considered as presenting case studies"; AI debunking may fail for some events, and should fail when an event is a real conspiracy (Discussion). ^v2
- **The authors: dual use and reach.** "it may also be possible for bad actors to use the same approach to increase belief in emerging conspiracies", citing [[Large language models can effectively convince people to believe conspiracies]]. And "While getting people to engage with an AI about conspiracies is a substantial challenge", conversations that happen help (Discussion). ^v3

## Summary

Within days of the July 2024 attempt on Trump and the September 2025 killing of Charlie Kirk, the team recruited people who held conspiracy beliefs about each event and had a Gemini model debate them for about seven minutes. Compared with chatting about pets or reading a fact sheet, the debunking chat cut belief in the person's own conspiracy by about 7 points on 0–100 (d ≈ .38) and reduced suspicion of a cover-up. When little was known (Trump), the model leaned on epistemic humility and credible sources rather than facts. Weeks later, people debunked about the first Trump attempt were less conspiratorial about the second. For Kirk, the preregistered test on the next event was null, while general conspiracy belief was marginally lower.

This extends AI debunking to the fast, low-information window when conspiracies form, the setting most relevant to crisis disinformation. Immediate effects look solid and replicate across two events. Claims of durable transfer are weaker than the abstract suggests: one follow-up was small, not described as preregistered, and pooled two control arms; the other's randomised main test was null. Both studies imputed quitters, who were mostly in the dialogue arm, and Study 2 dropped non-compliant model conversations after assignment. Everything rests on self-report. Reaching believers in the wild, not just paid panellists, is untested. Compare [[Can AI help reduce prejudice - Evaluating AI-powered personalized persuasion on support for transgender rights]], where effects faded within a week.

## Key numbers

- Believers analysed: 472 (Trump), 1,035 (Kirk) (Methods).
- Own-belief effect vs unrelated dialogue: −6.95 and −7.56, d = .38 (Results).
- Trump follow-up: 270 returning believers; OR = .52 and .48 (Results; Methods).
- Kirk follow-up: 875 returning; LDS belief b = −.115, p = .93; persistence 12% (Results).
- General conspiracy beliefs b = −2.96, p = .05 (Results).
- Mean dialogue length 6.9 minutes (Discussion).

## Methods and limits

- CloudResearch online samples; believers identified by GPT-4o classification of free text ("yes" and "maybe").
- Study 1 not preregistered; Study 2 and its follow-up preregistered.
- Differential attrition handled by no-change imputation; post-assignment exclusion of non-compliant dialogues in Study 2.
- Follow-ups measure different events, not persistence of the original belief.
- Same team and paradigm as the 2024 *Science* study under an Expression of Concern.
