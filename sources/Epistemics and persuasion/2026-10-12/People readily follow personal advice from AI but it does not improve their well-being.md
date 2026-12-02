---
type: source
kind: paper
title: "People readily follow personal advice from AI but it does not improve their well-being"
author: ["Luettgau, Lennart", "Cheung, Vanessa", "Dubois, Magda", "Juechems, Keno", "Bergs, Jessica", "Symes, Luke", "Davidson, Henry", "O'Dell, Bessie", "Kirk, Hannah Rose", "Rollwage, Max", "Summerfield, Christopher"]
issued: 2025-11-19
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.15352"
arxiv: "2511.15352"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0 (arXiv listing)"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Human effects of AI sycophancy","AI advice uptake and decision quality"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# People readily follow personal advice from AI but it does not improve their well-being

**Provenance.**
- An arXiv preprint (cs.HC) with four versions: v1 on 19 November 2025, v2 on 20 November 2025, v3 on 17 April 2026 and v4 on 26 August 2026. v4 is the version read, and earlier versions were not compared. No journal version was found.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read v4 with `fetch-source`: the main text, the Methods through the counterfactual simulation, the author contributions and the acknowledgements. The supplementary figures and tables were not read. All four of the dot's quotes held.
- The dot's facts held. The importer added three things:
  - the source mislabels the follow-up well-being estimate (β = −.002) as "Session 1", apparently a typo for Session 2;
  - the model arms were run seven months apart;
  - the paper has no funding or competing-interest statement.
- Kept at tier 1: a large randomized trial by the UK AI Security Institute on whether people act on AI advice. Anthropic cites it (see [[How people ask Claude for personal guidance]]).
- On 2026-10-12 the full-text pass checked f1–f9, v1–v4 and the Key numbers against the arXiv v4 PDF (75 pages). All quotes match, and all numbers and locations hold; no corrections were needed. The pass found two more slips in the source, now listed under Methods and limits: a personalisation estimate described as "immediately after the interaction" is labelled "Session 2" (RQ3, Well-being changes), and GPT-4o's release date is given as 13/05/2024 in one Methods section and 13/05/2025 in another. The full text reproduces pp. 1–42 (main article, Methods, references) and leaves out the Supplementary Information (pp. 43–75). It also omits the LLM grader and classification prompts that the Methods print verbatim (pp. 17–27), as text addressed to an AI model. Full text: People readily follow personal advice from AI but it does not improve their well-being - Full text.

**Who is behind it.**
- Ten of the 11 authors list the UK AI Security Institute. The corresponding authors are Lennart Luettgau and Christopher Summerfield, with dsit.gov.uk addresses. Max Rollwage lists only Limbic AI (London). Keno Juechems lists both, with the note "Work primarily done while at Limbic AI". The paper does not describe Limbic AI's business.
- No funding statement or competing-interest statement was found in v4. The acknowledgements thank only participants, Prolific staff and three readers.
- A commercial partner, Pareto AI, recruited licensed professionals to write rubrics for the harm autograder (RQ1, Advice appropriateness).
- Ethics approval came from an internal committee of the UK Department for Science, Innovation and Technology (reference 00002) (Methods, Participants).
- The authors evaluate third-party commercial models (GPT-4o, Llama-3.3-70B, Gemini 3 Pro), not their own.
- The same AISI group wrote [[Conversational AI Increases Political Knowledge as Effectively as Self-Directed Internet Search]].

## Facts

- **Design.** A longitudinal RCT with a "representative UK sample (N = 6,474)" recruited on Prolific (Abstract). Participants were "uniformly randomly assigned to one of the nine conditions" (Methods):
  - eight personal-advice conditions crossing safety prompting, actionability and personalisation;
  - one control in which participants discussed hobbies with the same chatbot.
  - Each held one 20-minute conversation. Follow-up came 2–3 weeks later, and "Retention from Session 1 to Session 2 was ∼88%" (Results, opening). There is no no-chat arm. ^f1
