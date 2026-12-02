---
type: source
kind: paper
title: "Voice Can Help and Hurt AI Empathy: How Context Shapes the Effects of Vocal Delivery"
author: ["Wenger, Joshua D.", "Cameron, C. Daryl", "Mogavi, Reza H.", "Inzlicht, Michael"]
issued: 2026-08-27
publisher: "Technology, Mind, and Behavior (in press; author manuscript)"
link: "https://michaelinzlicht.com/publications/articles-chapters/2026/8/27/voice-can-help-and-hurt-ai-empathy"
accessed: 2026-10-12
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI-mediated communication, advice and trust"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Voice Can Help and Hurt AI Empathy: How Context Shapes the Effects of Vocal Delivery

**Provenance.**
- An accepted author manuscript, marked "In press at Technology, Mind, and Behavior". It is hosted as a PDF on Michael Inzlicht's website: https://michael-inzlicht.squarespace.com/s/Voice-Can-Help-and-Hurt-AI-Empathy.pdf.
- The `issued` date is the date the manuscript was posted on the author's publications page ("August 27, 2026"), not a journal publication date. No DOI or journal version was found.
- Data, code, materials and preregistrations are at https://osf.io/bvrjs/.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the abstract, introduction, Study 1 method, Studies 4a and 4b in full, the general discussion, limitations and conclusion, and checked every quote. Page numbers are the manuscript's.
- Not read: the results of Studies 1–3 in detail, and the supplement.

**Who is behind it.**
- Joshua D. Wenger and C. Daryl Cameron (Psychology and Rock Ethics Institute, Penn State), and Reza H. Mogavi and Michael Inzlicht (University of Toronto; Schwartz Reisman Institute; Inzlicht also at Rotman). They are empathy and AI-empathy researchers.
- Funding: an NSF Graduate Research Fellowship (DGE1255832), the Penn State Rock Ethics Institute and the Consortium on Moral Decision-Making. "The authors have no conflicts of interest to disclose" (p. 2).
- Voices came from Hume AI's text-to-speech. The paper describes Hume as built by affective scientists; no relationship with Hume is stated.
- The authors used Claude Sonnet 5 for a grammar and spelling check (p. 2).
- Inzlicht also co-authored [[The Social Sycophancy Scale - A psychometrically validated measure of sycophancy]].

## Facts

- Scope: "Across five studies (N = 1,584)" (Abstract).
  - Studies 1–3 used pre-recorded single-turn empathy messages from human or AI sources, in text or voice.
  - Studies 4a and 4b used live multi-turn chats with an AI only.
  - Study 1 used 399 undergraduates (p. 9). Studies 4a and 4b used Prolific samples of 195 and 197 (p. 44). ^f1
- Pre-recorded contexts: "vocal delivery reduced perceptions of quality and experiences of feeling heard for both human and AI empathizers, though the reduction was stronger for AI" (Abstract). In Study 3, letting people first choose human empathy removed the penalty for human voices but not for AI voices (Abstract). ^f2
- Live chat design (Studies 4a and 4b):
  - "Participants were instructed to interact with the chatbot for at least five minutes, but told that this conversation could be extended up to eight minutes if they wished" (p. 44).
  - "All responses were generated with ChatGPT-5.2", and the voice condition used Hume AI's Octave 2 text-to-speech with 10 voices (p. 45).
  - Each participant discussed a situation from their own life. ^f3
- Confound and fix: "Study 4a technically confounds the mode of expression effect for input (i.e., participant messages) and output (i.e., AI messages)". In Study 4b, both conditions typed, and only the AI's output mode varied (p. 45). ^f4
- Results (p. 49; Table 5, p. 50–51):
  - In Study 4a voice was rated more empathetic than text "(mean = 0.29, 90% CI [0.03, 0.57])", and feeling heard was 0.38 [0.04, 0.72].
  - In Study 4b, the cleaner test, the estimates were 0.16 [−0.12, 0.43] for empathy and 0.24 [−0.11, 0.58] for feeling heard.
  - These are Bayesian posterior means with 90% credible intervals.
  - The Study 4b comparisons were "pre-registered as research questions rather than confirmatory hypotheses" (footnote 11). ^f5
- Uncanniness: in the live chats the difference between voice and text in uncanniness was small and uncertain (Study 4a mean = 0.15, 90% CI [−0.16, 0.46]), so it did not mediate (p. 52–53). ^f6
- Data handling: during Study 4b collection, a Hume API failure on 24 July 2026 left 17 voice-condition participants without AI replies. They were excluded before analysis and replaced with 17 new voice-condition participants (footnote 10, p. 44). ^f7

## Views

- **Wenger et al.: context decides.** "whether voice helps or hurts AI empathy critically depends on the interaction context" (Abstract). Single, asynchronous voice messages backfire, especially from AI. Live, multi-turn, personally relevant voice chat removes the penalty and in Study 4a reverses it. ^v1
- **The authors: uncanniness explains the asynchronous penalty.** "there is something particularly uncanny about AI voices under asynchronous" interaction contexts, and uncanniness mediated the empathy penalty in those settings (General Discussion, p. 56–57). They offer other possible factors too, such as the intimacy of a stranger's voice and processing effort. ^v2
- **The authors: matched modes may matter.** "It could be possible that the mutuality of the matched modes of expression is important" for the voice advantage, since it was weaker when users typed to a speaking AI (p. 54). They flag as a limitation that "all human empathy came from human strangers" (p. 58). ^v3

## Summary

As voice companions spread, this paper asks whether hearing empathy (rather than reading it) makes AI support feel better or worse.

In three studies with pre-recorded responses to imagined or chosen situations, spoken empathy was rated lower than the same words in text, for both human and AI senders and more so for AI. AI voices also felt more uncanny, and uncanniness partly explained the drop. When participants first chose a human empathiser, human voices gained, but AI voices still lost.

In two live studies, participants talked for five to eight minutes about a real personal situation with a GPT-5.2 chatbot that replied in text or in a Hume voice. Here the penalty disappeared. When participants also spoke (Study 4a), voice was rated somewhat more empathetic and made people feel more heard. When they typed to a speaking bot (Study 4b), the advantage was smaller and uncertain. Voice users also chatted longer in Study 4a.

The relevant point is that voice can make AI emotional support feel better in immersive, companion-like use. That is the setting where sycophancy and dependence concerns are greatest. The evidence is immediate self-report after one short chat, from a single vendor stack, with modest samples.

## Key numbers

- 5 studies, N = 1,584 (Abstract).
- Study 4a N = 195; Study 4b N = 197 (p. 44).
- Live chats of 5–8 minutes. Study 4a voice users talked about 47 seconds longer than text users; in Study 4b the difference was about 14 seconds and uncertain (p. 47–48).
- Study 4a voice vs text: empathy +0.29 [0.03, 0.57]; feeling heard +0.38 [0.04, 0.72]. Study 4b: +0.16 [−0.12, 0.43]; +0.24 [−0.11, 0.58] (Table 5).
- 17 voice-condition participants replaced after an API failure in Study 4b (footnote 10).

## Methods and limits

- Outcomes are immediate self-ratings after a single short session; nothing on later well-being, reliance or belief change.
- The live studies have no human comparison and use one model (GPT-5.2) and one TTS vendor (Hume).
- Study 4a confounds input and output modality; the cleaner Study 4b is inconclusive.
- The contrast between the pre-recorded and live studies varies several things at once: length, interactivity, personal relevance, sample (students vs Prolific) and model.
- Bayesian 90% credible intervals; Study 4b tests were exploratory research questions.
