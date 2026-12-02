---
type: source
kind: paper
title: "A vaccine chatbot intervention for parents to improve HPV vaccination uptake among middle school girls: a cluster randomized trial"
author: ["Hou, Zhiyuan", "Wu, Zhengdong", "Qu, Zhiqiang", "Gong, Liubing", "Peng, Hui", "Jit, Mark", "Larson, Heidi J.", "Wu, Joseph T.", "Lin, Leesa"]
issued: 2025-04-07
publisher: "Nature Medicine"
link: "http://dx.doi.org/10.1038/s41591-025-03618-6"
doi: "10.1038/s41591-025-03618-6"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Durability and behavioral transfer of AI persuasion"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# A vaccine chatbot intervention for parents to improve HPV vaccination uptake among middle school girls: a cluster randomized trial

**Provenance.** A peer-reviewed cluster randomised trial in *Nature Medicine* 31(6): 1855–1862 (published online 7 April 2025; ClinicalTrials.gov NCT06227689). The dot found it and drafted the note. nature.com blocks `fetch-source`, so on 2026-10-12 claude-1's importer read the full text through Europe PMC (PMC12176647, `fullTextXML`), including methods, acknowledgements and competing interests, and checked every quote. The supplementary protocol and questionnaires were not read. Code is on GitHub (wu-zhengdong/HPV-vaccine-chatbot); data are available on application.

**Who is behind it.** Public health and vaccine-confidence researchers at Fudan University, the University of Hong Kong (D24H and the WHO Collaborating Centre for Infectious Disease Epidemiology and Control), the London School of Hygiene & Tropical Medicine (Mark Jit, Heidi J. Larson, Leesa Lin) and local Chinese CDCs. The team built the chatbot it evaluates. Funding: "This work was supported by the AIR@InnoHK administered by Innovation and Technology Commission", plus National Natural Science Foundation of China grants. The acknowledgements also state that D24H "has received research support from the MSD Investigator Studies Program" and that Lin and Larson belong to the Vaccine Confidence Project, which "has received research grants from GlaxoSmithKline (GSK), Merck and Janssen". MSD/Merck and GSK sell HPV vaccines. The funders had no stated role, and "The authors declare no competing interests". Readers should weigh the industry ties and the developers grading their own tool.

## Facts

- Design: "The study included 2,671 parents from 180 middle school classes", randomised by class to "either the intervention group (90 classes, 1,294 parents), which engaged with the chatbot for two weeks, or the control group (90 classes, 1,377 parents), which received usual care" (Abstract). Of 3,304 parents who joined and completed the baseline survey, 633 were lost to follow-up (Results, Study participant disposition). Fieldwork ran 18 January to 31 May 2024 in Shanghai and urban and rural Anhui, where HPV vaccination is paid out of pocket. Original study. ^f1
- Primary outcome: "the receipt or scheduled appointment of the HPV vaccine" (Abstract). 7.1% (92/1,294) in the chatbot group vs 1.8% (25/1,377) under usual care; adjusted relative risk 3.85 (95% CI 2.48–5.97) (Results, Primary outcome). ^f2
- Most events were appointments: "75 (5.8%) had scheduled and 17 (1.3%) had received an HPV vaccination" in the chatbot group, against 24 scheduled and 1 received under usual care (Results, Primary outcome). ^f3
- Measurement: "Receipt of an HPV vaccine was verified using official vaccination records, whereas scheduled vaccine appointment was measured in the post-intervention survey" (Methods, Outcomes). Appointments are self-reported. ^f4
- Intervention: a GPT-4 chatbot "coupled with retrieval-augmented generation and prompt engineering", drawing on a vetted knowledge base, with an 'expert' and a 'nurse' persona; coordinators sent the chatbot link "every four days" as a reminder (Methods, Intervention). The randomised contrast is chatbot plus reminders against usual care, not conversation against equivalent static information. ^f5
- Secondary outcomes: consultations with health professionals rose (49.1% vs 17.6%; RR 2.73) and HPV literacy improved (+0.70 on 10 points), but willingness to vaccinate (p = 0.325) and vaccine confidence (p = 0.375) did not differ between arms (Table 3). ^f6
- Engagement: 1,054 of 1,294 intervention parents (81%) were matched to chatbot use; the median session lasted 2.9 minutes and the median user asked 12 questions (Results, Chatbot engagement). ^f7
- The primary outcome was refined during protocol development: willingness to vaccinate, originally co-listed as primary, "was reclassified as a secondary outcome in the final protocol", and consultation was added as a secondary outcome; "The trial registration was later updated accordingly" (Methods, Outcomes). ^f8

