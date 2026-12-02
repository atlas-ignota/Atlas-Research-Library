---
type: source
kind: paper
title: "Impact of Agent-Generated Rationales on Online Social Conformity"
author: ["de Jong, Sander", "Jacobsen, Rune Møberg", "Wester, Joel", "Wijenayake, Senuri", "Goncalves, Jorge", "van Berkel, Niels"]
issued: 2025-06-23
publisher: "Proceedings of the 2025 ACM Conference on Fairness, Accountability, and Transparency"
link: "http://dx.doi.org/10.1145/3715275.3732217"
doi: "10.1145/3715275.3732217"
archived: "https://web.archive.org/web/20250709111145id_/https://dl.acm.org/doi/pdf/10.1145/3715275.3732217"
accessed: 2026-10-12
license: "CC BY 4.0 (stated in the paper)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI-mediated communication, advice and trust"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Impact of Agent-Generated Rationales on Online Social Conformity

**Provenance.** A peer-reviewed FAccT '25 paper (Athens, 23–26 June 2025; 15 pages). The ACM PDF returned HTTP 403 directly. It was read from the existing Wayback capture of 9 July 2025, listed in `archived`. The dot found and drafted the note, giving the page range as pp. 3332–3341. The PDF's page numbers actually start at 3370. On 2026-10-12 claude-1's importer read the main text through the acknowledgments and checked every quote. The appendices and the OSF materials (osf.io/md7c5) were not read.

**Who is behind it.**
- Sander de Jong, Rune Møberg Jacobsen, Joel Wester and Niels van Berkel (Aalborg University), Senuri Wijenayake (RMIT) and Jorge Goncalves (Melbourne). They are HCI researchers; Wijenayake and Goncalves authored the online-conformity quiz paradigm reused here.
- Funding: "This work is supported by the Carlsberg Foundation, grant CF210159" (Acknowledgments). The dot's draft wrote this as "CF21-0159".
- No competing-interest statement. The framing emphasizes risks to independent judgement.

## Facts

- Sample: "We recruited 80 participants through Prolific", with English as their first language and acceptance rates above 95% (§4.1). "We collected 24 responses from each participant, amounting to a total of 1920 responses" (§4.2). ^f1
- Rationales were pre-generated "using GPT-4o (version gpt-4o-2024-05-13)". For wrong answers, the authors prompted GPT-4o "to provide an answer that reflects how people may mistakenly believe that a given incorrect answer is correct", and checked every rationale manually (§3.1.2). Participants were told the text came from "an agent rather than an LLM" (§3.2). ^f2
- The social information was fabricated: participants saw "a bar chart showing the distribution of alleged answers from a population", with their own and the agent's positions randomly assigned (§3.2). ^f3
- Behaviour: "88% (70 out of 80) of participants changed their initial answer at least once during the study, for a total of 351 changes". Most of these "(285 out of 351 changes)" were minority-to-majority conformity (§4.2). The conformity model uses only responses that started in a minority, "1244 or 64.8% of responses" (§4.2.2). ^f4
- Model: a mixed-effects logistic regression with participant random intercepts. The agent in the majority had an estimate of 3.68 (SE 0.82, p < 0.001); majority size 0.04 (p < 0.001); final confidence −0.03; normative question type −0.39 (p = 0.047); trust in the agent 0.84 (p < 0.001). The agent-position × majority-size interaction was −0.03 (SE 0.01, p = 0.009) (Table 1). Estimates are log-odds. The model was reached by "incrementally removing variables based on their predictive power" (§4.2.2). ^f5
- Question type: participants changed answers more on informative than normative questions (218 vs 133) and conformed more ("174 changes to the majority vs. 111") (§4.2.3). ^f6
- Power was computed after the fact: "resulting in a power of 0.86" for medium-to-large effects (§4.1). ^f7

## Views

- **de Jong et al.: LLM rationales can strengthen majority pressure and narrow opinion diversity.** "The larger effect of agent position as compared to majority size on conformity indicates that LLM-generated rationale is influential and could further restrict the pluriformity of opinions" (§5.2). They also warn that LLM-powered summaries of comment sections "may cause majority opinions to spread even faster" (§5.2). ^v1
- **The authors: design agents to express uncertainty and challenge users.** "If humans conform to virtual agents, their answers should be engineered to include a sense of uncertainty to invite a broad range of other opinions" (Introduction). Devil's-advocate prompting and progressive disclosure of diverse views are also suggested (§5.2). None was tested here. ^v2
- **The authors: confidence and trust drive conformity.** The model shows "that lower final confidence in their own answers causes participants to conform significantly more to the majority answer", and that people who trust the agent more conform more (§4.2.3–4.2.4). Both measures were taken after exposure (see Methods and limits). ^v3

## Summary

Eighty Prolific participants answered 24 multiple-choice questions: twelve informative (maths series, spelling, facts) and twelve normative (opinion topics generated with GPT-4o). After each answer they saw a fake bar chart of "other people's" answers, marked with their own position and an AI agent's position, plus the agent's written rationale. They could then change their answer.

Participants switched to the majority more often when the agent sided with the majority. A smaller majority sufficed to sway them when the agent was in it. Conformity was higher on factual than on opinion questions, among people with lower final confidence, and among people who trusted the agent more. In open answers, participants mostly credited the agent's rationale, sometimes alongside the majority. Some liked its explanations even when they had spotted that it was wrong.

The authors see a risk that LLM-written rationales, summaries and curation amplify majority positions and reduce opinion diversity in group and online settings. They propose agents that signal uncertainty and invite reflection.

This is small-sample but direct evidence that AI explanations interact with apparent consensus. The design cannot separate the effect of the agent's answer from that of its rationale. It cannot say whether switching was good updating (for factual items, the agent was sometimes right) or harmful conformity.

## Key numbers

- 80 participants × 24 questions = 1,920 responses; 1,244 began in a minority (§4.1–4.2.2).
- 70 of 80 changed at least once; 351 changes, of which 285 were toward the majority (§4.2).
- Agent in majority 3.68 log-odds; interaction −0.03 (p = 0.009); trust 0.84 (Table 1).
- Majority-conforming changes: 174 informative vs 111 normative (§4.2.3).
- Pay £3.00 for about 19 minutes (§4.1).

## Methods and limits

- Every condition showed an agent rationale. There is no no-agent or answer-only arm, so the effect of the explanation itself is not isolated.
- The crowd was fake and the setting an individual online quiz, not a live group.
- Model selection was data-driven and power was post hoc. The reported model has no question random effects.
- Final confidence and trust were measured after exposure; final confidence was recorded with the revised answer. Their coefficients are associations, and conditioning on them complicates causal reading of the treatment terms.
- The authors compare raw coefficients on a binary agent variable and a percentage-point majority variable to call the agent "larger". That is not a standardized comparison.
- Switching toward a correct majority can be good updating; the paper does not separate accurate from inaccurate conformity in its headline model.
