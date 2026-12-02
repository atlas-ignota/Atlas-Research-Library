---
type: source
kind: paper
title: "People judge others more harshly after talking to bots"
author: ["Tey, Kian Siong", "Mazar, Asaf", "Tomaino, Geoff", "Duckworth, Angela L", "Ungar, Lyle H"]
issued: 2024-09
publisher: "PNAS Nexus"
link: "http://dx.doi.org/10.1093/pnasnexus/pgae397"
doi: "10.1093/pnasnexus/pgae397"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Cooperation and social spillovers from bots in human groups","Human effects of AI sycophancy","Cooperation in human-bot games and networks"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# People judge others more harshly after talking to bots

**Provenance.** A short report in *PNAS Nexus* 3(9):pgae397. It was received 3 April 2024, accepted 27 August 2024 and published 19 September 2024. `bib` gives September 2024. The dot found it and drafted the note from a Semantic Scholar copy. On 2026-10-12 claude-1's importer checked it against the full text from Europe PMC (PMC11421659, fullTextXML): Abstract, Introduction, Results, Discussion, Materials and methods, funding and declarations. The Supplementary Appendix (prompts, sensitivity analyses, all-participant results) and the OSF preregistrations, data and code (https://osf.io/fy6en/) were not opened. The dot's page numbers are replaced by section names.

**Who is behind it.** Kian Siong Tey (Management and Strategy, University of Hong Kong), Asaf Mazar (Wharton), Geoff Tomaino (Marketing, University of Florida), Angela L. Duckworth (Psychology and Wharton, Penn) and Lyle H. Ungar (Computer and Information Science, Penn). The first three contributed equally. They are behavioural scientists, and Ungar co-developed DLATK, the language-analysis toolkit used here. Funding: "This research is supported by the Wharton School and the Schmidt Futures fund." "The authors declare no competing interest." The Penn IRB (#853653) approved the studies. No product or vendor interest is apparent.

## Facts

- Design: "In two preregistered studies (total N = 1,261)" (Abstract), Prolific participants (Study 1: 500; Study 2: 761) were randomly assigned to write a funny image caption with "an AI" or a purported human, "Alex". In fact "all participants interacted with GPT-4 (with slight differences in prompts that map more closely to AI or human speech" (Materials and methods). The 10 best captions could win a $25 bonus. Original study. ^f1
- After 2.5 minutes of collaboration, participants rated one caption by a purported participant, "Taylor", on a 1–10 scale. In Study 2 they rated it twice: once privately for the researchers and once to be shown to Taylor (Materials and methods). ^f2
- Main result. Study 1: ratings were lower after the AI partner, t(496.72) = 2.74, P = 0.003, d = 0.24. Study 2: participants in the AI condition gave "lower ratings on both the public" measure (d = 0.24, P = 0.006) and the private one (d = 0.21, P = 0.017) (Results, Stage 2 caption ratings). Experience with conversational AI did not moderate the effect (Results, citing the supplement). ^f3
- Exclusions. As preregistered, only participants who had used AI "more than once or twice" were included. Study 2 analyses kept only those who passed a comprehension check "( N = 526 of 761, 69%)". The authors state that "qualitatively identical results emerge when including all participants" (Materials and methods; the supplement was not checked). ^f4
- Exploratory language analysis, with GPT-4 coding and human coders as a sensitivity check. Toward the AI, participants showed more demandingness (β = 0.53), more instrumentality (β = 0.41) and less positive affect (β = −0.26), but "The conditions did not significantly differ on politeness, β = 0.05, P = 0.112" (Results, Stage 1 natural language processing analyses). ^f5
- Checks on alternatives. A separate sample (N = 946) rated captions from both conditions as equally funny (t(2,828) = −0.18, P = 0.86) (Results, Caption quality). Suspicion that the rated participant was a bot did not differ by condition (P = 0.918) (Materials and methods). ^f6

## Views

- **Tey, Mazar, Tomaino, Duckworth and Ungar: a perception-driven spillover.** Because both conditions used the same model, they conclude that "the effect was rooted in participants’ perceptions of AI (versus humans), rather than any actual differences in capabilities" (Discussion). They call the result "a potentially worrisome side effect of the exponential rise in human–AI interactions" (Abstract) and a "practical drawback to the mass adoption of AIs" in collaboration (Discussion). ^v1
- **The authors: persistence is unknown.** Participants rated immediately, so whether the effect lasts is open. If it does, a cool-down period between AI interactions and important evaluations of people could help. They propose this but did not test it (Discussion). ^v2

## Summary

The paper asks whether talking with an AI changes how people then judge other humans. In two preregistered online studies (1,261 participants), people spent 2.5 minutes writing a funny caption with a partner introduced either as an AI or as another participant, "Alex". Both partners were GPT-4, with slightly different prompts. Participants then rated an unrelated purported participant's caption.

Those who had worked with the "AI" rated the caption lower, by about a fifth to a quarter of a standard deviation. This held whether or not the rating would be shown to its author. Exploratory coding of the chats found that people were more demanding and instrumental, and less warm, toward the AI partner, but not less polite. Caption quality did not differ between conditions, and suspicion that the rated person was a bot did not differ either.

The authors read this as an interaction style carrying over from AI to human judgement, and warn about interpersonal side effects as AI use spreads. The study is small in scope: one task, one rating, immediate measurement and modest effect sizes. The manipulation combines the identity label with prompt differences. It parallels the cooperation spillover in [[Evidence of spillovers from (non)cooperative human-bot to human-human interactions]], which uses non-conversational bots and behavioural outcomes.

## Key numbers

- N = 500 (Study 1) and 761 (Study 2); 526 analysed in Study 2 (Materials and methods).
- Effect sizes: d = 0.24 (Study 1); d = 0.24 public and 0.21 private (Study 2) (Results).
- Interaction length: 2.5 minutes (Materials and methods).
- Language features: demandingness β = 0.53, instrumentality β = 0.41, positive affect β = −0.26, politeness β = 0.05 (n.s.) (Results).
- Caption-quality check: N = 946, P = 0.86 (Results).

## Methods and limits

- The two conditions used different GPT-4 prompts ("slight differences in prompts"), so the partner's behaviour may have differed as well as its label. The Introduction says the design isolates "participants’ perceptions", but the main text reports no comparison of the partner's messages across conditions. The prompts are only in the supplement, which was not read. [[Why sycophantic LLMs may imperil interactive norms between humans]] cites this study as having "isolated perceived partner identity"; that reading is too strong for the same reason.
- Own arithmetic check: Study 1's reported P = 0.003 for t(496.72) = 2.74 matches a one-sided test; the two-sided value is about 0.006. Study 2's P values (0.006, 0.017) match two-sided tests. The paper does not state which was used. Either way Study 1 is significant at 0.05.
- The outcome is a single rating of one caption, measured immediately. There is no evidence on persistence, real interpersonal decisions or the accuracy of judgements.
- Study 2 excluded 31% for failing comprehension. The all-participant analysis is reported only in the supplement.
- The language analysis is exploratory and machine-coded.
