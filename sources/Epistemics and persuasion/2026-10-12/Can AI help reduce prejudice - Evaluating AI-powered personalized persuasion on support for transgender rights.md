---
type: source
kind: paper
title: "Can AI help reduce prejudice? Evaluating the effectiveness of AI-powered personalized persuasion on support for transgender rights"
author: ["Crabtree, Charles", "Holbein, John B", "Bosley, Mitchell", "Sevi, Semra"]
issued: 2026-06-29
publisher: "PNAS Nexus"
link: "http://dx.doi.org/10.1093/pnasnexus/pgag066"
doi: "10.1093/pnasnexus/pgag066"
accessed: 2026-10-12
license: "CC BY-NC 4.0 (https://creativecommons.org/licenses/by-nc/4.0/)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Personalized AI persuasion and its measurement","Durability and behavioral transfer of AI persuasion"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Can AI help reduce prejudice? Evaluating the effectiveness of AI-powered personalized persuasion on support for transgender rights

**Provenance.** A research article in *PNAS Nexus* 5(7), pgag066 (received 21 May 2025, accepted 3 February 2026; Crossref date 29 June 2026, the journal XML gives 30 June). An earlier version is on SSRN (abstract 5229084). The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole article through Europe PMC (PMC13317131), including tables, notes, funding and declarations, and checked every quote. The supplementary appendices (system prompt, Lee bounds Table S10, attrition tables) and the Dataverse replication files (https://doi.org/10.7910/DVN/ZYHFIP) were not opened.

**Who is behind it.** Four social scientists who "contributed equally"; author order was set by random draw. Charles Crabtree (Monash and Korea University), John B. Holbein (University of Virginia), Mitchell Bosley (Chilean National Center for AI, CENIA) and Semra Sevi (University of Toronto). Funding: the University of Toronto, a SSHRC Insight Development Grant, the University of Virginia and Dartmouth College. "The authors declare no competing interests." The authors argue that persuasion promoting inclusion is "a legitimate and even necessary democratic good" and suggest advocacy groups, campaigns and schools deploy such chatbots. That is a normative stance in favour of the intervention, though they report its weaknesses candidly. The paper does not rely on Costello et al. 2024 (*Science*, under an Editorial Expression of Concern since June 2026); it cites the team's later "Just the facts" preprint only as background.

## Facts

- Design: a preregistered RCT with 3,089 US adults recruited through CINT (formerly Lucid) in November 2024, with demographic quotas (Experimental design). After 212 dropped out before assignment, "we randomized 2,877 respondents into treatment ( n = 1,430) and control ( n = 1,447) conditions". Treated participants had about six exchanges with GPT-4o, framed by their Moral Foundations Questionnaire profile. "Control participants engaged in no such conversation" (Introduction). Original study. ^f1
- Attrition: the conversation produced "higher attrition in the treatment group during wave 1 (12.2%) than the control group (1.5%)". Then "Attrition between waves was substantial but similar across conditions: 56.0% in control and 57.9% in the treatment group", leaving 627 control and 528 treated at one week (Experimental design). ^f2
- Wave 1 effects (N = 2,681; Table 1): feeling thermometer +3.94 to +5.19 points; attitudes 0.09–0.13 SD; latent support 0.22–0.29 SD; "For behavioral intentions, effects ranged from 0.23 to 0.28 SD" (Wave 1 treatment effects). ^f3
- The behavioural outcome is self-reported: "Willingness to take supportive actions (e.g., signing petitions)" (Experimental design). No action was observed. ^f4
- Worst-case attrition bounds, wave 1: "the lower bound for behavioral intentions remains positive (0.07)", while the thermometer (−2.01), attitude (−0.14) and latent-support (−0.05) lower bounds cross zero (Wave 1 treatment effects). ^f5
- One week later (N = 1,155; Table 2) the authors find "minimal evidence for persistent effects". The sequential doubly robust thermometer estimate is 1.707 [−0.742, 4.698], and "The lower bounds for all four wave 2 outcomes cross zero by substantial margins" (Wave 2 treatment effects). ^f6
- No generic-message arm: "we cannot isolate the specific effect of moral congruence from the broader impact of engaging in a persuasive dialog" (Introduction). ^f7
- Personalisation in practice: Gemini 2.5 Flash coded "roughly nine in ten treated chats as assigning the highest weight to the Fairness foundation" (Personalization and moral matching patterns). The text says GPT-4o used a respondent's top-two foundations "in 36% of chats, one of the two in 48%, and neither in 16%". The Figure 5 description instead says "28.0% of conversations matched both", 54.7% one and 17.3% neither. The paper does not reconcile the two. ^f8
- Matching was observational: among treated respondents, a perfect top-two match was associated with about +4.8 thermometer points at wave 1 but not at wave 2 (+0.79, SE 2.74) (Table 4). The authors note "Because matching is observed rather than randomized". ^f9
- Cost: "around $0.15 per conversation" in API fees (Practical applications and cost-effectiveness). ^f10

## Views

- **Crabtree et al.: short-run effects are real, durability is not shown.** "First, the immediate impact of the AI-powered intervention is substantively meaningful and statistically reliable against a range of standard assumptions about selection and confounding. Second, there is substantially less evidence for the durability of these effects over 1 week" (Wave 2 treatment effects). ^v1
- **The authors: moral matching probably matters.** The matching analysis is "offering suggestive evidence that moral matching matters for convincing people to support transgender rights". They set this against two experiments finding little benefit from AI microtargeting, and call it suggestive, not causal (Personalization; Future work). ^v2
- **The authors: use boosters and hybrids.** Because effects faded, organisations should consider periodic booster conversations or "hybrid approaches combining AI with human follow-up" (Practical applications). They also attribute the fairness default to RLHF guardrails, prompt anchoring or the task, without testing which (Broader lessons). ^v3
- **The authors: dual use.** "The techniques we demonstrate could theoretically be applied to less beneficial ends—including potentially increasing prejudice toward other groups or advancing goals inconsistent with democratic values" (Ethical considerations). ^v4

## Summary

This is a well-powered test of whether a short GPT-4o conversation, modelled on deep canvassing and framed in each person's moral foundations, increases support for transgender rights. Against a no-conversation control, the conversation raised warmth, policy attitudes and stated willingness to act right after the chat. The effects were robust to weighting and doubly robust estimation, though only the behavioural-intention effect survives worst-case Lee bounds.

A week later, with more than half the sample gone, the effects were small and no longer distinguishable from zero after weighting and multiple-comparison correction. This matches the pattern in other value-laden persuasion studies: AI dialogue moves stated attitudes in the moment, but persistence is weak unless reinforced. Contrast the claimed durability in the conspiracy-dialogue literature ([[Reducing belief in conspiracy theories as they unfold using large language models]]).

The personalisation story is weaker than the abstract suggests. The model mostly argued from fairness and care regardless of the respondent's profile. The matching analysis is correlational within the treated arm. There is no generic-persuasion or placebo-conversation arm, so the study cannot say whether moral tailoring, persuasive content or simply time and attention drove the effect. The differential wave-1 attrition (12.2% vs 1.5%) means the treated completers are a selected group.

The paper is useful as an estimate of cheap, scalable value-tailored persuasion on a contested social issue, and as evidence that persistence after one week is the weak link.

## Key numbers

- 3,089 recruited; 2,877 randomised; 2,681 at wave 1; 1,155 at wave 2 (Experimental design; Tables 1–2).
- Wave 1 attrition 12.2% treated vs 1.5% control; between waves 57.9% vs 56.0% (Experimental design).
- Wave 1 behavioural intentions 0.23–0.28 SD; thermometer +3.94 to +5.19 (Table 1).
- Wave 1 Lee lower bounds: intentions 0.07; thermometer −2.01 (Wave 1 text).
- Wave 2 doubly robust thermometer 1.707 [−0.742, 4.698] (Table 2).
- About $0.15 per conversation (Practical applications).

## Methods and limits

- Nonprobability online panel with quotas; November 2024, around the US election.
- Pure control, no placebo conversation or generic-message arm.
- Outcomes are self-reports, including the "behavioral intentions" index.
- Heavy and, in wave 1, differential attrition; inference relies on weighting and bounds.
- Personalisation analysis uses LLM annotations (Gemini 2.5 Flash, checked against GPT-4.1-mini) and is descriptive; the matching percentages in text and figure disagree.
