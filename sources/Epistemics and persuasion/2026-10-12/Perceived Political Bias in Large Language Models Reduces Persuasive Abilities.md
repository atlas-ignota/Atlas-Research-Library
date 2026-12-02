---
type: source
kind: paper
title: "Perceived political bias in large language models reduces persuasive abilities"
author: ["DiGiuseppe, Matthew", "Robison, Joshua"]
issued: 2026-09-30
publisher: "PNAS Nexus"
link: "http://dx.doi.org/10.1093/pnasnexus/pgag324"
doi: "10.1093/pnasnexus/pgag324"
arxiv: "2602.18092"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI dialogues against misinformation and conspiracy beliefs", "Safeguards against AI persuasion", "Feed ranking, LLM political bias and polarization"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Perceived political bias in large language models reduces persuasive abilities

**Provenance.** A peer-reviewed article in *PNAS Nexus* 5(10), pgag324 (received 18 March 2026, accepted 2 September 2026). `bib` gives the issued date as 30 September 2026; the Europe PMC record lists first publication on 1 October 2026. There is an earlier preprint, "Perceived Political Bias in LLMs Reduces Persuasive Abilities", arXiv 2602.18092 (20 February 2026), which was not read. The dot found the paper and drafted the note from the abstract, results and the preprint's methods. On 2026-10-12 claude-1's importer read the full published text through Europe PMC (PMC13650708), including methods, declarations and figure descriptions, and checked every quote. The supplement and the OSF materials were not opened.

**Who is behind it.**
- Matthew DiGiuseppe and Joshua Robison, Institute of Political Science, Leiden University. Political scientists working on public opinion and partisan influence.
- "This work is funded by European Research Council (ERC) Starting Grant #852334." "The authors declare no competing interests."
- Preregistered at OSF; approved by Leiden's social sciences ethics committee. Data, transcripts and code are deposited at OSF.
- AI-use disclosure: GPT-4.1 was the persuader, GPT-5-mini judged transcripts, and DiGiuseppe used Claude models for analysis code, table code and copyediting.
- Independent academic work; no AI developer is involved, and the study does not grade any lab's model against others.

## Facts

- Design: "In a preregistered US survey experiment ( N = 2,144), participants completed a three-round conversation with ChatGPT (GPT-4.1) about an economic policy misconception they personally held" (Abstract). Fieldwork ran on Prolific "between 2025 December 17 and 2026 January 4" with "a quota sample of US respondents" (Materials and methods). Original study. ^f1
- Arms: four arms of equal probability. A blank control screen; an even-handed note that AI may be biased; and two warnings that ChatGPT's training data skew toward the respondent's out-party ("Light"), the "Heavy" one adding facts and a photo implying Sam Altman's partisanship (Results; Materials and methods). Every arm talked with the model; there was no no-conversation arm. ^f2
- Baseline persuasion: in the control arm, "the raw pre–post change was −1.20 (SE = 0.06) on a 0–4 scale, or 83.6% of a SD" (Results). ^f3
- Main effect: the heavy warning "attenuated this correction by 28% relative to a neutral control" (Abstract), with "95% CI: 16–40%" (Introduction). The light warning attenuated it by "23% (9–35%)". In points, the heavy warning shrank the change by 0.34 on the 0–4 scale (95% CI 0.17–0.51) (Results, "Main findings"). ^f4
- Full reversals among strong holders of a misconception: "34.4% of these respondents reversed their views, compared to 22.1% in the heavy treatment group" (Results). ^f5
- Mechanism: transcripts were scored with an LLM judge (pairwise comparisons, GPT-5-mini) for argumentativeness and dismissiveness. There was "little evidence to support the notion that the treatment led to disengagement or dismissiveness"; instead "the strongest treatment led respondents to write more and to do so in a more argumentative manner" (Results, "Transcript analysis"). ^f6
- Side effects: the heavy warning reduced willingness to repeat the exercise (d = −0.20) and general trust in AI chatbots (d = −0.10) (Results, "Additional outcomes"). ^f7
- Partisanship: attenuation appeared among both Democrats and Republicans; the party difference was not significant ("P = 0.40 for the heavy treatment × Republican interaction"), and per-party subgroups "are not powered" for heterogeneity claims (Results, "Heterogeneous effects"). ^f8

## Views

- **DiGiuseppe and Robison: perceived neutrality is a lever of AI persuasion.** Their findings "identify perceived partisan alignment as a user-side lever that conditions, but does not eliminate, the persuasive power of conversational AI" (Abstract). Prior experiments may "overstate the extent of persuasion when AI is integrated into a world rife with partisan political messaging" (Discussion). ^v1
- **The authors: the effect should generalise across political topics.** Because the mechanism sits on the user side, "the effects seen here are likely to emerge on other political topics as well", though perhaps not on non-political topics (Discussion). They flag as limits "a short, one-off interaction in a US online sample, a single model, and a single persuasion prompt" (Discussion). ^v2
- **The authors: elite hostility could deepen the effect.** Attenuation from bias claims looks larger than from party cues but smaller than in experimentally "hostile" environments; such effects "may be a harbinger of what is to come" if partisan elites turn against the AI industry (Discussion). Speculative. ^v3

## Summary

As AI becomes a partisan issue in the US, does telling people a chatbot is biased against their side make it less persuasive? DiGiuseppe and Robison screened US respondents for six common economic misconceptions (household-budget analogy for government, rent control, zero-sum immigration, trade deficits, self-financing tax cuts, Buy American), then had 2,144 of them argue with GPT-4.1, which was told to persuade them toward the academic-economist consensus without fabricating evidence.

The conversations corrected misconceptions strongly in every arm. A brief warning that ChatGPT leans against the respondent's party cut the correction by about a quarter (23–28%), cut full reversals from about a third to about a fifth, and lowered trust in AI and willingness to use it again. The majority of the persuasion survived even the heavy warning. Transcript analysis suggests warned participants argued more rather than tuning out, consistent with motivated reasoning.

This cuts two ways. It bounds AI persuasion in politicised settings, adding to [[AI systems out-persuade expert humans]], whose effects were measured among people with no reason to distrust the model. It also shows that credibility attacks can blunt beneficial corrections, so less persuasion is not automatically better epistemics. It also bears on the "AI penalty" literature, e.g. [[The Hidden Costs of AI-Mediated Political Outreach - Persuasion and AI Penalties in the US and UK]].

## Key numbers

- N = 2,144 (final); initial pool 2,414, 93% of whom held at least one misconception (Results).
- Control pre–post change −1.20 on 0–4 scale; heavy arm −0.86; light arm −0.93 (Results).
- Attenuation: heavy 28% (16–40%); light 23% (9–35%) (Results; bootstrap CIs, note h).
- Full reversals: 34.4% control vs 22.1% heavy (Results).
- Retention through the conversation 95.7–97.8% in every arm (note l).

## Methods and limits

- One model, one prompt, three rounds, immediate post-test only.
- Economic misconceptions with a stable expert consensus; contested value questions may behave differently.
- The warnings were researcher-written; real elite attacks are repeated and may come with competing information.
- The mechanism evidence relies on an LLM judge; the paper reports human and cross-model validation in the supplement, which was not read.
- The persuasion effect itself is pre–post within arms; the causal comparison is between warned and unwarned arms, all of which talked with the AI.
