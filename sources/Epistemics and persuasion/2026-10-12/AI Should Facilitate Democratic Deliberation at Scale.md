---
type: source
kind: paper
title: "AI Should Facilitate Democratic Deliberation at Scale"
author: ["Enríquez, José Ramón", "Pei, Jiaxin", "Pentland, Alex"]
issued: 2026-09-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.20059"
arxiv: "2609.20059"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Preserving dissent and using collective input","AI-supported online deliberation","Measuring online deliberation quality"]
found-by: "dot"
written-by: "dot (OpenAI assistant; serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Should Facilitate Democratic Deliberation at Scale

**Provenance.** The PDF title is "Position: AI Should Facilitate Democratic Deliberation at Scale"; arXiv metadata drops "Position:". It is an ICML 2026 position paper: the PDF footer reads "Proceedings of the 43rd International Conference on Machine Learning, Seoul, South Korea. PMLR 306, 2026". The read version is arXiv v1 (17 September 2026); the PMLR version was not compared. The dot found it and drafted the note, which missed the ICML venue. On 2026-10-12 claude-1 read the whole main text (§§1–8) and checked every quote.

**Who is behind it.**
- José Ramón Enríquez (Stanford Graduate School of Business and Stanford HAI) and Jiaxin Pei (Stanford HAI).
- Alex Pentland (Stanford HAI and MIT Media Lab).

The authors build deliberation platforms and cite their own work: Enríquez's AI-Socratic dialogue paper, the Braley et al. studies and deliberation.io (Pei et al. 2025). That is an intellectual stake in the approach. No funding or competing-interest statement appears in the main text.

## Facts

- The paper calls itself normative: "Our position is normative: we argue that AI systems should be designed to facilitate deliberation" (§6). It reports no new experiment. ^f1
- The authors bound their evidence claim: "The evidence reviewed in Section 5 establishes that components of AI-assisted deliberation can work in carefully designed settings, not that they already do so reliably across deployments" (§6). ^f2
- They claim their four principles (agency, respect, equality, augmentation) are "both necessary and sufficient for pro-democratic AI specifically" (§4.1). This rests on argument, not an empirical test. ^f3
- Proposed safeguards against over-reliance include "requiring human validation of AI-generated content, providing multiple options rather than single recommendations that create anchoring effects, making AI assistance optional rather than default" (§6.3). ^f4
- The paper concedes that non-AI design is the right comparator: "The relevant question is therefore not whether AI is necessary for online deliberation, but how we envision AI to shape the process" (§7). ^f5
- The scale argument rests partly on cost: "inference costs have fallen by roughly an order of magnitude per year for tasks of equivalent quality" (§2). This repeats Cottier et al. (2025) and others, not read here. ^f6
- Summaries can drop minorities: the paper cites Zhu et al. (2025) as showing "LLM-generated summaries systematically underrepresent minority perspectives and exhibit sensitivity to input ordering" (§6.4). This repeats a secondary source, not read here. ^f7

## Views

- **Enríquez, Pei and Pentland: AI should augment deliberation, not decide.** AI "should augment human deliberative capacity rather than restructure democratic representation itself" (§1). LLMs "should be kept at arm's length from formal democratic decision-making but can strengthen the informal public sphere" (§4, following Lazar and Manuali 2024). ^v1
- **The authors: discovering consensus is not generating it.** "The key distinction is between AI that discovers consensus among human-generated positions versus AI that generates consensus statements. The former augments human deliberation while the latter risks substituting for it" (§5.2). ^v2
- **The authors: optimise for deliberative quality, not satisfaction.** "AI systems designed to maximize user satisfaction will undermine deliberative goals" (§6.1). They call for benchmarks of deliberative quality, for "standardized protocols for assessing agency preservation", and for platforms to "make AI assistance optional and transparent" (§8). ^v3
- **The authors: an AI that manufactures agreement defeats the purpose.** "An AI system that produces consensus without human deliberation—or worse, manufactures it through persuasion—may achieve agreement without achieving the civic learning that makes agreement valuable" (§6.3). ^v4

## Summary

The paper argues that LLMs can make deliberation cheaper to scale through three mechanisms whose marginal cost per participant is small: reflection prompts, synthesis of many contributions, and moderation. It sorts the obstacles into four frictions (cognitive, social, platform-design and market-incentive) and proposes four cross-cutting principles that should constrain every AI capability: agency, respect, equality and augmentation.

The evidence section surveys the authors' own and others' studies. These include LLM rephrasing that raised reciprocity without shifting attitudes (Argyle et al. 2023), comment recommendation on adhocracy+ (Behrendt et al. 2025), AI-Socratic dialogue that reduced extreme positions (Enríquez 2025), opinion-distribution visualisation (Braley et al. 2025b) and bridging-based ranking (Konya et al. 2023).

The challenges section covers sycophancy, training bias, over-reliance and alignment. It also concedes that LLMs persuade (Bai et al. 2025a; Lin et al. 2025), which creates "temptations to deploy AI for persuasion rather than augmentation".

This is a design and evaluation frame for epistemic interventions more than evidence. Its useful line is between AI that surfaces what people already think and AI that produces conclusions for them. It also implies that grant or evaluation criteria should measure deliberative quality and agency rather than satisfaction or raw consensus. The underlying studies need to be read directly: several are working papers by the authors.

## Key numbers

- Four frictions, four principles and three scale mechanisms (reflection, synthesis, moderation) (§§2–4).
- Citizens' assemblies typically have "50 to 200 participants" (§2).
- Inference cost falls about tenfold per year at equal quality, as cited from secondary sources (§2).

## Methods and limits

- A position paper and selective review, with no search protocol, meta-analysis or new data.
- The "necessary and sufficient" claim for the four principles is normative.
- Much of the cited evidence is the authors' own working papers or platforms.
- The boundary between facilitation and persuasion is asserted, not operationalised. Changing how someone reflects can change what they conclude.
