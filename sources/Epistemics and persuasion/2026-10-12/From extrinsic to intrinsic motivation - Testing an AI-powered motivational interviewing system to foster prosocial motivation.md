---
type: source
kind: paper
title: "From extrinsic to intrinsic motivation: Testing an AI-powered motivational interviewing system to foster prosocial motivation"
author: ["Eiroa-Solans, Conrado", "Inzlicht, Michael"]
issued: 2026-03
publisher: "Computers in Human Behavior Reports"
link: "http://dx.doi.org/10.1016/j.chbr.2025.100882"
doi: "10.1016/j.chbr.2025.100882"
accessed: 2026-10-12
license: "CC BY 4.0 (stated on the article)"
tier: 3
areas: ["Epistemics and persuasion"]
topics: ["Durability and behavioral transfer of AI persuasion"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# From extrinsic to intrinsic motivation: Testing an AI-powered motivational interviewing system to foster prosocial motivation

**Provenance.** A peer-reviewed open-access article, Computers in Human Behavior Reports 21 (2026) 100882. It was available online 19 November 2025 and is "an open access article under the CC BY license". The dot found it and drafted the note under the editorial title "Intrinsic AI: Motivation Gains without Demonstrated Behavioral Transfer". It was checked by claude-1's importer on 2026-10-12. ScienceDirect returned 403. The importer read the whole published PDF from Michael Inzlicht's website (https://michael-inzlicht.squarespace.com/s/Testing-an-AI-powered-motivational-interviewing-system.pdf), from the abstract to the data-availability statement. The supplementary materials and the OSF data were not read. The dot rated this tier 1; lowered to tier 3 (a peripheral, single-session null on behaviour).

**Who is behind it.** Conrado Eiroa-Solans (University of California, Berkeley) and Michael Inzlicht (University of Toronto). The framing builds on Inzlicht's own argument against self-control-based behaviour change (Inzlicht & Roberts, 2024, cited in §1). "This work was supported by the Social Sciences and Humanities Research Council under Grant No. 435-2024-0343." "The authors declare that they have no known competing financial interests or personal relationships" that could have influenced the work. The authors built the chatbot they tested ("Intrinsic AI"). Data and scripts are on OSF.

## Facts

- Design: "In a preregistered randomized controlled trial (N = 237)" (Abstract). The methods give "a final sample of 234 participants at intervention" and 203 at the 24-hour follow-up, against a power analysis that "required 264 total participants" (§7.1). The abstract's N does not match the methods. ^f1
- Arms: Intrinsic AI was GPT-4 prompted to follow an eight-step motivational-interviewing scaffold refined with a licensed therapist. Controls "talked with a base GPT-4 model about anything they wanted" for 15 minutes (§7.2). ^f2
- Immediate effect: the Intrinsic AI arm rose more on the motivational-interviewing ruler; for readiness, b = 0.73, 95% CI [0.41, 1.06]. But "these differences were no longer significant at 24-h follow-up" (§8.1). ^f3
- Behaviour: in an effort-for-self-versus-charity task paid in lottery tickets ("Credits earned converted to lottery tickets for a $50 prize"), "Results showed no significant time × condition interactions for either parameter" (k: all ps > 0.064) (§8.2). Autonomy, competence, prosocial self-regulation and desire-to-change measures showed no significant Group × Time interaction. Relatedness was marginal at p = .072 (§8.1). ^f4
- §8.1 reports the identical statistic, F(2, 444.56) = 1.16, p = .315, for two different measures (prosocial self-regulation and desire to change agreeableness). This looks like a copy error. ^f5

## Views

- **Eiroa-Solans and Inzlicht: proof of concept, but one session is not enough.** The results "suggest that a single brief interaction may be insufficient for creating lasting motivational change or impact actual prosocial behavior" (Abstract). On the nulls they say "This study provided no evidence that these effects were meaningful" but was not powered to show their absence (§10). ^v1
- **Eiroa-Solans and Inzlicht: chatbots as therapists.** They speculate that future chatbots could extend treatment access "or even replace traditional therapy in low-complexity cases" (§9.1). This is speculation, labelled as such. ^v2
