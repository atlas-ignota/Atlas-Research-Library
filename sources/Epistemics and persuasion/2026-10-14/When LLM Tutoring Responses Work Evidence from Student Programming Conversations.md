---
type: source
kind: paper
title: "When LLM Tutoring Responses Work: Evidence from Student Programming Conversations"
author: ["Abrar, Mohammad Fahim","Sharmin, Shayla","Barmaki, Roghayeh Leila"]
issued: "2026-07-10"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.09919"
arxiv: "2607.09919"
license: "CC BY 4.0"
accessed: 2026-10-14
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Human learning and metacognition with AI assistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# When LLM Tutoring Responses Work: Evidence from Student Programming Conversations

**Provenance.** Delaware preprint, exact arXiv v1 HTML and abstract page. Conference, ISBN and DOI placeholders do not establish acceptance. Reading scope: Read header, abstract, annotation, outcome definition, tests and main results; code and complete figures uninspected.

**Who is behind it.** University of Delaware researchers reanalyze StudyChat with local Gemma4 annotation. Academic observational analysis; no independent intervention sample.

## Facts

- Two authors label "100 randomly sampled" consecutive dialogues; human–LLM agreement is 82%, kappa .74 (§3). (§3 annotation methods; as of 2026-07-10; original source). ^f1
- Productive continuation includes "asking a meaningful follow-up question"; verification feedback/direct answers have 82.4%/62.7% such continuation (§§3–4). (§3 outcomes; §4 main results; as of 2026-07-10; original source). ^f2

## Views

- Abrar and colleagues recommend context-aware tutoring response design rather than a single universal style ranking. ^v1

## Summary

The tutoring-response paper studies consecutive student–assistant exchanges and classifies what counts as a productive continuation. The definition includes conversational actions such as a meaningful follow-up, while the classifier is checked on a limited human-labeled sample. These are appropriate behavioral endpoints for dialogue analysis. Learning, independent problem-solving and the causal effect of a response style require additional experimental outcomes beyond whether the conversation continues.

Abrar and colleagues recommend context-aware tutoring response design rather than a single universal style ranking.

Library assessment based on the imported draft and sampled checks: Style responds to prior difficulty and student requests, creating confounding by situation. Repeated turns from the students undermine independence assumptions; reported chi-square/Fisher tests lack a stated clustering adjustment. Continuing a conversation can mean progress, unresolved need or willingness to engage; ending can mean success. Terminal turns are excluded. Automated situation and outcome labels share a model; annotation agreement does not establish validity for each construct. FDR correction cannot remove these measurement or selection problems.

Secondary StudyChat analysis of 16,851 assistant-response interactions; Gemma4 26B assigns situation/style/outcome, with sampled human check. Next-turn engagement is not independent learning; situation-dependent response selection and repeated student turns limit causal claims.

Read header, abstract, annotation, outcome definition, tests and main results; code and complete figures uninspected.

## Key numbers

- See Facts for the checked parameters and outcome definitions; no additional numerical claim is retained here.

## Methods and limits

Secondary StudyChat analysis of 16,851 assistant-response interactions; Gemma4 26B assigns situation/style/outcome, with sampled human check. Next-turn engagement is not independent learning; situation-dependent response selection and repeated student turns limit causal claims.

## Source check

Two quoted draft facts were checked against the primary text. The arXiv abstract and successful bib retry spell Shayla Sharmin; HTML body has Shyala, a typesetting inconsistency. Use helper author. Do not interpret conversational continuation as tested learning gain or style causality.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2607.09919v1)
- [Primary version or supplement](https://arxiv.org/abs/2607.09919v1)
