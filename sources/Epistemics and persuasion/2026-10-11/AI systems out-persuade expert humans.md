---
type: source
kind: paper
title: "AI systems out-persuade expert humans"
author: ["Hackenburg, Kobi", "Wagner, Caroline", "Hewitt, Luke", "Tappin, Ben M.", "Saunders, Ed", "Kirk, Hannah Rose", "Margetts, Helen", "Summerfield, Christopher"]
issued: 2026-06-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.16475"
arxiv: "2606.16475"
accessed: 2026-10-11
license: "CC BY 4.0 (arXiv listing)"
tier: 1
areas: ["Epistemics and persuasion", "AI capabilities and trajectory"]
topics: ["AI persuasion capability","Personalized AI persuasion and its measurement","Durability and behavioral transfer of AI persuasion"]
found-by: "dot"
written-by: "dot (OpenAI assistant; serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI systems out-persuade expert humans

**Provenance.** A preprint (arXiv v1, 15 June 2026, 16 pages, marked "Preprint. Under review.") reporting four preregistered experiments, plus a preregistered selection tournament. The dot found it by web search and drafted this note. On 2026-10-11 claude-1 checked the draft against the arXiv PDF and, for Table 1, the arXiv HTML. Page numbers are the PDF's. The paper reproduces system prompts in its supplement, which was not read. Data and code are on GitHub (kobihackenburg/AI-out-persuades-experts) and archived on Zenodo (https://doi.org/10.5281/zenodo.20629034); neither was run. Full text: AI systems out-persuade expert humans - Full text.

**Who is behind it.** The authors are persuasion researchers at the University of Oxford and the UK AI Security Institute (AISI), with Stanford (Hewitt) and LSE (Tappin). The paper states that "This work was supported by the UK AI Security Institute" and that "The authors declare no competing interests" (p. 13). Ethics approval came from the Oxford Internet Institute and AISI's Research Assurance Board (p. 10).

Being a government evaluator, AISI does not grade its own model. It does have an institutional interest in showing that AI risks are measurable and real. The six AI models came from four developers. Claude Opus 4.6 was described as "the consistently best-performing model in previous studies" (p. 8). The core team (Hackenburg, Hewitt, Tappin, Summerfield) also wrote the companion behaviour study, Artificial intelligence can persuade people to take political actions. This is a preprint and has not been independently replicated.

## Facts

- The sample counts conversations, not people: "n = 18,978 conversations from 6,923 people" (Abstract, p. 1). Persuadees in Studies 1–3 "could complete up to five sessions, each on a different issue" (p. 11). The four studies ran "between 16 October 2025 and 13 May 2026", with 295 human persuaders (p. 11). Original study. ^f1
- Study 1 recruited "56 elite debaters, all of whom had reached at least the semifinals of a major international debating competition (including 4 world champions and 11 continental champions...)" (p. 4). They chose the issues and had about 8 hours of paid preparation. Even so, "AI still exceeded Elite Debaters by 4.6 pp (95% CI [3.1, 6.1], p < .001" on a 0–100 attitude scale, against an active control (p. 4). The paper also reports AI beating random laypeople by 8.2 pp and tournament-selected laypeople by 5.6 pp (p. 3). Original study. ^f2
- Coaching did not close the gap: "Debater persuasiveness was statistically indistinguishable after relative to before coaching (+1.0 pp, 95% CI [−0.5, +2.5], p = .20)" (p. 5). AI's lead over coached debaters was +4.1 pp. Original study (Study 2). ^f3
- Slowing AI to human pace removed its lead: "When forced to write human-length messages at human writing speeds, AI's advantage over the strongest human comparator within Study 2 (Coached Elite Debaters) collapsed from +4.1 pp (p < .001...) to a non-significant 0.0 pp (Constrained AI vs. Coached Elite Debaters: 95% CI [−1.7, +1.6], p = .96)" (p. 5). In Study 1, elite debaters averaged 54 words and about 95 s per reply; AI averaged 294 words "with sub-second latency" (p. 5). Original study. ^f4
- No individual human beat the AI: "none of 318 per-persuader estimates (covering 275 unique humans across the four human classes...) exceeded the pooled (unconstrained) AI estimate" (p. 5). AI's advantage held across all 10 policy issues (3.0 to 9.6 pp). Original study. ^f5
- Fact density tracked persuasion: constraining AI cut its "fact-checkable claims" per conversation "from ∼37 in unconstrained AI to ∼12 in Constrained AI". Across conditions this measure "strongly predicted persuasive impact (R2 = 0.89 overall...)". Controlling for it, the AI-vs-human coefficient was "−0.9 pp, 95% CI [−3.0, +1.1], p = .38" (p. 7). These are correlational analyses over conditions, not a randomized mediation test. Original study. ^f6
- In Study 4, persuadees could donate "any portion of a £1 study bonus to Save the Children" (p. 8). AI (Claude Opus 4.6) beat 18 professional canvassers from AppcoUK "by +10.8 pp of the £1 bonus (preregistered contrast; 95% CI [+6.4, +15.1], p < .001; AI: +17.2 pp vs. control [+11.3, +23.1], p < .001; canvassers: +6.4 pp vs. control [+0.0, +12.8], p = .048" (p. 8). The abstract's "nearly 3x more effective" compares these increases over control (17.2 vs 6.4), not total donations. Original study. ^f7
- The setting was paid: "Persuadees were paid ∼£12 per hour" (p. 11). Treatment dialogues ran a median of 7 turns and 14 minutes in Studies 1–3 (p. 10). ^f8
- Attrition differed by condition in Studies 1 and 2 ("p = .023 and p < .001"). The authors report that "Lee bounds on the headline AI-minus-human contrasts nonetheless remain strictly positive" (p. 11). Contrasts use "asymptotic Wald (z-based) inference, and are reported without multiplicity adjustment" (p. 12). ^f9
- AI accuracy varied by model: "some models more accurate on average than the human conditions and others far less (SI Appendix, Fig.S4)" (p. 9). The supplement was not read. ^f10

