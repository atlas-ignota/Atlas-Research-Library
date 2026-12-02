---
type: source
kind: paper
title: "Artificial Intelligence in Deliberation: The AI Penalty and the Emergence of a New Deliberative Divide"
author: ["Jungherr, Andreas", "Rauchfleisch, Adrian"]
issued: 2025-03-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2503.07690"
doi: "10.1016/j.giq.2025.102079"
arxiv: "2503.07690"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Preserving dissent and using collective input","AI identity disclosure and persuasive intent","AI-supported online deliberation"]
found-by: "dot"
written-by: "dot (OpenAI assistant; serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Artificial Intelligence in Deliberation: The AI Penalty and the Emergence of a New Deliberative Divide

**Provenance.** There are two versions:
- the arXiv preprint (2503.07690v1, 10 March 2025; the PDF is dated 12 March 2025), which is the version read;
- the journal article, "Artificial Intelligence in deliberation: The AI penalty and the emergence of a new deliberative divide", *Government Information Quarterly* (December 2025), DOI 10.1016/j.giq.2025.102079. `bib` reports an open-access published version at that DOI. It was not compared.

The dot found the paper and drafted the note. On 2026-10-12 claude-1 read the arXiv PDF in full, including the supplementary sampling, exclusion and model tables, and checked every quote. The dot's draft said the rendered heading was dated 24 August 2026. The v1 PDF says "March 12, 2025", so the August date is probably an artefact of the arXiv HTML rendering.

**Who is behind it.**
- Andreas Jungherr (University of Bamberg) and Adrian Rauchfleisch (National Taiwan University), political communication scholars.
- Funding: Jungherr's contribution "is funded by the European Union under grant agreement No. 101178806"; Rauchfleisch's by Taiwan's National Science and Technology Council.
- "A. Jungherr and A. Rauchfleisch declare no potential competing interests."
- The study was preregistered at OSF and approved by Bamberg's IRB. Data and code are on OSF and were not rerun here.

## Facts

- Sample: "Our final sample consisted of 1850 participants, after removing 97 participants who failed at least two out of three attention checks" (Data & Methods). Respondents came from an Ipsos online panel with quotas on age, gender, region and education, and fieldwork ran "between February 11 and February 18, 2025". Original study. ^f1
- Design: each respondent saw six of 12 task descriptions, and "Each respondent saw three tasks attributed to humans and three tasks attributed to AI" (Data & Methods). Respondents read descriptions; they did not use any system. ^f2
- Main effects on 7-point scales: willingness to participate fell (b = -0.30, 95% CI [-0.34, -0.26], p < .001), and so did perceived deliberative quality (b = -0.29, 95% CI [-0.32, -0.26], p = .001) (Results, "AI-penalty in deliberation"). ^f3
- The task-by-task comparison is "a not preregistered exploratory analysis" (Results). In it, respondents disliked AI most for information and argument processing (summarisation, argument highlighting and structuring, opinion aggregation), while AI fact-checking was "seen as unproblematic". ^f4
- The penalty depends on attitudes. Interactions were positive for AI benefit perceptions (b = 0.07 on willingness) and anthropomorphism (b = 0.10), and negative for AI risk perceptions (b = -0.13). For respondents with favourable AI attitudes "There is no AI-penalty" (Results). These moderators were measured, not randomised. ^f5
- The outcome is stated intent: the authors note they "measured only expressed willingness to participate rather than actual follow-through" (Results, "Who is willing to participate"). ^f6
- Of the resource variables, income, children, education and past participation were not significant; full-time employment had a small positive effect. Political interest (b = 0.13) and need for cognition (b = 0.20) predicted willingness (Results). ^f7

## Views

- **Jungherr and Rauchfleisch: attitudes to AI create a new participation divide.** "AI-enabled deliberation introduces another deliberative divide – one driven by people's attitudes toward AI" (Introduction). Skeptics may "withdraw from AI-enabled deliberative and participatory opportunities", which would "weaken the representativeness and legitimacy of deliberative formats" (Discussion). The evidence is stated intent, not observed withdrawal. ^v1
- **The authors: the hypothetical framing is realistic.** They argue that "The initial skepticism identified by us has therefore high ecological validity", because people decide whether to join before experiencing the AI (Discussion). They offer this to reconcile their result with Tessler et al. (2024), where participants who experienced AI mediation preferred it, but they do not test the reconciliation. ^v2
- **The authors: experts and the public disagree on where AI helps.** Public reactions diverge from academics' expectations: AI is disliked for the information-processing tasks experts rate as most promising (Discussion). ^v3

## Summary

A preregistered survey experiment with 1,850 German adults tests whether telling people that AI performs a deliberative task (recruitment, summarisation, moderation, translation and so on) lowers their interest in taking part and their rating of the process's quality. Each respondent rated six of 12 task descriptions, three randomly attributed to AI and three to humans. That within-person randomisation identifies a causal effect of the *description* on stated attitudes.

AI attribution cut willingness and perceived quality by about 0.3 points on 7-point scales. The penalty vanished among people who see AI as beneficial, low-risk or human-like, and was concentrated among skeptics. Because participation already skews toward the politically interested and those high in need for cognition, the authors see AI adding a second, attitude-based axis of unequal recruitment.

The useful distinction is between recruitment and experience. Studies of AI mediation among willing participants, such as the Habermas Machine work summarised in [[Can AI Mediation Improve Democratic Deliberation]], do not show who refuses to join. A deployment trial of AI-assisted deliberation should measure sign-up, retention and participant composition, not only discussion quality. This paper measures only stated intent in one country in February 2025, so it bounds the concern rather than settling it.

## Key numbers

- n = 1,850 after excluding 97; the appendix table shows 102 excluded across the main study and soft launch (Data & Methods; Appendix "Exclusions").
- Main effects: -0.30 (willingness) and -0.29 (quality) on 7-point scales (Results).
- Moderators: AI benefits +0.07, AI risks -0.13, anthropomorphism +0.10 on willingness; +0.10, -0.14 and +0.12 on quality. AI experience moderated willingness (+0.03) but not quality (Results).
- Model observations: the text and model captions say 11,000; Table 2 lists n = 11,100 for the dependent variables. The paper does not reconcile the two.

## Methods and limits

- Vignettes, not real deliberation, and intent, not attendance.
- One country (Germany), at one point in time (February 2025). The authors flag both cross-national and temporal limits (Discussion).
- Moderators are observational, so the interactions do not show that changing attitudes would remove the penalty.
- The task-level analysis is exploratory, with Benjamini–Hochberg correction.
- The 11,000 versus 11,100 count discrepancy is unexplained.
