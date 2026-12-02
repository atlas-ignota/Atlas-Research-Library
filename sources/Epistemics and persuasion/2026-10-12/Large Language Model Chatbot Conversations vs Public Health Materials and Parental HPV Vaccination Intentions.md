---
type: source
kind: paper
title: "Large Language Model Chatbot Conversations vs Public Health Materials and Parental HPV Vaccination Intentions"
author: ["Sehgal, Neil K. R.", "Rai, Sunny", "Tonneau, Manuel", "Agarwal, Anish K.", "Cappella, Joseph", "Kornides, Melanie L.", "Ungar, Lyle", "Buttenheim, Alison", "Guntuku, Sharath Chandra"]
issued: 2026-06-08
publisher: "JAMA Network Open"
link: "http://dx.doi.org/10.1001/jamanetworkopen.2026.16822"
doi: "10.1001/jamanetworkopen.2026.16822"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Durability and behavioral transfer of AI persuasion", "AI conspiracy-dialogue evidence and correction status"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Large Language Model Chatbot Conversations vs Public Health Materials and Parental HPV Vaccination Intentions: A Randomized Clinical Trial

**Provenance.** A peer-reviewed randomised clinical trial in *JAMA Network Open* (published 8 June 2026; ClinicalTrials.gov NCT07132125). The full title adds the subtitle "A Randomized Clinical Trial". The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the full text through Europe PMC (PMC13247808, `fullTextXML`), including Tables 1–3, the attrition and limitations sections and the article information, and checked every quote. The online supplements (protocol, eTables, chatbot prompts) were not read. The article's licence states: "This is an open access article distributed under the terms of the CC-BY-NC-ND License, which does not permit alteration or commercial use, including those for text and data mining, AI training, and similar technologies." Because of that notice, no full text should be made; `full-text` is set to unavailable.

**Who is behind it.** The authors are at the University of Pennsylvania (computer science, the Leonard Davis Institute, Annenberg School, nursing, emergency medicine and behavioural economics), with Manuel Tonneau also at Oxford, the World Bank and NYU. They combine NLP, health communication and vaccine-behaviour expertise. Funding: Penn Medicine Communication Research Institute, Penn Global Research and Engagement Fund, and grants R01MD018340, R01MH132401 and R37CA259210, which the article attributes to "the National Institute on Minority Health and Health Disparities". "The funders had no role in the design and conduct of the study". Conflict of interest disclosures: "None reported." The authors had no chatbot product to promote, and their headline is a null comparison against standard materials.

**Costello et al. 2024 caveat.** The introduction cites Costello, Pennycook and Rand (2024, *Science*) among studies showing LLMs can change beliefs (ref. 9). *Science* published an Editorial Expression of Concern on that paper on 11 June 2026 (Thorp; doi 10.1126/science.aej2383; bib-verified), over "inconsistencies in the application of screening criteria" (as quoted by Retraction Watch, 11 June 2026). The citation is background only.

## Facts

- Design: "In this randomized clinical trial of 1297 parents of unvaccinated children" (Key Points), recruited online in the US, Canada and the UK from 3 March to 25 May 2025 via Prolific and CloudResearch Connect, and paid about US $18 per hour (Methods). Arms: no message, country-matched government public health materials ("minimum 3-minute exposure"), or "a 3-minute interaction with an LLM chatbot (OpenAI's GPT-4o)" in a default or a shorter conversational style (Abstract). The chatbot was given each parent's top reason for not vaccinating. Original study. ^f1
- Immediate effects on intent to vaccinate within 12 months (0–100): public health materials +13.48 (d = 0.53), default chatbot +12.13 (d = 0.48), conversational chatbot +8.42 (d = 0.33), all against no message; default chatbot vs materials −1.35 (p = .56) (Table 2). ^f2
- At 45 days, under "45-Day HPV vaccine likelihood": materials vs no message 5.88 (95% CI 2.09 to 9.67, p = .002); default chatbot vs no message 3.71 (−0.05 to 7.46, p = .053); conversational chatbot 2.96 (−0.66 to 6.58, p = .11) (Table 2). ^f3
- Behaviour: "No intervention increased self-reported HPV vaccination uptake at 45 days" (Results, Follow-Up Outcomes). For the default chatbot vs no message, OR 1.72 (95% CI 0.89–3.31) (Table 3). Clicks on a vaccine-appointment link and donations to an immunisation charity did not differ either. ^f4
- Attrition: "Attrition at the immediate postintervention time point differed significantly across arms (χ2 = 14.97; P = .002)", with both chatbot arms at about half the odds of providing primary outcome data compared with no message (Results, Attrition). Observed 45-day intent data came from 893 of 1297 participants; missing outcomes were multiply imputed (Results; Statistical Analysis). ^f5
- Registration: the study was "preregistered at AsPredicted, and retrospectively registered at ClinicalTrials.gov". The primary analysis "deviated from the preregistered exclusion criteria by retaining all randomized participants in an intention-to-treat (ITT) framework" (Methods). ^f6
- Time: participants chose to spend more surplus time with the default chatbot than with the materials (123.9 vs 55.4 seconds) "despite the absence of larger or more durable effects" (Results, Secondary Outcomes). ^f7