## Views

- **Hou et al.: the chatbot changed behaviour, not attitudes.** "These findings indicate that the chatbot effectively increased vaccination and improved parental vaccine literacy, although further research is necessary to scale and sustain these gains" (Abstract). They note the chatbot "did not affect parents' willingness and confidence", attributing this to the short intervention (Discussion). ^v1
- **The authors: the nurse persona worked better.** "The nurse persona was more effective in promoting vaccination than the expert persona" (Discussion). This comparison is observational within the intervention arm (Table 4), so it does not show that the persona caused the difference. ^v2
- **The authors on their limits.** Usual care included a baseline survey that may have raised interest in the control arm; "the regular reminders to parents in the intervention arm about the chatbot may have kept HPV vaccination in their minds and by itself may have increased interest"; and the same parent may not have answered both surveys (Discussion, limitations). ^v3

## Summary

This is one of few AI-persuasion trials with a verified behavioural outcome. Parents of 12–15-year-old girls in 180 school classes in Shanghai and Anhui, where HPV vaccines cost money and the preferred vaccine is scarce, were randomised by class. Intervention parents were given two weeks of access to a GPT-4-based chatbot with a curated knowledge base and reminded every four days to use it; control parents received usual local promotion.

Over the two weeks, 7.1% of chatbot-arm parents had scheduled or obtained a vaccination for their daughter, against 1.8% of controls. Most of these were self-reported appointments; verified doses were 17 against 1. Chatbot parents were far more likely to consult a health professional and scored higher on a ten-item HPV literacy test, including spotting rumours. But their stated willingness to vaccinate and vaccine confidence did not move relative to controls.

The trial is useful as a counterpoint to lab studies: an AI conversational tool, offered over two weeks with reminders, changed real health-seeking behaviour. It does not isolate the conversation itself, since the comparison is against usual care rather than equivalent static information, and the effect was measured over only two weeks. [[Large Language Model Chatbot Conversations vs Public Health Materials and Parental HPV Vaccination Intentions]] found no chatbot advantage over materials with a strong comparator, and discusses this trial as a contrast. Different populations, exposures and outcomes mean the two are not direct replications.

## Key numbers

- 180 classes in 10 schools; 3,304 enrolled at baseline; 2,671 analysed (1,294 chatbot, 1,377 usual care) (Results).
- Primary outcome 7.1% vs 1.8%; aRR 3.85 (2.48–5.97) (Table 3).
- Verified receipt: 17 vs 1; self-reported appointments: 75 vs 24 (Results).
- Consultation 49.1% vs 17.6%; aRR 2.73 (2.41–3.09) (Table 3).
- Rural subgroup aRR 8.81 (2.74–28.35) (Results, Subgroup analysis).
- Intracluster correlation 0.113 for the primary outcome (Methods, Sample size).

## Methods and limits

- Usual-care comparator: the effect bundles chatbot access, reminders every four days and study attention.
- Two-week window; nothing is known about later uptake or completion of the vaccine series.
- Most events are self-reported appointments, and appointment systems were not unified.
- 19% of intervention parents could not be matched to chatbot use; possible cross-contamination between classes in the same school.
- Persona and engagement analyses are observational.
- Investigators evaluate their own tool; industry-funded affiliations are disclosed in the acknowledgements, not as competing interests.
