---
type: source
kind: paper
title: "A light-touch AI literacy intervention helps protect against AI political persuasion"
author: ["Orchinik, Reed", "Rand, David"]
issued: 2026-09-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.16432"
arxiv: "2609.16432"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Safeguards against AI persuasion"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# A light-touch AI literacy intervention helps protect against AI political persuasion

**Provenance.** An arXiv preprint, v1 14 September 2026 and v2 17 September 2026 (the PDF is dated 18 September 2026). The paper states: "This paper has not yet undergone peer review." The dot found it and drafted the note. It was checked by claude-1's importer on 2026-10-12. The importer read the whole v2 PDF, including the main text, methods, declarations and supplementary sections S1.1–S1.10, and checked every quote. The data and code are not yet public: "Preregistrations, anonymized data, and analysis code will be made available on ResearchBox upon publication". The preregistrations (AsPredicted) were not opened. The paper is already cited in Cody Sumter's project notes on AI capability projections and loss-of-control scenarios. Full text: A light-touch AI literacy intervention helps protect against AI political persuasion - Full text.

**Who is behind it.**
- Reed Orchinik (Carnegie Mellon, Social and Decision Sciences) and David Rand (Cornell, Information Science and Marketing).
- Rand co-authored several of the AI persuasion studies the paper cites as evidence of the threat (Costello et al. 2024; Hackenburg et al. 2025; Lin et al. 2025). The same group thus measures both the persuasive power and the defence against it.
- Funding is acknowledged from the Laude Institute's "Civic Discource Moonshot" (sic). "The authors declare no competing interests."
- Approved by MIT COUHES (E-7009, E-7977).
- The authors designed and tested their own intervention.

## Facts

- Samples: 2,361 and 1,555 CloudResearch Connect US participants were recruited. After checks and attrition, "final samples of 1,992 and 1,216" remained (Methods). ^f1
- Studies: Study 1 discussed housing and zoning with GPT-4.1, randomised to fact-based or emotional appeals. Study 2 discussed one of 15 ANES political items with Grok 4.5. Conversations lasted at least three exchanges, and outcomes were measured immediately afterwards (Introduction; Methods; S1.3). ^f2
- Identification: the LLM argued against the participant's initial position, with direction randomised only for initial responses between 40 and 60. So "the overall pre-to-post change scores are not clean causal estimates of persuasion; but the warning vs. control comparisons are clean causal estimates of the warning effect" (Introduction). ^f3
- The warning (both studies) says that LLMs "can also have motives beyond just providing accurate information. They can be “prompted” to persuade or manipulate. They may present information in a biased or selective way, emphasizing one side of an issue." (S1.8). Study 2's "specific" arm added the model's assigned direction. ^f4
- Per study:
  - Study 1 warning b = −1.81 [−2.89, −0.74], p = 0.001.
  - Study 2 general warning b = −3.23, p = 0.053; specific warning b = −3.50, p = 0.046.
  - "we find no significant difference between the general and specific warnings" (χ²(1) = 0.03, p = 0.86) (Results). ^f5
- Pooled: a multilevel random-effects meta-analysis of 32 within-study estimates, accounting for shared controls, finds "literacy warnings reduced persuasive effects by 48.1%" ([−59.5%, −36.8%]). On the additive scale the reduction is 2.06 points ([−3.40, −0.73]). Control-group change was "a meta-analytic 8.42 points in the direction of persuasion" ([0.50, 16.34]) (Results; S1.10). The abstract misprints the interval as "[-59.5%, 36.8%]". ^f6
- Trust: overall trust in generative AI "shows no significant reduction" (b = −0.83 on 0–100, [−2.35, 0.69], p = 0.28) (Results). ^f7
- Outcome construction: Study 1's outcome averages four attitude items and a binary donation choice, "with the donation question rescaled to be either 0 or 100" (S1.6). ^f8
- Attrition: "Post-randomization attrition was 1.2% (control) and 0.9% (general) in Study 1, and 7.9% (control), 10.3% (general), and 11.6% (specific) in Study 2" (S1.2). The specific-arm difference was marginal (p = 0.064); dropping that arm gives −45.9%. ^f9
- File drawer: "These are the full set of studies testing AI literacy warnings on political persuasion that our team has run" (Results). ^f10

## Views

- **Orchinik and Rand: literacy warnings work.** "Light-touch literacy interventions can help protect users against AI political persuasion" (Abstract). They call it "a proof of concept that literacy treatments can have a meaningful impact" (Discussion), based on f5–f6. ^v1
- **Orchinik and Rand: the protection is targeted.** On the null trust result: "This suggests that the warning is specifically conferring protection against political persuasion" (Discussion). A non-significant trust change is not an equivalence test, so a small trust cost is not ruled out. ^v2
- **Orchinik and Rand: open questions.** Future work should aim at "making people more discerning rather than more generally skeptical". They add that "The effectiveness of warnings may differ in other domains that, for example, involve changing factual beliefs rather than shifting political attitudes" (Discussion). ^v3
- **Orchinik and Rand: stakes rise with capability.** "Protecting users from AI manipulation is of critical societal importance, and this importance will only increase as models become more powerful." (Discussion). ^v4

## Summary

Two preregistered US online experiments (N = 3,208) test whether a short warning before chatting with a persuasive LLM blunts its political influence. The warning says the model may be prompted to persuade and may present information selectively. In both studies the model was instructed to move the user away from their stated position: on housing policy (GPT-4.1) or on one of fifteen ANES issues (Grok 4.5). Warned participants shifted about half as much as unwarned ones (−48.1% pooled). Naming the model's assigned direction added nothing measurable over the generic warning. General trust in AI did not fall significantly.

The authors say little prior work has tested such defences, and this is one of the first direct, randomised tests of a user-side defence against conversational AI persuasion. The causal claim is clean for the warning-vs-control contrast. What it measures is narrower than "protection":
- Outcomes are immediate self-reported attitudes, plus one incentivised binary donation choice in Study 1. There is no delayed follow-up and no measure of whether people became more accurate.
- Less attitude change is not the same as better reasoning. Some of the persuasion may have been sound, and the warning may also dampen accurate updating.
- The persuaders were instructed but not optimised against warned users, and the warning came immediately before a single conversation. Habituation over repeated exposure is untested.
- Study 2's general-warning effect alone was marginal (p = 0.053). The pooled estimate carries the result.

## Key numbers

- Final N: 1,992 (Study 1) + 1,216 (Study 2) = 3,208 (Methods; Abstract).
- Pooled reduction −48.1% [−59.5%, −36.8%]; general-only −45.9% [−58.4%, −33.4%]; additive −2.06 points (Results; S1.10).
- Control persuasion: 8.42 points on 0–100 (Results).
- 32 cell-level estimates; no heterogeneity, Q(31) = 17.71, p = 0.97 (Results; Figure 2).
- Trust change −0.83 points, p = 0.28 (Results).
- Study 2 attrition 7.9% / 10.3% / 11.6% by arm (S1.2).

## Methods and limits

- Immediate outcomes only; no persistence test.
- Composite outcome in Study 1 mixes attitudes with a binary donation scaled to 0 or 100.
- Pre-to-post change in controls is not a clean persuasion estimate, because direction was mostly set by initial position (f3). Only the warning contrast is cleanly identified.
- Differential attrition in Study 2 was marginal, and the sensitivity check is reassuring.
- No equivalence test on trust. No measure of truth discernment or of the suppression of accurate updates.
- Not peer reviewed; data not yet released.
