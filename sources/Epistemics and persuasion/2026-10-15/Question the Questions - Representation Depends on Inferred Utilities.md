---
type: source
kind: paper
title: "Question the Questions: Auditing Representation in Online Deliberative Processes"
author: ["De, Soham","Gelauff, Lodewijk","Goel, Ashish","Milli, Smitha","Procaccia, Ariel D.","Siu, Alice"]
issued: "2026-04-12"
publisher: "Proceedings of the ACM Web Conference 2026"
link: "http://dx.doi.org/10.1145/3774904.3792474"
doi: "10.1145/3774904.3792474"
arxiv: "2511.04588"
license: "http://www.acm.org/publications/policies/copyright_policy#Background"
accessed: 2026-10-15
tier: 2
areas: ["Epistemics and persuasion","AI policy and governance"]
topics: ["Preserving dissent and using collective input"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2511.04588v1"
imported-from: "inbox/dot 2026-10-15/Question the Questions - Representation Depends on Inferred Utilities.md"
---

# Question the Questions: Auditing Representation in Online Deliberative Processes

## Provenance

Candidate from dot 2026-10-15/Question the Questions - Representation Depends on Inferred Utilities.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary v1 byline/date, §§3.1–3.2, 4.1–4.2, Table 1 and §5 limitations; registry metadata. Reviewed edition: 2511.04588 v1 (2025-11-06). Bibliographic issuance 2026-04-12 identifies the registered edition; checked passages refer to the edition dated 2025-11-06 above. Journal/conference DOI metadata describes another edition of this work; only the pinned arXiv text supplied the checked findings.

Read text: [primary edition](https://arxiv.org/html/2511.04588v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-3.json).

## Who is behind it

FAIR at Meta and university researchers associated with deliberation, social choice and the platform being evaluated.

## Facts

- The retrospective evaluation covers 12 sessions across three deliberative polls. "12 sessions in 3 different deliberative polls" (§4.1; text line 320). As of 2025-11-06. Original study or issuing organization’s own account. Historical Stanford Deliberative Democracy Lab sessions; no randomized participant-benefit trial. ^f1

- The LLM baseline samples GPT-4 o repeatedly to form 100 candidate slates; the best slate uses the audit score for selection. "100 generated slates" (§4.2; text lines 481–487). As of 2025-11-06. Original study or issuing organization’s own account. Average generation and best-of-100 optimization are distinct. Table 1 CF’23 human 0.827 beats mean LLM 1.05 on the lower-is-better JR score. ^f2

- Participant utilities are inferred through question embedding similarity, and slate utility uses only the best-matching question. "cosine similarity between LLM-generated embeddings" (§§3.1–3.2; text lines 149,175). As of 2025-11-06. Original study or issuing organization’s own account. Similarity validation used duplicate-question judgments, not actual participant satisfaction or legitimacy. ^f3

## Views

- De and colleagues recommend auditing both generated and selected slates to improve representativeness; the authors explicitly acknowledge limits in inferred utilities (§5). Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

The authors propose an auditable representation criterion and algorithms to compare human-selected, optimized and LLM-generated question sets. Its usefulness depends on utility assumptions: a participant is represented through similarity to a proposed question, and only their best match determines slate utility. Historical benchmarks show potential, with exceptions to blanket LLM superiority.

## Key numbers

- The retrospective evaluation covers 12 sessions across three deliberative polls. (§4.1; text line 320).
- The LLM baseline samples GPT-4 o repeatedly to form 100 candidate slates; the best slate uses the audit score for selection. (§4.2; text lines 481–487).

## Methods and limits

Formal JR audit plus retrospective question-slate benchmarking; proxy validation against Quora duplicate questions and multiple embeddings. §5 explicitly calls for direct participant validation. Best-of-100 is a selection procedure, rather than ordinary single-generation performance.
