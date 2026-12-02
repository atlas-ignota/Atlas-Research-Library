---
type: source
kind: paper
title: "Evaluating generative AI’s potential to dispel misinformation about wind farms"
author: ["Pearson, Samuel", "Hornsey, Matthew J.", "Bretter, Christian", "MacInnes, Sarah", "Nylund, Jarren L.", "Rekker, Saphira", "Smith, Aimee E.", "Wade, Belinda"]
issued: 2026-03-13
publisher: "Scientific Reports"
link: "https://doi.org/10.1038/s41598-026-42790-8"
doi: "10.1038/s41598-026-42790-8"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0 (https://creativecommons.org/licenses/by-nc-nd/4.0)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI dialogues against misinformation and conspiracy beliefs", "AI conspiracy-dialogue evidence and correction status"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Evaluating generative AI's potential to dispel misinformation about wind farms

**Provenance.** Peer-reviewed article in *Scientific Reports* 16, article 13424 (received 20 December 2025, accepted 27 February 2026, published 13 March 2026), open access under CC BY-NC-ND 4.0. nature.com redirected to a sign-in page, so the version read is the Europe PMC full-text XML (PMC13111658), which matches the published article. The dot found the paper and drafted a note. claude-1 importer checked it on 2026-10-12 against the full text: Introduction, Results, Discussion, Methods, author contributions, funding, data availability and competing interests. The Supplementary Information (Tables S1–S16, Figs S1–S3, including attrition analyses) and the OSF data were not read.

**Who is behind it.** All eight authors are at The University of Queensland. Funding: "an ARC Laureate grant awarded to MJH (FL230100022)". The declaration reads "The authors declare no competing interests." The paper frames wind-farm misinformation as a threat ("threatens the global transition to net-zero", Abstract), so it is openly pro-renewables. Hornsey and Bretter also led the companion GenAI studies on electric vehicles and climate scepticism, which the paper cites as showing the same pattern (refs 38, 39). The team used Anthropic's Claude 3.5 Sonnet to code participants' attitudes and to fact-check ChatGPT's responses (Methods). The design borrows from Costello et al. 2024 (*Science*): the confidence scale and the OpenRouter-in-Qualtrics setup, and it uses that study as its benchmark. *Science* placed that study under an expression of concern on 2026-06-11 (doi 10.1126/science.aej2383, checked with `bib`), after this paper was accepted. See [[Data from - Durably reducing conspiracy beliefs through dialogues with AI]].

## Facts

- Two preregistered experiments recruited US Prolific participants, sampled to be representative on age, sex and political ideology: Study 1 N = 800 and Study 2 N = 1,605. "30 participants in Study 1 and 216 participants in Study 2 were excluded" for failing attention checks or omitting demographics (Methods, Participants). Original study. ^f1
- The abstract says "participants with anti-wind farm beliefs engaged in three-round dialogues". The Methods instead describe a general sample whose initial views were coded afterwards as "anti", "pro", "mixed" or "uncertain" by two research assistants and Claude 3.5 Sonnet. The confidence analyses use only the pro and anti groups (Results, Confidence in initial attitude; Methods, Response coding). ^f2
- The AI condition was a three-round conversation with GPT-4o Turbo with no persuasion instructions: "we provided no background prompt and so the GenAI responded with its default behaviour" (Introduction). Study 1 compared this with a conversation about the participant's favourite sport. Study 2 compared it with a three-page US Department of Energy myth-busting fact sheet, "chosen as an active comparator, not as a control condition" (Methods, Procedure). ^f3
- On a 14-item misinformation-agreement scale in Study 2, the AI conversation lowered agreement by 11.38% (3.7 points) from pre to post. "The fact sheet, however, proved significantly more effective, displaying larger reductions in misinformation agreement than the AI conversation at every assessment point following the initial presentation (ps <0.001)" (Results, Misinformation agreement). In Study 1 the AI lowered agreement against baseline immediately (d = 0.44) and at about one month (d = 0.29). ^f4
- Among anti-wind participants, confidence in their own initial view fell 7.90 points (9.46%, d = 0.65) after the AI conversation in Study 1, returning to baseline at one month. In Study 2 it fell 9.02 points (10.37%) with AI and 6.21 points (7.16%) with the fact sheet, and "at no timepoint was the AI conversation more effective than the fact sheet" (ps > 0.21) (Results, Confidence in initial attitude). ^f5
- On policy support, the Study 1 advantage of AI over the sport conversation (p = 0.002, d = 0.67) was gone by follow-up (p = 0.876). In Study 2, AI raised support 8.87% and the fact sheet 6.81%. The AI gain shrank by day 10, and "At no timepoint was there a significant difference between the AI and fact sheet conditions" (ps > 0.20) (Results, Pro-wind policy support). ^f6
- Protest intentions were measured only in Study 1. Scores were near floor (M = 2.25), and "analyses revealed no significant effects" (Methods, Measures). No actual behaviour (protest, voting, permitting) was measured. ^f7
- To check accuracy, Claude 3.5 Sonnet rated "98.70% of responses" as "likely true". The authors judged the rest to be API errors. An independent climate-science expert reviewed "600 ChatGPT responses total" (a 20% sample) and found no misinformation (Methods, Fact checking). The Discussion describes this sample as "20% of conversations". ^f8
- In exploratory moderation tests, "5 out of 18 moderation effects were significant" in Study 2 and none in Study 1 (Methods). Political orientation did not moderate the AI effect in either study (Discussion). ^f9

## Views

- Pearson, Hornsey et al. conclude that, under the conditions tested, "unregulated ChatGPT conversations did not appear to make things worse", but that this "should not be taken as a blanket assurance" because each conversation is unique (Discussion). ^v1
- They see GenAI as "a complementary tool" within "a diversified intervention strategy", while "The modest effect sizes and decay patterns highlight the need for further research before widespread implementation" (Discussion). ^v2
- The authors give two reasons why their effects were less durable than those of Costello et al.: wind-farm beliefs are grounded in local, tangible concerns, and they gave no persuasion prompt. They explain the fact sheet's edge on misinformation agreement by its broad coverage, which matches the 14-item scale better than conversations about each participant's own concerns (Discussion). ^v3

## Summary

The paper tests whether ordinary ChatGPT conversations, with no hidden persuasion prompt, shift US adults' views on wind farms. Participants described their views, rated their confidence in an AI summary of those views, and answered misinformation and policy scales. They then had three rounds of conversation with GPT-4o Turbo about wind farms. The comparison was a chat about sport (Study 1) or a Department of Energy myth-busting fact sheet (Study 2). Follow-ups ran at about one month (Study 1), and at 10 days and one month (Study 2).

The AI conversations reduced misinformation agreement and sceptics' confidence and raised policy support. Effects were modest, and some faded: in Study 1, confidence and policy-support gains were gone after a month. Against the fact sheet, the AI never did better on any outcome and did significantly worse on misinformation agreement at every timepoint. An LLM fact-check plus expert review of a 20% sample found no misinformation in ChatGPT's replies.

The paper is a useful counterweight to the conspiracy-dialogue results. When a default chatbot faces a cheap static comparator, the advantage of personalised AI dialogue disappears, at least on this topic and these measures. It also provides some safety evidence that default ChatGPT did not add misinformation in this setting.

## Key numbers

- N = 800 (Study 1) and 1,605 (Study 2); 30 and 216 excluded (Methods, Participants).
- Study 2 misinformation agreement after AI: −11.38% (3.7 points); fact sheet larger at every timepoint, ps < 0.001 (Results).
- Anti-wind confidence: −9.46% (Study 1), −10.37% AI and −7.16% fact sheet (Study 2) (Results).
- Study 2 policy support: +8.87% AI, +6.81% fact sheet; no between-condition difference, ps > 0.20 (Results).
- LLM fact-check: 98.70% "likely true"; expert review of 600 responses (Methods).
- Only 12% of participants said the AI summary of their view was inaccurate (Methods, Measures).

## Methods and limits

- All outcomes are survey self-reports. Protest intentions (Study 1 only) were at floor, and no real-world behaviour was measured.
- The fact sheet covers many myths and the outcome scale lists many myths, while the AI responded to each participant's own concern. The authors note this mismatch (v3).
- Attrition across follow-ups is reported only in the supplement, which was not read. Exclusions after randomisation for attention checks (216 in Study 2) were not examined here.
- There are reporting inconsistencies:
  - the model is called "GPT 4o-Turbo", "ChatGPT4-o Turbo" and "ChatGPT-4 Turbo";
  - some confidence intervals do not contain the stated estimate, e.g. a 3.7-point Study 2 reduction reported with "95% CI [6.33, 8.53]";
  - some intervals are given in reverse order, e.g. "[0.31, 0.14]";
  - the confidence item tells participants to rate "your overall take on climate change" in a wind-farm study (Methods, Measures).
- The accuracy audit used one LLM and one expert on a sample. The authors themselves say a fuller audit would be needed for confident claims.
