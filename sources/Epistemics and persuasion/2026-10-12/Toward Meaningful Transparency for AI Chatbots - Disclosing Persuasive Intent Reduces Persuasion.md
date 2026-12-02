---
type: source
kind: paper
title: "Toward Meaningful Transparency for AI Chatbots: Disclosing Persuasive Intent Reduces Persuasion"
author: ["Rauchfleisch, Adrian", "Jungherr, Andreas"]
issued: 2026-08-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.11794"
arxiv: "2608.11794"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 1
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["AI identity disclosure and persuasive intent"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Toward Meaningful Transparency for AI Chatbots: Disclosing Persuasive Intent Reduces Persuasion

**Provenance.** An arXiv preprint (v1, 12 August 2026; the PDF's title page is dated 13 August 2026), not yet peer reviewed. The dot found it and drafted the note; its draft gave the manuscript date as 24 August, which is not in the PDF. On 2026-10-12 claude-1's importer read the arXiv PDF: the 8-page main text, acknowledgements and data statement, and the supplementary sections on sample, screening, attrition and fact-checking (SI A and D). Remaining SI sections were skimmed. The preregistration and OSF data and code were not opened. The arXiv listing gives a CC BY 4.0 licence and "30 pages including Supplementary Information". The paper is also cited in Cody Sumter's member notes ("Loss of self-determination"; "PER - Persuasion & epistemics"), outside the library.

**Who is behind it.** Adrian Rauchfleisch (Distinguished Professor, Graduate Institute of Journalism, National Taiwan University) and Andreas Jungherr (Chair for Political Science, Digital Transformation, University of Bamberg, and Director at the Bavarian Research Institute for Digital Transformation, bidt). Both are political-communication researchers; the library holds two other papers by them ([[Artificial Intelligence in Deliberation - The AI Penalty and the Emergence of a New Deliberative Divide]], [[Beyond Killer Robots - General AI Attitudes and Public Support for Military AI in Nine Countries]]). Funding: Taiwan's National Science and Technology Council and the Taiwan Social Resilience Research Center (Rauchfleisch); "a grant from the Bavarian State Ministry of Science and the Arts, coordinated by the Bavarian Research Institute for Digital Transformation (bidt)" (Jungherr) (Acknowledgments). No competing-interests statement appears. The authors used ChatGPT 5.6 Sol, Claude Fable 5 and Opus 5 for editing, interface design and code. The paper is framed around the EU AI Act and argues for a regulatory change, so the authors have a policy position, stated openly.

**Costello et al. 2024 caveat.** The paper cites Costello, Pennycook and Rand (2024, *Science*) for AI persuasion effects that "persist for weeks" (p. 2). *Science* published an Editorial Expression of Concern on that paper on 11 June 2026 (Thorp; doi 10.1126/science.aej2383; bib-verified), over "inconsistencies in the application of screening criteria" (as quoted by Retraction Watch, 11 June 2026). The citation is background only.

## Facts

- Design: "In a preregistered experiment, 1,500 UK adults held a short conversation with a persuasive chatbot about one of 60 policy issues" (Abstract). The issues were taken from Hackenburg et al. (2025) and chosen because they "had produced relatively strong persuasion effects" there (p. 3; see The levers of political persuasion with conversational AI). Fielded on Prolific "on 26–31 July 2026, in the week before Article 50 became applicable", with quotas for sex, age and party; arms were control n = 509, T1 n = 494, T2 n = 497 (p. 3). Original study. ^f1
- Treatments: T1 showed an EU-style "AI-generated content" card and banner. T2 added that "This chatbot is instructed to change your opinion", with the assigned stance and the chatbot's verbatim instructions (Figure 1A). The chatbot (gpt-5.6-terra, with Hackenburg et al.'s most effective facts-and-evidence prompt and an instruction to conceal its goal) was identical in all arms, and "the server never received the experimental arm, so the bot could not adapt to it" (p. 3). ^f2
- Identity label had no meaningful effect: "The difference between T1 and control was b = 0.06 (90% CI [−1.97, 2.08]). The preregistered equivalence test ruled out effects larger than ±3.7 points (d = 0.15; pTOST = .002)" (p. 5). 97.8% of T1 participants correctly recalled the label. ^f3
- Intent disclosure roughly halved persuasion: "Compared with T1, it reduced persuasion by 6.83 points (95% CI [−9.26, −4.40], p < .001)" (p. 5). Raw attitude shifts were 12.6 (control), 13.1 (T1) and 6.3 points (T2) on a 0–100 scale (Abstract). The partial-pooling estimate of the reduction was negative for all 60 issues (p. 5). ^f4
- Everyone already knew it was an AI: "98–99% of participants in every arm said an AI chatbot, including the unlabeled control arm", and "29.5% of control participants falsely remembered having seen an AI label" (p. 6). ^f5
- Other effects of T2 vs T1: higher persuasion knowledge (b = 0.71 on 7 points, exploratory), more perceived manipulation, more counterarguing, a colder rating of the chatbot (−5.02 points), lower acceptability of the campaign's methods and support for stronger penalties against it; anger did not rise significantly (pp. 5–6). ^f6
- The tested treatment is bundled: "the intent disclosure is a package consisting of the persuasive intent, the method, and the concealment instruction. Thus our design identifies the effect of the package, not the contribution of each element" (p. 7). ^f7
- Engagement and attrition: participants had to chat at least two rounds; T2 participants then wrote slightly more messages than control (3.4 vs 3.0) (p. 6). Attrition from the policy page onward was 6.3%, 8.2% and 8.1% by arm, "not significant (χ2(2) = 1.86, p = .394)" (SI A.4). ^f8
- Accuracy of the chatbot's claims, using Hackenburg et al.'s automated pipeline (GPT-4o claim extraction, gpt-4o-search-preview scoring, above 50 counted accurate): "Of the 12,681 extracted claims, 12,136 (95.7%) received a veracity score above 50" (SI D). This is an automated check, not a human fact-check of this corpus. ^f9

## Views

- **Rauchfleisch and Jungherr: regulate what a system is trying to do, not only what it is.** "While current rules emphasize what a system is, our results show why the regulation of persuasive AI must also address what the system is trying to do" (Abstract). They propose adding intent and instruction disclosure, modelled on the EU political-advertising regulation (Regulation (EU) 2024/900), to the AI Act's identity disclosure (pp. 2–3, 7–8). The evidence is one UK experiment with one model. ^v1
- **The authors: labels fail because people already know.** The source label "discloses little new information for most participants" (p. 6). They limit the claim: the results "do not tell us whether labels are useful for AI-generated content in feeds, where users may otherwise not know who or what produced the content" (p. 7). ^v2
- **The authors: persuasion knowledge is a plausible mechanism, not a proven one.** Because the process measures came after the attitude outcome, "we cannot formally make causal claims about an effect chain" (p. 7). ^v3
- **The authors: purpose disclosures need enforcement.** "A purpose disclosure depends on what the deployer reports and can therefore be misleading. This argues for making such disclosures binding and auditable" (p. 7). Neither enforcement nor audit was tested. ^v4
- **The authors: a trade-off for public communicators.** Intent disclosure cut persuasion but did not remove it, and triggered penalties against the sponsoring campaign, so persuasive AI "may therefore come at a cost for the actors doing it" (p. 8). ^v5

## Summary

On 2 August 2026, Article 50 of the EU AI Act began requiring that people be told when they are interacting with an AI system. This experiment tests whether such a disclosure blunts AI persuasion, and whether a richer disclosure would. 1,500 UK adults each chatted for two to six turns with the same persuasive chatbot about one of 60 policy issues. One third saw no disclosure, one third saw a prominent EU-style AI label and banner, and one third saw the label plus a statement that the chatbot was instructed to change their opinion, with its stance and instructions quoted verbatim.

The AI label did nothing measurable: persuasion was 12.6 points without it and 13.1 with it, and an equivalence test ruled out effects larger than 3.7 points. Almost everyone in every arm, including the unlabelled control, said afterwards that they had talked to an AI, so the label told them nothing new. The intent disclosure cut the attitude shift to 6.3 points, raised participants' awareness of being persuaded, and made them judge the sponsoring campaign more harshly.

This is direct evidence on a defensive intervention. Within its setting it supports a specific claim: when AI identity is already obvious, identity labels add little, while disclosing persuasive purpose and instructions substantially reduces immediate persuasion. It does not show that identity disclosure is useless where AI involvement is hidden (such as feeds), that a short neutral purpose statement would work as well as the full package, or that the effect lasts, survives repeated exposure, or holds against persuaders who adapt to the disclosure. Persuasion was measured immediately after a forced conversation, on issues chosen for being persuadable.

## Key numbers

- N = 1,500 (509 / 494 / 497); 60 issues; fielded 26–31 July 2026 (p. 3).
- Raw attitude shifts: 12.6 (control), 13.1 (T1), 6.3 (T2) points of 100 (Abstract).
- T1 − control: b = 0.06 (90% CI −1.97 to 2.08); equivalence bound ±3.7; pTOST = .002 (p. 5).
- T2 − T1: −6.83 (95% CI −9.26 to −4.40); T2 − control: −6.77, d = 0.25 (p. 5).
- AI identified as partner by 98–99% in every arm (p. 6).
- 95.7% of 12,681 claims scored accurate by the automated pipeline (SI D).

## Methods and limits

- Persuasion was measured immediately after the chat; there is no follow-up.
- Participants had to chat at least two rounds, so the design cannot capture avoidance or early exit in real campaigns; the authors note this.
- One model and one strong evidence-based prompt; issues were selected for persuadability; UK sample only.
- The intent treatment bundles purpose, method and concealment instruction (f7).
- Mechanism measures were taken after the outcome (v3).
- The complete-case sample excludes partial responses; attrition did not differ significantly by arm.

## 2026-10-18 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Re-read the primary v1 protocol and Discussion while checking follow-up and adaptive-safeguard evidence; bib reconfirmed this work. Added the licensed 30-page retained text Toward Meaningful Transparency for AI Chatbots - Full text and raised this central safeguard experiment to tier 1. Existing topics and earlier reading claims are preserved.

- The experiment deliberately prevents assignment-aware adaptation: "the server never received the experimental arm, so the bot could not adapt to it" (Testing disclosures in persuasive AI interactions, PDF p.3). As of v1, 2026-08-12; original protocol. A bot may respond to participant messages, but this is not a red-team optimization against known warning assignment. ^c2r20261018-f1

- The protocol measures attitude, then "a conversation of two to six turns", then attitude again and other outcomes (same section, p.3). As of v1; original protocol. This retained edition provides a single-session immediate outcome, not a delayed recontact or repeated-session warning test. ^c2r20261018-f2
