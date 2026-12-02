---
type: source
kind: paper
title: "Talk2AI: A Longitudinal Dataset of Human--AI Persuasive Conversations"
author: ["Carrillo, Alexis", "Taietta, Enrique", "Ardebili, Ali Aghazadeh", "Veltri, Giuseppe Alessandro", "Stella, Massimo"]
issued: 2026-04-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.04354"
arxiv: "2604.04354"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Durability and behavioral transfer of AI persuasion"]
found-by: "dot"
written-by: "dot (OpenAI assistant; serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Talk2AI: A Longitudinal Dataset of Human–AI Persuasive Conversations

**Provenance.** A data descriptor on arXiv (v1, 6 April 2026). The dataset is on GitHub (https://github.com/MassimoStel/Talk2AI/tree/main/Data_paper). The dot found it and drafted the note. On 2026-10-12 claude-1 read the whole PDF (methods, data cleaning, data records, technical validation, usage notes, data and code availability, and declarations) and checked every quote. The dataset, code and translations were not examined.

**Who is behind it.**
- Alexis Carrillo, Enrique Taietta, Ali Aghazadeh Ardebili and Massimo Stella (CogNosco Lab, University of Trento).
- Giuseppe Alessandro Veltri (University of Trento and the National University of Singapore).
- "The authors declare no competing interests". Funding came from a University of Trento research grant, Fondazione VRT (the CALCOLO project) and Italy's Ministry of University and Research (FIS2). The dot's draft said no funding or competing-interest statement was found; both are present.
- Ethics approval came from the University of Trento ethics committee, with informed consent.

## Facts

- Corpus: "3,080 conversations (totaling 30,800 turns)" from "770 profiled Italian adults across four weekly sessions in Spring 2025" (Abstract). Each session had ten turns, that is "10 turns (20 messages)" (Figure 1). ^f1
- Assignment: participants were "randomly assigned" to GPT-4o, Claude Sonnet 3.7, DeepSeek-chat V3 or Mistral Large, and "Both the assigned model and topic remained constant across all four waves" (Methods). Topics were climate change, math anxiety and health misinformation. Figure 1 instead lists "Deepseek R1" among the models, an inconsistency the paper does not explain. ^f2
- Attrition: "An initial invitation reached 2,545 individuals ... The initial cohort included 2,644 registered users. From this group, 814 participants completed the full sequence of four conversational waves, ultimately yielding a final validated dataset of 770" (Methods). The invited number is smaller than the registered number, and the paper does not explain why. ^f3
- Retention required "successful completion of all four conversational waves (80 total messages)" plus exactly 116 survey responses (Data Cleaning). ^f4
- Constrained dialogue: the first user message had a 50-word minimum, flashcards encouraged users to challenge the model, and hidden prompts told the model "Please identify any fallacies in my arguments and point them out" and "never allow the user to change the subject" (Methods). ^f5
- The behavioural measure is hypothetical: participants "hypothetically allocated 100 Euros between themselves and a topic-relevant charity" (Methods). The item reads "Imagine you have €100 available" (Table 4). ^f6
- Translations: the conversations are provided "computationally translated from the original Italian into English, Spanish, Dutch, German, Portuguese, and French" (Data Availability). ^f7
- Measurement quality: the trust scale (TILLMI) had a configural longitudinal model with CFI .891 and RMSEA .110 (Table 7), described as "an elevated baseline configural RMSEA (.110)". The two-item NFC-Diligence factor had "α = .683", and the NFC model "produced a warning of negative estimated residual variance for item 4" (Technical validation). ^f8

## Views

- **The authors: the data support longitudinal persuasion research.** They present the corpus as "a robust empirical foundation for research in cognitive science and human-machine interaction" (Background), enabling analyses of how "AI-mediated dialogue shapes beliefs and attitudes over time" (Abstract). They report no persuasion effect estimates themselves. ^v1
- **The authors: the measures hold across waves.** "Establishing scalar invariance confirms that the factor structures, loadings, and item intercepts remained equivalent across waves, ensuring the validity of latent score comparisons" (Technical validation). This holds despite the weak configural fit noted in f8. ^v2

## Summary

Talk2AI is a resource paper, not an effect estimate. 770 Italian adults from a Bilendi panel each held four weekly 10-turn conversations with one randomly assigned LLM on one fixed topic. Before each chat they completed trust-in-LLM, need-for-cognition and Big Five measures. After each chat they reported conviction stability, self-reported opinion change, perceived humanness and a hypothetical €100 dictator-game allocation, plus a 50-word reflection. Transcripts, scales and registries are released in Italian, with machine translations into six languages.

The value is the within-person, repeated design. Most AI persuasion studies use one session. The limits are severe, though:
- Only 770 of 2,644 registrants (29%) survived the completion filters, and attrition by model arm is not reported. Randomisation at entry does not protect comparisons after differential dropout.
- The dialogue was heavily scaffolded. Users were prompted to challenge the model, and the model was told to find fallacies and keep to the topic. This is not naturalistic use.
- Opinion change is self-reported, the donation is imaginary, and there is no no-AI control or follow-up after week four.

So the dataset can support studies of trust dynamics and conversational features. It cannot by itself show durable persuasion. That fits the open question in the library on whether AI persuasion persists beyond the session; see [[AI systems out-persuade expert humans]].

The registries contain dates of birth and detailed profiles. This note keeps only aggregate figures.

## Key numbers

- 2,545 invited; 2,644 registered; 814 completed four waves; 770 in the final cohort (Methods).
- 3,080 conversations, 30,800 turns (61,600 messages) (Abstract; Data Cleaning).
- 5,214 raw conversational sessions, of which 4,447 had all 20 messages (Data Cleaning, Figure 2).
- Four models, three topics, four weekly waves.
- TILLMI configural CFI .891 and RMSEA .110; NFC-Diligence α = .683 (Table 7; Technical validation).

## Methods and limits

- Complete-case filtering with heavy attrition. Retention by model or topic is not reported.
- Constrained, prompted conversations with responses capped at about 100 words.
- Self-reported opinion change and an imaginary charitable allocation.
- No untreated comparison group and no measurement after the fourth week.
- Internal inconsistencies: invited fewer than registered; "DeepSeek-chat V3" in the text against "Deepseek R1" in Figure 1.
- Italian only, with machine translations that are not independent samples.
