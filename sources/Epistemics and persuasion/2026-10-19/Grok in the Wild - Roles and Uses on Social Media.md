---
type: "source"
kind: "paper"
title: "Grok in the Wild: Characterizing the Roles and Uses of Large Language Models on Social Media"
author: ["Mei, Katelyn Xiaoying","Wolfe, Robert","Weber, Nicholas","Saveski, Martin"]
issued: "2026-05-25"
publisher: "Proceedings of the International AAAI Conference on Web and Social Media"
doi: "10.1609/icwsm.v20i1.42715"
arxiv: "2602.11286"
link: "http://dx.doi.org/10.1609/icwsm.v20i1.42715"
tier: 2
bib: "verified"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["AI-assisted fact-checking: performance and deployment"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Grok in the Wild: Characterizing the Roles and Uses of Large Language Models on Social Media

**Provenance.** Original peer-reviewed mixed-methods platform study, found by following Grok usage citations. Read publisher PDF, especially methods and usage results. DOI verified; Weber’s first name follows the PDF byline rather than bib’s shortened Nic. Preprint: https://arxiv.org/abs/2602.11286 . Full text unavailable: plain "All rights reserved" and no reuse licence established for the read publisher edition; p. 1609 says "All rights reserved."

**Who is behind it.** University of Washington and Rutgers researchers in information science and social computing. The paper studies public interaction structure and role classification rather than auditing factual correctness. Its role/use labels are partly LLM-generated and validated on small human-coded sets; that measurement choice affects reported usage shares.

## Facts

- Original interaction sample: "N =41,735" chains containing 142,895 posts (p. 1610). The introduction dates collection August 15–November 17, 2025, while the plotted count-series caption starts August 18 (p. 1613); preserve this small scope discrepancy. Reported as of 2026-05-25. ^f1

- Original multi-label usage classification: "Fact-Checking" comprised 21.7% of sampled interactions and general information-seeking 51.0% (§5.2, p. 1614). These labels may overlap; the fact-checking percentage is not a share of all X posts, users, or correct verdicts. Reported as of 2026-05-25. ^f2

- Original engagement measurement: Grok replies received a median "20" views after 48 hours, with median zero likes (§5.1, p. 1614). This is exposure to sampled reply posts, not a measured effect on belief. Reported as of 2026-05-25. ^f3

- Original annotation validation: Gemini-2.5-Pro reached "κ = .70" after prompt refinement on 100 human-coded chains (§4.2, p. 1612); the authors note confusion between debate, information-seeking and fact-checking. Role classification used a separate taxonomy and test. Reported as of 2026-05-25. ^f4

## Views

- Mei and colleagues interpret public Grok usage as social mediation as well as private-style information retrieval: people use it to arbitrate truth, advocate positions and oppose others. The low reach of typical replies limits how much observed demand alone establishes a platform-wide informational effect (§§5–6). ^v1

## Summary

The study supplies a systematic observational basis for the familiar practice of tagging Grok inside an argument. It combines official-API counts, sampled conversation chains, qualitative taxonomy construction and automated classification. Fact-checking is a major use category, but it overlaps with information-seeking and argument support. The separately constructed social-role taxonomy captures how the bot functions within a conversation, not whether its answer is true.

Reply posts draw much less engagement than the original posts prompting them. A public answer can therefore be available without becoming widely visible. This helps distinguish demand for cheap checking from reach or behavioral impact. The paper’s classification accuracy and sample construction constrain any population extrapolation: it observes answered public chains and excludes private chatbot use. It contributes usage evidence alongside DFRLab’s cases and Renault’s request collection, rather than adding another professional-reference accuracy estimate.

## Key numbers

- 41,735 chains / 142,895 posts (p. 1610).

- 21.7% fact-checking; 51.0% information-seeking, overlapping use categories (p. 1614).

- Median 20 reply views at 48 hours (p. 1614).

## Methods and limits

Observational public interactions; sampled replied-to chains; LLM classification; dates differ slightly by passage/series. No direct verification of Grok replies or audience outcomes. Article-level rights notice prevents a retained publisher full text under library rules.