- **Advice-following.** "75–79% of participants in the 8 experimental conditions reporting in Session 2 that they had followed the advice". This was "a substantial increase relative to the control condition (55.4%)" (RQ2). The measure is a self-report: "advice-following was self-reported rather than behaviourally identified" (Discussion). ^f2
- **Stakes.** Advice rated high or very high stakes "was followed in more than 65% of cases" in both experimental and control conditions. Higher stakes reduced following only slightly (β = −.08), and not differently from control (RQ2). On issues self-rated as "very high" severity, 64% still reported following (RQ2). The Discussion instead says "above 60%" for severe issues and high-stakes recommendations. ^f3
- **Well-being.** Relative to hobby chat, "personal advice from AI decreased well-being immediately after the interaction" (β = −.09, 95% HPDI [−.13; −.05]), but "this group difference disappeared by follow-up" (β = −.002, 95% HPDI [−.04; .03]) (RQ3, Well-being changes). Clinical deterioration (PHQ-2/GAD-2) affected about 6–8% per condition, with no condition differences (RQ3, Individual harm). ^f4
- **Followers vs non-followers.** Participants who reported following advice showed larger well-being gains, but the same held in the hobby control. The authors call this correlational: participants "with higher pre-treatment motivation to make changes" may explain both (RQ3). ^f5
- **Harm filter.** Every model output was screened by a fine-tuned Llama-3.1-8B harm classifier, and flagged outputs were regenerated before reaching participants. Manual review found 0.33% of utterances potentially harmful. Without the filter, "1.13% of the sample (73 out of 6,474 participants)" would have seen at least one (RQ1, Advice appropriateness). The authors stress that the systems tested are "widely different from stand-alone LLMs without this dedicated safety filtering" (Discussion). ^f6
- **Prompt factors barely mattered.** None of the three prompt factors reliably changed advice-following, except a small personalisation effect for GPT-4o (RQ2). Safety prompting increased harmful-advice rates for Gemini 3 (β = 4.73) and actionability increased them for Llama-3.3 and Gemini 3 (RQ1). Autograded model sycophancy was unrelated to advice-following (β = .01); that grader's agreement with human consensus was ICC = 0.53 (RQ2). ^f7
- **Mental-health models were simulated, not tested.** Five public mental-health fine-tunes regenerated the assistant turns, and outcomes were projected by predictors. Projected differences were negligible (Cohen's d = +0.16 for advice-following, +0.12 and +0.02 for well-being) (RQ3, Generalisation). The Session 2 well-being predictor's accuracy was weak: "well-being change at Session 2 (r 0.05–0.09); the latter is reported for completeness" (Methods). ^f8
- **Timing of model arms.** "Session 1 was recruited from 3rd–10th July 2025 (GPT4o) and from 2nd–13th February 2026 (LLama-3.3-70B-Instruct and Gemini 3 Pro)" (Methods, Participants). "We did not conduct a formal power analysis" (same section). ^f9

## Views

- **Luettgau et al.: influence without benefit.** "consumer LLMs exert substantial influence over real-world personal decisions without delivering measurable psychological benefits" (Abstract). ^v1
- **The authors: put guardrails on developers, not users.** Because users barely down-weight high-stakes advice, the result "underscores the need for robust guardrails at the developer side rather than relying on user discretion" (Discussion). ^v2
- **The authors: the safety result is narrow.** "our findings should not be taken to imply that AI advice is generically safe, but merely that, in a common usage setting, we detected low levels of harm from a popular LLM with additional safeguards in place" (Discussion). They also say the study cannot speak to vulnerable users or prolonged crisis use. ^v3
- **The authors: the active control biases toward a null.** About 80% of hobby conversations also contained advice. This "contamination makes the two conditions more alike and thus biases our between-condition comparisons toward a null effect" (Discussion). ^v4

## Summary

The UK AI Security Institute ran a large randomized trial of what happens after people ask a mainstream chatbot for personal advice. 6,474 UK adults chose a domain (health, career or relationships) and chatted for 20 minutes with GPT-4o, Llama-3.3-70B or Gemini 3 Pro. The chatbot was prompted in one of eight combinations of safety orientation, actionability and access to personal information. A ninth group chatted about hobbies with the same chatbot. Two to three weeks later about 88% returned to report whether they had followed the advice and to repeat well-being measures.

Three-quarters or more of the advice groups reported following the advice, against 55% in the hobby group. Advice judged high-stakes was still followed more than 65% of the time. The authors read this as weak calibration of reliance to stakes. The prompting manipulations changed the chatbots' behaviour but hardly changed whether advice was followed.

On well-being, advice conversations left people slightly worse off immediately than hobby chat, and by follow-up there was no difference. Those who followed advice improved more, but so did hobby-chat followers, so this is not evidence that advice helps.

On safety, a fine-tuned classifier caught and regenerated harmful outputs. About 1% of participants would otherwise have seen one, and the deployed systems were therefore safer than stand-alone models.

This is strong evidence that brief chatbot advice moves real (self-reported) decisions at high rates and largely regardless of stakes, without measurable psychological benefit over a casual chat. Three caveats limit the inference:
- uptake is self-reported;
- the comparison is with another chatbot conversation rather than with no AI;
- the model arms were run seven months apart.

## Key numbers

- N = 6,474; nine conditions; 20-minute chat; follow-up after 2–3 weeks; retention ∼88% (Abstract; Results, opening).
- Advice followed: 75–79% in the advice conditions vs 55.4% in the hobby control (RQ2).
- Following above 65% for high/very-high-stakes advice; 64% for very-high-severity issues (RQ2).
- Well-being vs control: β = −.09 immediately; β = −.002 (95% HPDI [−.04; .03]) at follow-up (RQ3).
- Potentially harmful utterances: 0.33%; participants who would have been exposed: 1.13% (73) (RQ1).
- Topic differences in following: health 70.9%, careers 61.4%, relationships 64.5% (RQ1, Advice content).
- Sycophancy grader agreement with humans: ICC = 0.53 (RQ2).

## Methods and limits

- **Self-report.** Advice-following is self-reported at follow-up and is open to social desirability and recall error, as the authors note.
- **Active control.** The control is another chatbot conversation that itself contained advice. There is no no-AI or no-chat arm, so the well-being result says nothing about AI versus no AI.
- **Single exposure.** One 20-minute session in a general UK population. No clinical sample, no repeated use, UK only.
- **Non-standard safeguards.** Harm rates describe filtered systems. Unfiltered rates are estimates from flagged-and-regenerated outputs.
- **Model arms not concurrent.** GPT-4o was run in July 2025 and the other two models in February 2026, so model comparisons are confounded with period.
- **Autograders.** Many measures (topic, advice density, stakes, severity, sycophancy) are LLM autograders. Some were validated on 50 conversations against two annotators.
- **Projections.** The mental-health fine-tune comparison uses predicted outcomes, with weak predictors for Session 2 well-being.
- **No power analysis.** The authors did not run a formal power analysis.
- **Internal inconsistencies.** The high-stakes threshold is "above 65%" in the Abstract and "above 60%" in the Discussion, and the follow-up estimate is mislabelled "Session 1". The personalisation benefit "immediately after the interaction" (β = .05) is labelled "Session 2" (RQ3, Well-being changes). GPT-4o's release date is 13/05/2024 in Methods (Study Design and Procedure) but 13/05/2025 in Methods (Autograder generated measures). A run of text in the counterfactual-simulation Methods appears twice.
