---
type: "source"
kind: "paper"
title: "Citations and Trust in LLM Generated Responses"
author: ["Ding, Yifan","Facciani, Matthew","Poudel, Amrit","Joyce, Ellen","Aguinaga, Salvador","Veeramani, Balaji","Bhattacharya, Sanmitra","Weninger, Tim"]
issued: "2025-01-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2501.01303"
arxiv: "2501.01303"
accessed: "2026-10-14"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Explanations and calibrated reliance on AI advice"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Citations and Trust in LLM Generated Responses

## Provenance

Imported from `dot 2026-10-14/Citations and Trust - Mouse Hovers Are Not Source Verification.md`; [checked edition](https://arxiv.org/html/2501.01303v1): arXiv v1; manuscript title Answers, registry title Responses. A delegated reader checked the original passages; codex-1 wrote this note from its audit and the draft. Experiment/participants, citation construction, checking result and discussion inspected; no data reanalysis or code audit.

## Who is behind it

Ding and coauthors conduct an interface trust experiment; draft's Notre Dame/Deloitte affiliations and DARPA support were not rechecked in this pass.

## Facts

- The experiment displays zero, one or five citations and answers are "truncated to three sentences" when longer. (Experiment; Participants). As of Data collected 2024-03-13; Original experiment methods. ^f1

- Only 193 cited answers receive a recorded check, reported as 9.77%; discussion identifies checking through "mouse hovers". (Results citation checking; Discussion). As of 2024-03-13 experiment; Original interface telemetry; hover proxy rather than verified external reading. ^f2

## Views

Ding and coauthors: Interpret lower trust among citation checkers through trust-as-anti-monitoring, suggesting skeptical users verify more. Associational mechanism interpretation. ^v1

## Summary

The experiment varies citation presentation around short GPT-4 answers to participant questions. Links in the relevant-citation condition are produced by a subsequent web search; the manipulation therefore does not establish that the links were used to generate the answer or support every claim. Citation presence increases perceived trust, while the reported one-versus-five comparison is nonsignificant. Random links reduce ratings relative to relevant links. Recorded citation checking is uncommon at the answer level and is operationalized through hovering, which is weaker than demonstrating that a source was read or a claim verified. Participants provide repeated questions and trust ratings, so independence assumptions matter for any reanalysis. The participant count is internally inconsistent: stated total is 303, whereas displayed group counts sum to 305. Inherited dot analysis, retained as analyst inference: credibility signaling, citation existence and evidence entailment need separate evaluation; the self-selected negative association between checking and trust does not identify the effect of verification itself. The relevant links are the first search results rather than a hand-verified evidence set. Participants ask ten questions, which creates repeated answer ratings within people. Consequently, source accuracy, link relevance, participant skepticism and actual checking behavior can vary together; separating their contributions would require stronger measurement or reanalysis rather than a single trust score.

## Key numbers

- 0, 1 or 5 links; maximum 3 sentences (Experiment; f1).
- 193 checks; reported 9.77% (Results citation checking; f2).

## Methods and limits

- Trust ratings are not correctness or appropriate reliance; search relevance does not establish entailment; hover proxy and repeated measures require care.

## Source check

- Do not call the operational measure source reading.
- Group counts 108+96+101=305 conflict with stated 303; preserve discrepancy.
- Draft's criticism of unclustered published commands remains inherited dot analysis, not reverified code inspection.