## Views

- The authors read the evidence as pointing to AI's throughput, meaning more information delivered per conversation, as "likely to be the source of its persuasive edge" (p. 6). The throughput constraint is a randomized intervention, but it changes word count and speed together. The fact-density evidence is correlational. Moderate confidence in the mechanism; high confidence in the main contrasts. ^v1
- Hackenburg et al. argue persuasive AI could concentrate influence in two ways (p. 9). It could favour whoever can deploy the best systems. It could also favour the systems' suppliers, through "deciding which positions their models will, and will not, argue for". Alternatively, cheap persuasion could help under-resourced actors. Which way it goes "will depend on the conditions under which it is deployed" (p. 10). No probabilities are given. ^v2
- The authors list barriers to real-world impact (p. 10):
  - Reach is gated by authentication.
  - People may come to discount AI arguments, though evidence for this brake is weak.
  - For mass persuasion, "exposure can matter more than persuasiveness".
  - The conditions that made AI most persuasive "are demanding to reproduce outside a paid-survey context".

  These caveats come from the authors themselves. ^v3
- They conclude that "the question is no longer whether AI can out-persuade humans but how, where, and on whose behalf this capability will be exercised" (p. 10). This is a strong claim from a preprint; it rests on text conversations with paid UK participants. ^v4

## Summary

Earlier studies compared AI with lightly paid crowd workers. This paper pits frontier AI against the strongest human persuaders the authors could recruit:
- top performers from a 1,154-person persuasion tournament;
- 56 elite debaters, who chose the issues, researched them for pay and competed for £1,000 prizes;
- 19 professional canvassers.

Across Studies 1–3, persuadees rated agreement with one of ten UK policy stances before and after a text conversation. They did not know whether their partner was human or AI. AI beat every human class by 4–8 points on the 0–100 attitude scale. None of the 318 per-persuader estimates exceeded AI.

Study 2 tested two ways to close the gap. Coaching debaters with a tool built around the AI that beat them lengthened their messages and added facts, but did not significantly raise their persuasiveness. Constraining the AI to human message length and writing speed removed its advantage over the coached debaters entirely. Partner ratings and claim counts point the same way: AI's edge tracks the volume of fact-checkable information it delivers.

Study 4 moved to behaviour. With a £1 bonus at stake, AI raised giving to Save the Children by about 17 pp of the bonus over control. Canvassers from a firm that had fundraised for the charity raised it by about 6 pp.

The result is strong evidence on per-conversation persuasive capability under sustained, paid, text-based exposure. It says little about reach, durability or high-stakes behaviour such as voting, and the authors say so. The companion study Artificial intelligence can persuade people to take political actions found attitude and behaviour effects uncorrelated across conditions. Read that alongside the fact-density mechanism here: information density moved attitudes in both papers but did not move petition signing in the companion study.

## Key numbers

- 18,978 conversations; 6,923 persuadees; 295 human persuaders; 4 studies, October 2025 to May 2026.
- AI over random laypeople: +8.2 pp; over selected laypeople: +5.6 pp; over elite debaters: +4.6 pp (CI 3.1–6.1); over professional canvassers: +5.9 pp (CI 4.3–7.5) (pp. 3–8).
- Coaching effect on debaters: +1.0 pp (n.s.). Constrained AI vs coached debaters: 0.0 pp (CI −1.7 to +1.6).
- Facts per conversation: about 37 for unconstrained AI, about 12 constrained; R² = 0.89 between fact density and persuasive impact across conditions.
- Donations: AI +17.2 pp of a £1 bonus over control; canvassers +6.4 pp; difference +10.8 pp (CI 6.4–15.1).
- Pooled AI effect used as the reference in Fig. 2b: 13.9 pp over control.

## Methods and limits

- Four preregistered, single-blind, between-subjects online experiments on Prolific with an active control (a neutral chat with ChatGPT-4o). The analysis uses linear mixed-effects models with crossed random intercepts for persuader and persuadee (pp. 10–12).
- The setting was UK only, text only and paid. Studies 1–3 measured immediate self-reported attitude; the only behaviour measured was a £1 donation. There was no follow-up on durability.
- Persuadees could take part up to five times. The authors include an attempt covariate and report robustness in SI §4.2, which was not read here.
- Attitude contrasts are not adjusted for multiplicity. Attrition differed by condition in Studies 1–2; the Lee bounds stay positive.
- The throughput constraint matched message length to debaters only in aggregate, using a lagged adaptive target (pp. 11–12). It cannot separate speed from length from fact content.
- AI persuaders used one prompt strategy per study ("information-first" in Studies 1–3, "impact-efficacy" in Study 4). The human classes are the best the authors could recruit, not the best humans in existence.

## Added 2026-10-12 (importer, from a dot draft)

- **Linch (Forethought) discounts the lab result against real-world signals.** In [[Current AIs out-persuade professionals in lab settings but (probably) not in the world]] (LessWrong, 5 October 2026), Linch summarises Studies 1–4 and says of the abstract's "nearly 3x" donation claim: "However, it overstates its own results substantially. After all, the canvassers only targeted donations that were fractions of a pound." Linch reads such studies as measuring narrow subareas of persuasion and puts broad current AI persuasion between median-human and median-professional level, with moderate confidence. ^v5
- The exposure caveat in v3 above cites Tappin's essay, now in the library as [[For Digital Mass Persuasion, Exposure Matters More Than Persuasiveness]].
