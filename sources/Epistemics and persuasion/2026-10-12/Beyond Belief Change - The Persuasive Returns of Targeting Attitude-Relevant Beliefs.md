---
type: source
kind: paper
title: "Beyond Belief Change: The Persuasive Returns of Targeting Attitude–Relevant Beliefs"
author: ["Velez, Yamil Ricardo", "Liu, Patrick", "Clifford, Scott"]
issued: 2026-06-17
publisher: "American Political Science Review"
link: "http://dx.doi.org/10.1017/S0003055426101622"
doi: "10.1017/S0003055426101622"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI dialogues against misinformation and conspiracy beliefs", "Personalized AI persuasion and its measurement", "Durability and behavioral transfer of AI persuasion", "AI conspiracy-dialogue evidence and correction status"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Beyond Belief Change: The Persuasive Returns of Targeting Attitude–Relevant Beliefs

**Provenance.** A peer-reviewed, open-access article in the *American Political Science Review* (published online 17 June 2026; received 19 June 2025, accepted 9 March 2026). The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the full published PDF from Cambridge Core (the `oa-url` from bib) and checked every quote; page numbers are the PDF's. The online supplementary material and the replication data (APSR Dataverse, https://doi.org/10.7910/DVN/BZOCDJ) were not read.

**Who is behind it.** Yamil Ricardo Velez (assistant professor) and Patrick Liu (PhD candidate), Department of Political Science, Columbia University; Scott Clifford (professor), Texas A&M. They are survey-experiment and public-opinion researchers, and Velez has prior work on embedding LLMs in surveys. "The authors declare no ethical issues or conflicts of interest in this research" (p. 19). No funding statement appears; the acknowledgements thank colleagues for comments. Columbia's IRB approved the study. The paper has no evident advocacy stake; it argues a theoretical position about belief relevance.

**Costello et al. 2024 caveat.** Footnote 10 (p. 6) uses Costello, Pennycook and Rand (2024, *Science*), which "found exceptionally high accuracy rates (exceeding 90%)" for LLM statements, as a prior for the accuracy of this paper's counterarguments. The Discussion also cites it as aligned evidence (p. 18). *Science* published an Editorial Expression of Concern on that paper on 11 June 2026 (Thorp; doi 10.1126/science.aej2383; bib-verified). Retraction Watch (11 June 2026) quotes the notice as citing "inconsistencies in the application of screening criteria"; the authors' reanalysis is under review. The present paper's own accuracy check (f6) does not depend on it.

## Facts

- Design: GPT-4o-mini held a semi-structured chat to elicit each participant's deeply held issue attitude and their main justification (the "focal belief"). GPT-4o then wrote a congenial but unmentioned "distal belief" and three counterarguments. Participants were randomised to a counterargument against the focal belief, against the distal belief, or a placebo about Daylight Saving Time. "These vignettes involved approximately 250-word arguments disputing the assigned belief" (p. 8). This is a static text treatment after an elicitation chat, not a persuasive dialogue. ^f1
- Samples: Study 1 on CloudResearch Connect "(n = 2,494)", wave 1 fielded 1–5 November 2024 and wave 2 "(n = 2,096)" 15–22 November; Study 2 on Prolific, wave 1 "(n = 1,924)" 26–27 November and wave 2 "(n = 1,712)" 5–12 December 2024 (p. 8). Both were preregistered on AsPredicted. ^f2
- Belief change was similar for focal and distal targets: pooled, "a difference in counterargument effectiveness between the two arms of −0.02 scale points (SE = 0.03; 95% CI = [−0.08, 0.04])" on a 4-point belief scale (p. 12). The focal counterargument cut focal belief strength by 0.32 points in both studies (p. 11). ^f3
- Belief effects persisted at wave 2: focal counterarguments still reduced focal belief strength by 0.24 (Study 1) and 0.26 (Study 2) points (p. 12). ^f4
- Attitude effects were larger for focal targets on average: in an exploratory random-effects meta-analysis of 12 attitude comparisons, "The average difference in treatment effects is 0.054 control-group standard deviation units (SE = 0.02; p = 0.014)", with 11 of 12 favouring the focal condition (p. 14, section headed "(Exploratory Analysis)"). The 12 comparisons are correlated outcomes across two studies and two waves. ^f5
- Persistence of attitude effects was weak: at wave 2, Study 1's attitude-strength effects "dissipate" and Study 2's focal effect was "likewise weak" (p. 13). Study 2 certainty remained lower under focal arguments, "2.57 points on the 101-point scale (SE = 0.71, p < 0.001)". The authors sum up: "we observe mixed persistence" (p. 14). ^f6
- Counterargument accuracy: an independent rater checked "a random sample of 30 treatment texts" and found the LLM "rarely provided completely incorrect or false information", erring instead on details such as publication year or journal; the authors call the outputs "realistic, imperfect counterarguments" (p. 6, n. 10). ^f7
- A third study comparing focal with elicited distal beliefs found attitude differences "small in magnitude, producing a meta-analytic estimate of d = −0.01 (SE = 0.036)" (p. 18). ^f8

