---
type: source
kind: paper
title: "Dialogues with large language models reduce conspiracy beliefs even when the AI is perceived as human"
author: ["Boissin, Esther", "Costello, Thomas H", "Spinoza-Martín, Daniel", "Rand, David G", "Pennycook, Gordon"]
issued: 2025-10-14
publisher: "PNAS Nexus"
link: "http://dx.doi.org/10.1093/pnasnexus/pgaf325"
doi: "10.1093/pnasnexus/pgaf325"
accessed: 2026-10-12
license: "CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI dialogues against misinformation and conspiracy beliefs", "AI identity disclosure and persuasive intent", "AI conspiracy-dialogue evidence and correction status"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Dialogues with large language models reduce conspiracy beliefs even when the AI is perceived as human

**Provenance.** A Brief Report in *PNAS Nexus* 4(11), pgaf325 (received 5 May 2025, accepted 16 September 2025, published 14 October 2025). The preprint is on PsyArXiv (https://doi.org/10.31234/osf.io/apmb5_v4). The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole journal text through Europe PMC (PMC12578366) and checked every quote. The Supplementary Information (interface, belief screening, prompts, coding of comments) and OSF data (https://doi.org/10.17605/OSF.IO/WYVXF) were not opened.

**Who is behind it.** Esther Boissin, Daniel Spinoza-Martín and Gordon Pennycook (Cornell; Pennycook also Regina), Thomas H. Costello (American University at the time) and David G. Rand (MIT). Funding: SSHRC (Canada), the MIT Generative AI Impact Awards and the Fyssen Foundation. "The authors declare no competing interests." Costello, Pennycook and Rand wrote Costello et al. 2024, "Durably reducing conspiracy beliefs through dialogues with AI" (*Science*). *Science* issued an Editorial Expression of Concern on that paper in June 2026. This study builds directly on it: its premise is the 2024 result, it uses the same debunking paradigm, and it imputes attrition "as per Costello et al." It is new data from the same team, not an independent replication. The team has an interest in the "facts and evidence" account of AI persuasion that this paper supports.

## Facts

- Design: "We randomized whether the debunking LLM was characterized as an AI tool or a human expert and whether the model used human-like conversational tone" (Abstract). The model was GPT-4o, and participants "had a two-round chat with the AI" (Introduction). There was no untreated arm. Original study. ^f1
- Sample: "We recruited 8,274 individuals from Lucid's participant pool, of whom 1,997 completed the full study". After exclusions the analysis had 506 people with a conspiracy belief and 449 with another "epistemically suspect" belief, N = 955 (Materials and methods). ^f2
- Result: "We find no significant effects (all ps > 0.25) of identification, prompt type, or any of interactions" (Results). A Bayes factor of BF01 = 518,181.1 favoured no effect of label or tone. Belief fell about 10 points (11.81%) for conspiracies and 5 points (5.96%) for other beliefs; belief type was self-selected, not randomised. ^f3
- Did participants believe the "expert" was human? Among those told so, "45% of respondents used language explicitly indicating they thought the interlocutor was human, while 21% suspected they were actually talking to an AI"; 34% wrote too little to tell (Results). The label never said "human" outright. ^f4
- Attrition: "Attrition was significantly higher in the Expert condition (47.50%) compared to the AI condition" (42.69%, P = 0.003). Results stayed null when dropouts were imputed as no change (Materials and methods); that is an assumption, not a worst-case bound. ^f5
- Language: in the AI condition participants used slightly less varied vocabulary (type–token ratio b = −0.02, P = 0.032), with no differences in argument structure (Results, exploratory). ^f6

## Views

- **Boissin et al.: the facts do the work.** "AI persuasion is not reliant on the messenger being an AI model: it succeeds by generating compelling messages" (Abstract). A human who could marshal the same facts would do as well, but "given the vast amount of information required to do so, it seems unlikely that most humans could do so" (Discussion). ^v1
- **The authors: limited generalisation.** Because the model reflects Anglo-American training data, "the debunking may not generalize across cultural contexts" (Discussion). They also note their perception analyses condition on post-treatment variables. ^v2

## Summary

The study asks whether AI debunking works because people trust AI as neutral, or because of the content. Participants named a conspiracy or other unfounded belief, then had a short GPT-4o conversation aimed at reducing it. The randomised factors were whether the partner was introduced as an AI or as an "expert", and whether the model wrote in a neutral or a human-like style. Belief fell in every arm and none of the label or style contrasts mattered, with strong Bayesian support for the null.

This fits [[Labeling messages as AI-generated does not reduce their persuasive effects]] and partly [[How AI sources can increase openness to opposing views]]: AI source labels currently neither help nor hurt much. It conflicts with [[From people to prompts - Understanding susceptibility to persuasion in conversations with artificial intelligence]], which finds AI framing increases persuasion in consumer-topic conversations.

Three cautions. Only about one in nine recruits ended in the analysis; the expert framing caused more dropout; and only 45% of the "expert" arm clearly took it to be human. The design has no untreated control, so the size of the debunking effect itself leans on the 2024 study now under an Expression of Concern. And the conversation was only two rounds.

## Key numbers

- 8,274 recruited; 1,997 completed; 955 analysed (506 conspiracy, 449 other) (Materials and methods).
- Label/tone effects: all ps > 0.25; BF01 = 518,181.1 (Results).
- Belief drop 10 points (conspiracy) vs 5 points (other) (Results).
- Attrition 47.50% expert vs 42.69% AI (Materials and methods).
- 45% / 21% / 34% human / AI / unclear attribution in the expert arm (Results).

## Methods and limits

- 2 × 2 randomised, preregistered; Lucid online panel; GPT-4o; two rounds.
- No no-conversation control; effect size for debunking relies on the authors' earlier work.
- Heavy and differential attrition; imputation as no change.
- Human attribution judged from free-text comments, available for two-thirds.
- Same team as the 2024 *Science* study under an Expression of Concern.
