---
type: "source"
kind: "paper"
title: "A behaviourally informed chatbot increases vaccination rates in Argentina more than a one-way reminder"
author: ["Brown, Dan","Barrera, Adelaida","Ibañez, Lucas","Budassi, Iván","Murphy, Bridie","Shrestha, Pujen","Salomon-Ballada, Sebastian","Kriscovich, Jorge","Torrente, Fernando"]
issued: "2024-10-18"
publisher: "Nature Human Behaviour"
link: "https://doi.org/10.1038/s41562-024-01985-7"
doi: "10.1038/s41562-024-01985-7"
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

# A behaviourally informed chatbot increases vaccination rates in Argentina more than a one-way reminder

**Provenance.** Published preregistered field experiment, found by following Brown et al. in Wong et al.'s vaccine-chatbot trial. Read the publisher's full HTML and the matching Europe PMC JATS article; bibliographic fields verified with the DOI helper. Main article read; supplements and participant-level data were not inspected. This is a menu-based WhatsApp chatbot, not an open-ended LLM experiment.

**Who is behind it.** Behavioural Insights Team researchers worked with Argentina's federal government, the Chaco Ministry of Health, ECOM and INECO. The Vaccine Confidence Fund funded the project; the paper says funders had no role in design, analysis or publication. Authors disclose employment by the implementing and government organizations. They evaluate their own intervention, with a strong administrative outcome rather than a vendor claim about intentions.

## Facts

- The trial randomized adults already partly vaccinated: "249,705 participants" and "one third of the sample (83,235 participants)" per arm (Introduction). At the September 2022 launch; original trial. Arms were chatbot, a one-way WhatsApp reminder and no message. (As reported 2024-10-18.) ^f1
- The outcome required an actual dose: "whether the individual got their next dose of the COVID-19 vaccine within a four-week period" (Introduction). As of the 2022 trial; original measurement using Ministry of Health NOMIVAC records, not self-reported intention or an appointment. Methods define 28 days beginning the day after enrolment. (As reported 2024-10-18.) ^f2
- The chatbot-control contrast was a "1.56 percentage point increase" with a 95% interval of 1.36–1.77 points; the chatbot-reminder contrast was "0.99 percentage points" with interval 0.83–1.17 (Results, first two subsections). At four weeks; original adjusted estimates, both P<.001. These values are checked in prose, not inferred from a flattened table. (As reported 2024-10-18.) ^f3
- Absolute action counts were "1,882 individuals in the chatbot group" vaccinated, "1,300 more than in the control group" (Results). At four weeks; original record-linked counts. The control rate was "0.70%" (Results, low-demand subsection), so the relative tripling starts from a low base. (As reported 2024-10-18.) ^f4
- The interface offered constrained choices: "choosing an answer from a set menu of options" (Introduction, chatbot design). Eligibility, centre lookup, planning, a reminder and directions were bundled. As of 2022; original design. (As reported 2024-10-18.) ^f5
- The population and intended mechanism exclude a strong belief-conversion inference: "It was not designed to address vaccine hesitancy or anti-vaccination attitudes" (Discussion). At trial enrolment everyone had already received at least one dose. Original eligibility and intervention description. (As reported 2024-10-18.) ^f6

## Views

- Brown et al. argue that reducing practical friction through interactive support can improve health-service uptake. They explicitly say, "we cannot test which of these aspects drove the effect" (Results): two-way interaction and behavioural functionalities change together. The mechanism is proposed, not experimentally separated. ^v1

## Summary

This unusually large field experiment measures completed vaccination outside a paid conversation. People eligible for a further COVID-19 dose received either a menu-based WhatsApp chatbot, one reminder, or no message. Government vaccination records supply outcomes for all randomized participants. The chatbot raised uptake by 1.56 percentage points over no contact and 0.99 points over a one-way reminder during the ensuing four weeks. The large relative effect reflects the control group's 0.70% uptake.

The intervention joined personalized eligibility information, a vaccination-centre locator, implementation planning, a reminder and directions. Consequently, the experiment evaluates a service-navigation package. It does not identify persuasive language as the active ingredient, test an LLM, or show that resistant people changed their beliefs. It also does not estimate a decay curve after a single conversation. Vaccination is a consequential completed action, but its accumulation over a month cannot establish how long an underlying attitude effect lasts.

The comparison with a real one-way reminder, administrative verification, unpaid participants and high coverage of the eligible administrative sample make this useful behavioural evidence. Generalization is constrained by the already-vaccinated sample, local health-system conditions, menu interface and bundled design.

## Key numbers

- 249,705 randomized; 83,235 per arm (Introduction).
- Four-week dose uptake: chatbot vs control +1.56 points [1.36, 1.77]; vs reminder +0.99 [0.83, 1.17] (Results; Facts f2–f3).
- 1,882 chatbot-arm vaccinations; 1,300 more than control; control uptake 0.70% (Results; f4).

## Methods and limits

- Individual randomization stratified by previous dose count; adjusted logistic intention-to-treat analysis and Benjamini–Hochberg correction for three comparisons.
- No participant payment. Both treatment receipt and response are imperfect; assignment effects include nonengagers.
- Dose uptake is observed over 28 days, not repeated measures of an enduring preference. Later relapse is inapplicable to a dose already received.
- No isolated estimate for interactivity, persuasion, reminders, planning or generative AI.