## Views

- **Velez, Liu and Clifford: belief relevance explains why corrections rarely move attitudes.** Fact-checks often target "malleable but relatively peripheral beliefs", so belief change "may facilitate little to no attitude change" (pp. 2, 18). Targeting beliefs people themselves cite produces "larger and more durable attitude change than distal counterarguments" (Abstract). The supporting estimate is small (f5) and persistence mixed (f6). ^v1
- **The authors: the design cannot fully separate relevance from other features.** "While we cannot fully isolate relevance from these bundled features", namely the specific text, how far it echoes the respondent and familiarity, they point to equal belief change, text-feature adjustment and the third study as evidence that relevance is operative (p. 18). ^v2
- **The authors: people can name the beliefs that matter.** "Our study offers some evidence that people are surprisingly capable of articulating beliefs with real bearing on their attitudes" (p. 18). ^v3

## Summary

A long-standing puzzle in political behaviour research is that information reliably moves factual beliefs but rarely moves attitudes. The authors argue this happens because studies target beliefs that matter to researchers or circulate widely, not the ones each person actually weighs. They use LLMs to find each participant's own reason for a strongly held policy view, then show a roughly 250-word evidence-based counterargument against that reason, against another plausible but unmentioned reason, or a placebo.

In two large online samples (about 4,400 people), both counterarguments weakened the belief they targeted by similar amounts, and these belief effects largely persisted about ten days later. Arguments against the focal belief moved attitudes somewhat more than arguments against the distal belief, but the pooled difference is small (0.054 SD) and the comparison was labelled exploratory. Attitude effects themselves were small, since participants started at the scale maximum, and mostly faded by the second wave, with persistence clearest for certainty in Study 2. A third study that elicited two beliefs from each participant found no attitude difference between them, which the authors attribute to the two beliefs being similarly relevant.

The paper does two things. It shows LLM-tailored counterarguments can durably shift even central political beliefs, at an effect size comparable to fact-checks. It also offers a mechanism for when persuasion reaches attitudes: hitting the reasons people actually hold. That mechanism is relevant to what personalised AI persuasion could achieve at scale, though the evidence here is static text, US convenience samples and self-reported attitudes.

## Key numbers

- Study 1: 2,494 (wave 1), 2,096 (wave 2); Study 2: 1,924 and 1,712 (p. 8).
- Focal counterargument on focal belief: −0.32 points (4-point scale) at wave 1; −0.24 and −0.26 at wave 2 (pp. 11–12).
- Focal minus distal belief-change difference, pooled: −0.02 (CI −0.08 to 0.04) (p. 12).
- Focal minus distal attitude difference, pooled across 12 comparisons: 0.054 SD (SE 0.02, p = 0.014) (p. 14).
- Wave 1 attitude strength: focal −0.12 and −0.13; distal −0.06 and −0.09 (5-point scale) (p. 13).
- Study 2 certainty: −3.7 (wave 1) and −2.57 (wave 2) on a 101-point scale under focal arguments (p. 13).
- Third study: d = −0.01 (SE 0.036) between elicited beliefs (p. 18).

## Methods and limits

- Attitudes were near ceiling (about 89% chose the maximum, p. 9), which limits measurable attitude change.
- The follow-up was "approximately 10 days" by the authors' description, but the field dates (f2) imply gaps of about 10–21 days in Study 1 and 8–16 days in Study 2.
- 245 CloudResearch and 221 Prolific participants failed a pretreatment attention check but were retained, a stated deviation from the pre-analysis plan (p. 6, n. 11).
- About a third of participants' justifications were evaluative rather than factual (p. 4, n. 8), so "focal belief" mixes beliefs and values.
- The treatment is a static counterargument, not a multi-turn persuasive dialogue; the chat only elicited beliefs.
- Outcomes are self-reported attitudes; there is no behavioural measure.
