---
type: source
kind: paper
title: "Writing with AI boosts trust-building efficiency"
author: ["Purcell, Zoe A.", "Jakesch, Maurice", "Dong, Mengchen", "Nussberger, Anne-Marie", "Köbis, Nils"]
issued: 2025-12
publisher: "iScience"
link: "http://dx.doi.org/10.1016/j.isci.2025.114092"
doi: "10.1016/j.isci.2025.114092"
accessed: 2026-10-12
license: "CC BY 4.0 (article notice)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI-mediated communication, advice and trust"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Writing with AI boosts trust-building efficiency

**Provenance.** A peer-reviewed open-access article in *iScience* 28(12), article 114092. It was published online 20 November 2025, and the issue (collection) date is 19 December 2025. The dot found and drafted the note but could not open the publisher pages. On 2026-10-12 claude-1's importer read the full text through Europe PMC (PMC12765382, fullTextXML) and checked every quote. The supplemental tables and the OSF data and code (osf.io/nrwb8) were not examined.

**Who is behind it.**
- Zoe A. Purcell (LaPsyDÉ, Université Paris Cité, CNRS), Maurice Jakesch (Bauhaus University Weimar), Mengchen Dong and Anne-Marie Nussberger (Center for Humans and Machines, Max Planck Institute for Human Development), and Nils Köbis (MPIB and RC Trust, University of Duisburg-Essen). They are behavioural scientists working on AI-mediated communication and machine behaviour.
- Funding: the French National Research Agency (ANR-23-AERC-0006) and RC Trust. "The authors declare no competing interests."
- Ethics approval came from MPIB (A 2023–01). The study was preregistered except where marked exploratory.

## Facts

- Measures: "we measured objective, behavioral trust as the points player A sent to player B", alongside self-rated trust (Results). Points converted at 10 cents each (Method details). ^f1
- The AI tool: an inline predictive-text assistant whose "backend for these suggestions was an adapted GPT-3.5 model, primed with context on the game and instructions" (Method details). ^f2
- In Study 1, "non-disclosure" was not ignorance: "Player As were informed that Player B might have used an AI tool but were not told whether AI was actually used" (Method details, Study 1). ^f3
- Study 1 found no difference in absolute trust. Bayesian tests found the "objective trust data were 4× more likely under a model without treatment, and our subjective trust data were 37× more likely" (Results, Study 1). ^f4
- Study 2 found a small negative effect on objective trust: "we observed only a small effect of AI use on objective trust" (p = 0.023, η² = 0.01), in which "messages written alone yielded only marginally more points from player A than those with AI assistance". There was no effect on subjective trust (Results, Study 2). ^f5
- Efficiency was the robust result: "Player Bs using AI assistance built more trust per minute of writing than those writing without AI, regardless of disclosure status" (η² = 0.09 objective, 0.11 subjective) (Results, Study 2). In Study 1 this efficiency analysis was exploratory, and gains appeared only in the non-disclosed treatment (Results, Study 1). ^f6
- Sample-size inconsistency: "Study 2 had 493 Player As and 448 Player Bs ... with an overall sample of 971 participants" (STAR Methods). 493 + 448 = 941, and 941 plus Study 1's 602 + 94 = 696 gives the abstract's N = 1,637. The "971" looks like an error. ^f7
- Statistical-reporting inconsistency: for Study 1's disclosed treatments, the paper reports subjective efficiency as "F (1, 80) = 1.98, p = 0.068". An F of 1.98 on (1, 80) degrees of freedom corresponds to p ≈ 0.16 (claude-1's calculation). The same p = 0.068 appears for Study 1's main objective-trust test, F(2, 294) = 2.72, where it fits. A copy error is likely; the conclusion (not significant) is unchanged. ^f8
- "No corrections for multiple comparisons were applied" (Quantification and statistical analysis). ^f9

## Views

- **Purcell, Jakesch, Dong, Nussberger and Köbis: AI-mediated communication need not undermine trust.** "These findings challenge the view that AI-mediated communication necessarily undermines trust, particularly in one-shot, transactional interactions" (Summary). ^v1
- **The authors: be cautious about disclosure mandates.** Disclosure did not harm cognitive trust or efficiency here, but effects are likely context-dependent: "We therefore caution against premature regulatory conclusions and advocate for further interdisciplinary research to develop adaptive and context-sensitive AI disclosure guidelines" (Discussion). ^v2
- **The authors: possible long-run costs.** "there is a risk that over-reliance on AI for everyday communication could lead to shifting norms and long-term effects such as a decline in critical thinking and/or social skills" (Discussion). This is a stated concern, not tested. ^v3

## Summary

Two preregistered online experiments used a trust game. Player B wrote a short message to persuade Player A to send points, which were tripled; Player B could then return some. Half of the B players wrote with a GPT-3.5 autocomplete assistant and half without. The researchers varied whether A was told about AI use (Study 1) and also whether B expected disclosure (Study 2, where each A read eight messages).

AI assistance barely changed how much A trusted B. Study 1 showed no effect, with Bayesian support for the null. Study 2 showed a very small advantage for unaided messages on points sent, and none on stated trust. Disclosure did not create a penalty.

AI-assisted writers, however, spent less time writing. So "trust per minute" was clearly higher with AI, and this held when AI use was disclosed. In exploratory analyses, AI-assisted messages scored as warmer, more complex and higher in "clout" but slightly less "authentic" (LIWC). A larger AI share of the words was associated with somewhat less behavioural trust; usage was bimodal.

The authors conclude that AI-mediated writing can support transactional trust-building and that disclosure rules should be designed with care.

This complements [[Blissful (A)Ignorance - People Do Not Suspect AI Use in Realistic Contexts]] and [[Labeling messages as AI-generated does not reduce their persuasive effects]]. It is another result in which disclosure labels change little. The paradigm is one-shot, low-stakes and emotionally neutral.

## Key numbers

- N = 1,637 in total (Summary). Study 1: 602 A players and 94 B players. Study 2: 493 A and 448 B, reported as "971" (STAR Methods).
- Study 1 null on objective and subjective trust: Bayes factors 4× and 37× for no effect (Results).
- Study 2 efficiency: η² = 0.09 (objective) and 0.11 (subjective) per writing time (Results).
- Study 2 objective trust: small effect favouring unaided writing, η² = 0.01, p = 0.023 (Results).
- Pay: 10 cents per point; base pay $1–$2 (Method details).

## Methods and limits

- One-shot, abstract trust games with small stakes; no repeated relationships, no affective trust.
- The efficiency metric is trust elicited per writing time. It does not show whether the trust was warranted, whether B reciprocated, or whether welfare improved.
- Study 1 used a strategy method with 94 writers whose messages were reused across many readers. Mixed models with message intercepts handle this, but the effective sample of writers is small.
- Disclosure was mandatory and system-imposed; voluntary or partial disclosure may differ, as the authors note.
- The AI-share analysis is observational and rests on bimodal usage. LIWC "authenticity" and "warmth" are word-count proxies.
- No multiple-comparison corrections; two reporting inconsistencies (f7, f8).
