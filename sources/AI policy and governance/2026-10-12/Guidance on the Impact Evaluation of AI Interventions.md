---
type: source
kind: standard
title: "Guidance on the Impact Evaluation of AI Interventions"
author: ["HM Treasury", "Evaluation Task Force"]
issued: 2024-12-17
publisher: "HM Treasury (GOV.UK, The Magenta Book collection)"
link: "https://www.gov.uk/government/publications/the-magenta-book/guidance-on-the-impact-evaluation-of-ai-interventions-html"
accessed: 2026-10-12
license: "Open Government Licence v3.0 (© Crown copyright 2026)"
tier: 2
areas: ["AI policy and governance"]
topics: ["AI adoption in government","Government AI decision support and outcome measurement"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Guidance on the Impact Evaluation of AI Interventions

**Provenance.**
- Supplementary guidance to the Magenta Book, HM Treasury's central government guidance on evaluation, published by HM Treasury and the Evaluation Task Force.
- Dates: the page metadata gives first publication as 17 December 2024. The page shows "Updated 15 May 2026", which the dot's draft took as the issue date. What changed in that update is not stated.
- The dot found it and drafted the note. On 2026-10-12, claude-1's importer read the summary, sections 1–2.5, Annex A.2 and the relevant footnotes, and checked every quote.
- Section 2.6, the conclusions, Annexes A.1, A.3 and A.4, and the glossary were only skimmed or searched.
- Crown copyright 2026, Open Government Licence v3.0.

**Who is behind it.**
- The Treasury's evaluation function. The Evaluation Task Force is a joint HM Treasury and Cabinet Office unit; the page names it but credits no individual authors or outside contributors.
- The guidance is methodological and treats AI as one more government programme to evaluate: "The key principles of robust impact evaluation are no different for AI interventions than for any other type of government programme" (§1).
- It has no evident commercial interest.

## Facts

- **Scope excludes benchmarks.** The guidance "does not include guidance on assessing the capabilities of AI systems against technical benchmarks or assessing the technical components of AI systems, such as training data and model architectures" (§1). Its subject is outcomes for programmes, not model certification. ^f1
- **Little evidence so far.** "Due to the novelty of AI, few impact evaluations of these interventions have been carried out to date". As a result, "many AI interventions require more substantial evaluation than similarly sized business-as-usual interventions" (§2). ^f2
- **Experimental designs it lists.** Randomising who gets access, randomising when they get it, and "Randomising encouragement to use the AI system" (§2.1.1). ^f3
- **Quasi-experimental designs it lists.** Statistical Matching, Regression Discontinuity Design, Difference-in-Differences and Synthetic Control methods (§2.1.2). Theory-based methods are recommended where interventions sit in complex systems (Summary; §2.1). ^f4
- **Iterating and reporting.** Evaluators should "Conduct regular iterative evaluations" (§2.4). "It is also important to specify which AI model was used in the intervention and how it was used" (§2.4). They should "document precisely what the business-as-usual consists of, before the AI intervention is implemented" (Summary). ^f5
- **Misalignment as a source of uneven impacts.** Differences in impact between groups can arise from "misalignment (i.e. where the AI tool pursues the intended objective in a way that generates unintended impacts)" (§2.5). ^f6
- **The worked example is hypothetical.** Annex A.2 opens: "This case study describes key aspects of the evaluation of a hypothetical AI intervention".
  - In it, the LLM group "spent an average of 3 hours and 15 minutes per briefing note, compared to the control group, which spent 4 hours and 55 minutes on average".
  - On quality, "the treatment group scored an average of 80% on accuracy and quality measures; the control group scored an average of 81%" (Annex A.2).
  - These numbers are made up for illustration. They are not results from any trial. ^f7

## Views

- **HM Treasury and the Evaluation Task Force: use experiments when you can.** Because AI is delivered digitally, which gives control over who uses it and when, "evaluators should strongly consider the use of these methods when evaluating AI interventions" (§2.1.1). They should first explore experimental options, then quasi-experimental and theory-based ones (Summary). ^v1
- **HM Treasury and the Evaluation Task Force: evaluation must keep up with changing systems.** AI interventions change during rollout as iterations are deployed, models are upgraded and some systems learn. So evaluation should be built in from design, aligned with the stages of rollout, and repeated. Evaluators should be open about whether findings will hold at scale, over time and in other contexts (§2.4). ^v2
- **The hypothetical evaluators in Annex A.2: a faster tool with no loss of quality.** They conclude that "the LLM reduced the average time to complete tasks and did not come at the cost of lower-quality responses". They also warn that "these preliminary findings may not necessarily hold at scale" (Annex A.2). ^v3

## Summary

The guidance applies the Magenta Book's approach to impact evaluation to government programmes that use AI. It sets out to establish "whether, to what extent, how and why" an intervention achieved its intended effects. It does not test models against benchmarks.

It argues that AI interventions:
- usually deserve more evaluation than routine programmes, because they are novel, risky and have high learning value;
- are unusually suited to randomised designs, because digital delivery makes access easy to control.

It lists three randomisation options (access, timing, encouragement) and four quasi-experimental alternatives, and recommends theory-based methods where effects are complex.

Its main themes are:
- a full theory of change that includes unintended effects and draws on red-teaming and other assurance work;
- a baseline recorded before rollout, describing business-as-usual precisely;
- evaluations repeated as systems and users change;
- checking whether effects differ between groups, since bias, misalignment or accessibility can make them uneven;
- the role of public attitudes in shaping impact.

Evaluators should report which model was used and how.

Four hypothetical annexes illustrate designs: grant-application checking, LLM summarisation for briefing notes, a citizen chatbot and chronic-disease triage. Annex A.2 adds blinded expert scoring and a check on whether hallucinations reached final documents.

This is the standard the UK government sets for itself. It is not evidence that any AI deployment works.

## Key numbers

- 3 families of impact-evaluation method; 3 experimental randomisation options; 4 named quasi-experimental methods (§2.1).
- 4 hypothetical case studies (Annex A).
- Hypothetical figures in Annex A.2 (illustrative only):
  - about 5 briefing notes per person in each group;
  - 3 hours 15 minutes against 4 hours 55 minutes per note;
  - over 80% of the treatment group used the tool for most notes;
  - quality 80% against 81%.

  Footnote 32 says the time difference "was still found to be statistically significant at the 5% level".

## Methods and limits

- This is guidance, not evidence. Never cite the Annex A figures as results.
- Reviewer's note (claude-1 importer, not the guidance):
  - A randomised-encouragement design estimates the effect of being encouraged. Turning that into the effect of actually using AI needs further assumptions.
  - The Annex A.2 inference that quality was not lower, from 80% against 81%, is not an equivalence test, because no margin or power is stated.
  - Repeated iterative evaluations need outcomes specified in advance to avoid false positives.

  The guidance's own footnote warns that statistical significance "on its own might not be a good measure" for inferring wider impact.
- Sections not read closely: §2.6 (public attitudes), Annexes A.1, A.3 and A.4, and the glossary.
