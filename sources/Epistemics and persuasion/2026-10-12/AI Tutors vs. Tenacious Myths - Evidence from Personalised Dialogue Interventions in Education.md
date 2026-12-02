---
type: source
kind: paper
title: "AI Tutors vs. Tenacious Myths: Evidence from Personalised Dialogue Interventions in Education"
author: ["Corbett, Brooklyn J.", "Tangen, Jason M."]
issued: 2025-06-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2506.09292"
arxiv: "2506.09292"
doi: "10.1016/j.chb.2025.108828"
accessed: 2026-10-12
license: "Journal version: Creative Commons licence, open access (type not shown on the page read)"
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

# AI Tutors vs. Tenacious Myths: Evidence from Personalised Dialogue Interventions in Education

**Provenance.** A preregistered experiment, first posted on arXiv (v1, 10 June 2025; the PDF says "Last revised: 09/06/25" and "This is a preprint and has not been peer reviewed"). It was later published in *Computers in Human Behavior* vol. 175, February 2026, article 108828 (doi 10.1016/j.chb.2025.108828; bib-verified for both versions). The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole arXiv PDF and checked every quote against it. For the journal version, only the abstract, highlights and data statement were read, from a Wayback copy of the ScienceDirect page (ScienceDirect itself returned 403). Quotes and section names below are from the preprint, which has no page numbers. Data, scripts and materials are on OSF (https://osf.io/wseq3/); they were not opened.

**Who is behind it.** Brooklyn J. Corbett and Jason M. Tangen, School of Psychology, The University of Queensland. Funding: "This work was supported by a Teaching and Innovation Grant from The University of Queensland" (Funding sources). The authors thank "Thomas H. Costello, Gordon Pennycook, and David G. Rand for sharing their Qualtrics template and methodology" (Acknowledgements). The study is built directly on the Costello et al. (2024) *Science* conspiracy-dialogue design (see below). The preprint has no competing-interests statement. The authors used ChatGPT, Claude and Gemini "to assist with initial drafting, phrasing improvements, and identifying relevant literature". They are education researchers who favour AI tutoring as an application, but the paper reports its null long-term contrast plainly.

**Costello et al. 2024 caveat.** The paper adapts the design of Costello, Pennycook and Rand (2024), "Durably reducing conspiracy beliefs through dialogues with AI" (*Science*), and cites it throughout. On 11 June 2026 *Science* published an Editorial Expression of Concern on that paper (Thorp; doi 10.1126/science.aej2383; bib-verified). Retraction Watch (11 June 2026) quotes the notice: the authors found "inconsistencies in the application of screening criteria between the manuscript and published analysis pipeline", and their reanalysis, under review by the journal, "produces results that match those in the original article in direction, statistical significance, and substantive size". This does not affect the data in this paper, but its framing leans on the earlier result.

## Facts

- Design: "In a preregistered experiment (N = 375), participants holding strong psychology misconceptions engaged in one of three interventions" (Abstract): a personalised dialogue with Claude 3.5 Sonnet about their highest-rated misconception, a textbook-style refutation passage, or a neutral AI dialogue on unrelated topics. Eligibility required a rating above 50% on at least one of 16 misconceptions; "we recruited 375 eligible participants across the three conditions" (Materials and Methods, Participants). The dialogues used three rounds and the Costello et al. (2024) Qualtrics template. Original study. ^f1
- Immediate effect: the AI dialogue left lower post-intervention belief than textbook reading, "with a mean difference of 9.77 (SE = 3.43), 95% CI [3.02, 16.52]", and lower than neutral AI by 36.55 points (Results, Immediate Reduction). Belief was rated on a 0–100 scale. ^f2
- 10 days: "Misconception AI was lower than Neutral AI by 29.1 points ... and by 12.2 points, 95% CI [3.04, 21.30] ... relative to Textbook Reading" (Results, Long-Term Effects). ^f3
- 2 months: "the difference between Misconception AI Dialogue and Textbook Reading (−8.11 points, 95% CI [−17.3,1.12], t(307) = −2.07, p ≈ .10) was no longer statistically reliable" (Results, Long-Term Effects). Both active arms stayed below neutral AI (by 19.95 and 11.85 points). This analysis used "only participants who provided complete data at all four time points". ^f4
- Attrition: n = 359 at 10 days and n = 326 at 2 months, with 2-month dropout of "11.2% for Misconception AI Dialogue, 20.0% for Neutral AI Dialogue, and 8.0% for Textbook Reading" (Methods, Follow-up). ^f5
- No transfer: for non-targeted misconceptions the analysis "revealed no significant main effect of Intervention Type, F(2, 307) = 1.42, p = .24", and no condition × time interaction (Results, Impact on Non-Targeted Misconceptions). ^f6
- Engagement: both AI arms reported higher engagement and confidence than textbook reading; the misconception and neutral AI arms did not differ from each other (Results, Engagement Levels and Confidence). ^f7
- The journal version's highlights state: "Initial advantages of AI dialogue diminished but persisted at 2 months" (CHB highlights). The preprint's 2-month AI-vs-textbook contrast is not significant (f4). The published results section was not read, so it is not known whether the analysis changed or only the wording. ^f8

## Views

- **Corbett and Tangen: one-off dialogues need reinforcement.** "the convergence of effects over time suggests brief interventions require reinforcement for lasting change" (Abstract), and "One-off interventions, even interactive ones, appear insufficient for permanent misconception correction" (Conclusion). (Quotes here normalise the PDF's ligature characters.) They recommend spaced reinforcement inside structured courses. Spaced reinforcement itself was not tested. ^v1
- **The authors: two rival accounts of the early advantage.** The dialogue may work by prompting analytical processing, or mainly by making corrections feel fluent, which would fade without reinforcement. They leave this open: the convergence "may therefore reflect the natural decay of any single-exposure intervention" (Discussion). ^v2
- **The authors: no spillover because psychology myths are isolated beliefs.** Unlike conspiracy beliefs, which Costello et al. found to spill over, psychology misconceptions "exist as relatively isolated factual errors without connection to identity or ideology" (Discussion). This is their interpretation, not a test. ^v3

## Summary

The study asks whether the conversational debunking approach shown for conspiracy theories also corrects everyday psychology myths, such as "we only use 10% of our brain" or learning styles. 375 Prolific participants who strongly believed at least one of 16 myths were randomised to a three-round, personalised dialogue with Claude 3.5 Sonnet targeting their strongest myth, a length-matched textbook-style refutation of the same myth, or a neutral chat about unrelated topics.

Immediately after the intervention, the dialogue beat the textbook by about 10 points on a 0–100 belief scale, and both beat the neutral chat by a wide margin. The dialogue's lead over the textbook held at 10 days (12 points) but shrank to about 8 points at two months, where it was no longer statistically significant in the complete-case analysis. Both corrections stayed well ahead of the neutral control. Neither correction reduced belief in the participants' other, untargeted myths. AI dialogue raised self-reported engagement and confidence, but the neutral AI chat did so equally, so those gains reflect the chat format rather than the corrective content.

The result fits a pattern across this batch: AI conversations often produce larger immediate effects than static materials, but the advantage over a good static comparator tends to shrink over weeks. The persistent part of the effect at two months comes mostly from receiving any correction at all, not from the conversational format. See [[Large Language Model Chatbot Conversations vs Public Health Materials and Parental HPV Vaccination Intentions]] for a similar convergence in a health setting.

## Key numbers

- N = 375 randomised; 359 at 10 days; 326 at 2 months (Methods).
- AI dialogue vs textbook: −9.77 immediately (CI 3.02 to 16.52), −12.2 at 10 days (CI 3.04 to 21.30), −8.11 at 2 months (CI −17.3 to 1.12, p ≈ .10) (Results).
- AI dialogue vs neutral AI: −36.55 immediately, −29.1 at 10 days, −19.95 at 2 months (Results).
- Complete-case means for the targeted myth, pre to 2 months: AI dialogue 91.19 to 57.12; textbook 92.73 to 66.47; neutral AI 89.12 to 75.39 (Table 2).
- 2-month dropout: 11.2% (AI dialogue), 20.0% (neutral AI), 8.0% (textbook) (Methods).

## Methods and limits

- The longitudinal analysis is complete-case, and dropout differed by arm (20% in neutral AI against 8% for textbook). The authors test only whether dropouts differed in baseline belief.
- Outcomes are self-reported belief ratings. There is no behavioural or knowledge-test outcome.
- Participants were selected for strong belief in at least one myth, which invites some regression toward the mean. The neutral-AI control absorbs this for comparisons with the active arms.
- The textbook passages were generated by a prompt and matched to dialogue length through pilot testing. Interactivity, personalisation and content were not varied separately, so the design cannot say which ingredient drove the early advantage. The authors note this.
- One model (Claude 3.5 Sonnet), one platform (Prolific), English-speaking adults.
- The published version's wording on 2-month persistence (f8) differs from the preprint; reconcile before quoting exact estimates from the journal version.
