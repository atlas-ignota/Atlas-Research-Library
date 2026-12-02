---
type: "source"
kind: "paper"
title: "A Hybrid Chatbot to Promote Pneumococcal Vaccination Among Older Adults"
author: ["Wang, Zixin","Chen, Siyu","Poon, Josiah","Han, Soyeon Caren","Ye, Danhua","Yu, Fuk-yuen","Fang, Yuan","Ni, Zhao","Wong, Martin C. S.","Mo, Phoenix K. H."]
issued: "2025-10-08"
publisher: "JAMA Network Open"
link: "https://doi.org/10.1001/jamanetworkopen.2025.35813"
doi: "10.1001/jamanetworkopen.2025.35813"
accessed: "2026-10-18"
license: "CC BY 4.0"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Durability and behavioral transfer of AI persuasion"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A Hybrid Chatbot to Promote Pneumococcal Vaccination Among Older Adults

**Provenance.** Published randomized clinical trial; found by following the behavioural-trial leads in Sehgal et al.'s HPV-vaccine article. Read the Europe PMC JATS main article and frontmatter Article Information. DOI-helper title matches the article; the displayed subtitle is "A Randomized Clinical Trial". Supplementary technical material and protocol were not inspected.

**Who is behind it.** Zixin Wang and colleagues combine public-health, behavioural and computing expertise; the lead investigator is at the Chinese University of Hong Kong. Hong Kong's Health and Medical Research Fund supported the work and is reported to have had no role in design, analysis or publication. Zhao Ni disclosed Gilead Sciences and Rita and Alex Hillman Foundation grants outside this work; no other disclosures were reported. The team developed and evaluated its intervention.

## Facts

- "374 individuals" were randomized, 187 per arm, in Hong Kong; the trial ran May 2023–November 2024 (Results; Methods, Study Design). Original trial of smartphone-using adults aged at least 65 without prior pneumococcal vaccination. (As reported 2025-10-08.) ^f1
- Intervention delivery was repeated: "4 monthly sessions at month 0, 1, 2, and 3" (Methods, Stage of Change and Standard Intervention Groups). Original schedule. Tailored content, stage assessment, action planning and real-time Q&A were bundled; controls received standard videos on the same schedule. (As reported 2025-10-08.) ^f2
- The AI component retrieved vetted answers: "using keyword matching"; questions outside the database "were answered by project staff later" (Methods, intervention groups). Original system description in 2023–2024. This is not demonstrated generative LLM counseling. (As reported 2025-10-08.) ^f3
- Outcome verification required "an image of their PV receipt"; "all of them provided receipts for verification" refers to the 55 intervention and 35 control participants reported vaccinated (Methods, Study Outcomes; Results). Original vaccination outcome, not an appointment or intention. (As reported 2025-10-08.) ^f4
- Reported ITT uptake was "29.4% vs 18.7%"; RR 1.57 [1.08, 2.28], P=.01 (Results; Table 2). At T1; original result. The prose and the table's vaccination row both confirm arm alignment. (As reported 2025-10-08.) ^f5
- Timing needs care: Methods defines T1 as "12 months after completion of the intervention", whereas the Abstract calls the primary endpoint "at month 12" (Study Outcomes; Abstract). Original publication wording, accessed 2026-10-18. The main text and table repeat the former; do not silently treat this as 12 months after baseline. (As reported 2025-10-08.) ^f6
- T1 attrition was "16.6% and 13.4%" in intervention and control arms (Results); missing outcomes were multiply imputed under a missing-at-random assumption (Statistical Analysis). At T1; original report. (As reported 2025-10-08.) ^f7

## Views

- Wang et al. suggest the effect may reflect "additive or synergetic effects" of tailored content and immediate Q&A (Discussion). They acknowledge they did not test Q&A alone. No component-specific confidence estimate or causal mediation result is offered. ^v1

## Summary

This is a delayed, receipt-verified health-action trial with an active communication comparator. Older adults received four monthly sessions through WhatsApp. Both groups saw physician-presented vaccine information; the experimental package adapted content to readiness, provided planning/location support, and immediately answered database-covered questions. Staff answered questions beyond the database and questions from controls later.

At the final assessment, 55 versus 35 people had received vaccination and all produced receipts. The reported ITT proportions were 29.4% versus 18.7%. This is stronger evidence of an actual action than a change in willingness. It also combines multiple treatment components and contains no isolated generative-AI contrast.

The article's timing is easy to misreport. Its Abstract says month 12, while Methods, Results and the table describe assessment 12 months after intervention completion. The schedule of four sessions should be kept separate from those endpoint descriptions. A cumulative vaccination endpoint can record doses obtained during or shortly after treatment; it does not establish that the persuasive effect remained equally strong until the assessment date. Nor does the article clearly establish that all chatbot access ended after the final scheduled session.

Selection of smartphone users, underrepresentation of people over 75, roughly 15% attrition, imputation assumptions and content/Q&A bundling limit transport. The study nevertheless contributes a credible completed-action measure and a useful active comparator.

## Key numbers

- 374 randomized; 187 per arm; sessions months 0–3 (f1–f2).
- 55 versus 35 verified vaccinations; reported ITT uptake 29.4% versus 18.7%, RR 1.57 [1.08, 2.28] (Results/Table 2; f4–f5).
- T1 attrition 16.6% versus 13.4%; endpoint wording differs between Abstract and main text (f6–f7).

## Methods and limits

- Parallel randomized trial; assessors/analysts blinded; active standard-content control, multiply imputed ITT analysis.
- Tailoring, action planning and response latency change together. Keyword retrieval and human escalation should not be relabeled an LLM effect.
- Receipt verification supports completed behaviour; cumulative uptake does not date all events or establish an enduring psychological state.
- Exact T1 clock and availability after scheduled sessions should be checked against the protocol before calculating time since treatment ended.