## Views

- **Sehgal et al.: brief chatbots add little over good public health materials.** The findings "suggest that well-designed public health messaging may match or exceed the impact of short chatbot conversations for HPV vaccine promotion" (Abstract, Conclusions). Chatbots "should not blindly be used in place of established communication strategies" (Discussion). ^v1
- **The authors: attitude shifts are not the outcome that matters.** "Shifts on a continuous 0- to 100-point intention scale do not necessarily translate into meaningful behavior change; the absence of vaccination uptake effects across all arms is the more behaviorally consequential finding" (Limitations). ^v2
- **The authors: design choices explain weaker effects than earlier chatbot trials.** Compared with a US GPT-4 trial against a CDC brochure and the school-based Chinese trial ([[A vaccine chatbot intervention for parents to improve HPV vaccination uptake among middle school girls]]), this study "required equivalent minimum exposure across conditions, used existing public health materials as a strong comparator, introduced a delay between baseline and intervention assessment, and evaluated durability during 45 days" (Discussion). ^v3

## Summary

The trial tests a claim often made for AI persuasion in health: that a short, personalised chatbot conversation beats static materials. Parents of unvaccinated adolescents were randomised to nothing, to government HPV-vaccine materials read for at least three minutes, or to at least three minutes of conversation with GPT-4o prompted to address their own main hesitation.

Right after the intervention, every active arm raised stated intent to vaccinate by roughly 8 to 13 points on a 100-point scale, and the default chatbot did as well as the materials but not better. The conversational, shorter-message chatbot did worse than the materials. By 45 days only the materials still had a significant effect; the default chatbot's effect was borderline. No arm increased self-reported vaccination, clicks on an appointment link, or charity donations.

The trial is among the better-designed comparisons of AI persuasion against a strong, realistic comparator with follow-up. It shows how much of the apparent advantage of chatbots in earlier studies came from weak controls and same-session measurement. Limits: recruitment fell short of the planned sample, chatbot arms lost more participants, outcomes are self-reported, and 45 days may be too short for a vaccination to happen.

## Key numbers

- 1297 randomised: 324 no message, 325 materials, 324 default chatbot, 324 conversational chatbot (Results).
- Baseline intent 27.4 of 100 (Results).
- Immediate d: materials 0.53, default chatbot 0.48, conversational chatbot 0.33 (Table 2).
- 45 days vs no message: materials +5.88 (p = .002), default chatbot +3.71 (p = .053), conversational +2.96 (p = .11) (Table 2).
- Vaccinated by 45 days, default chatbot vs no message: OR 1.72 (0.89–3.31) (Table 3).
- Observed outcome data: 1096 immediate, 952 at 15 days, 893 at 45 days (Results).
- Chatbot output per conversation: 820.6 words (default) and 372.6 (conversational); parents wrote 63.2 words on average (Results, Intervention Fidelity).

## Methods and limits

- Online panel parents, mostly White and female, with moderate-to-high AI familiarity; not clinic patients.
- Differential attrition in chatbot arms, handled by multiple imputation under a missing-at-random assumption; non-completers were slightly more hesitant at baseline.
- The trial was registered retrospectively on ClinicalTrials.gov and changed its exclusion rule to ITT; the authors report that outcomes were not changed.
- The authors say recruitment "fell modestly short of our prespecified sample size", limiting power for rare outcomes like vaccination.
- One model (GPT-4o, November 2024 snapshot) and one prompt per arm.
