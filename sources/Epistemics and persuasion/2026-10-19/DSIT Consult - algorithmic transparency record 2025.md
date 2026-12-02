---
type: "source"
kind: "webpage"
title: "DSIT: Consult"
author: ["Cabinet Office","Department for Science, Innovation and Technology","Government Digital Service"]
issued: "2025-05-14"
publisher: "GOV.UK"
link: "https://www.gov.uk/algorithmic-transparency-records/dsit-consult"
accessed: "2026-10-19"
license: "Open Government Licence v3.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Public-comment manipulation and AI consultation analysis"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# DSIT: Consult

**Provenance.** Official Algorithmic Transparency Recording Standard record v3.0, published 14 May 2025. Read architecture, human review, evaluation and risks. It labels the product pre-deployment/early development; later live evaluations are separate works and supersede any inference that this record describes October 2026 deployment status.

**Who is behind it.** The government team developing the product reports its own model, workflow and evaluations. It has incentives to demonstrate savings and useful performance. The record acknowledges model bias, opacity, specialist-language mistakes and legal/process concerns.

## Facts

- **Purpose.** Consult is an "analytical aide tool" (3.1, Process integration). Officials review outputs and can edit theme mappings; the record says it does not make policy decisions. Original specification, May 2025. ^f1

- **Mechanism.** Its pipeline includes question expansion, sentiment classification, topic generation/condensation/refinement and mapping (4.1.1). "The process involves the de-duplication and combination of similar topics" describes topic condensation. It does not establish de-duplication of people, identities or submissions. Original, May 2025. ^f2

- **Implementation.** The listed model is "GPT-4o (Internal Azure Instance)" (4.1.4); ThemeFinder supplies capabilities and Consult the application (4.1.1). The record says the base model was not further trained or fine-tuned (4.2.9). Original specification, May 2025. ^f3

## Views

- **DSIT:** expects faster and cheaper initial analysis to free staff for interpretation, while requiring domain expertise and output assurance (2.3, 3.1, 5.2). The record's early comparison and cost claims are developer-reported, not an independent production impact study. ^v1

## Summary

The transparency record describes Consult as a structured LLM pipeline that turns free-text consultation answers into themes and response-level labels, with human review and editing. ThemeFinder is the underlying capability package; Consult is the application for reviewing and displaying results. Topic condensation combines similar proposed topics, which is a different operation from counting unique respondents or identifying fake participants.

The declared workflow is deliberately assistive: civil servants interpret themes in context and conduct further analysis before writing consultation reports. The record acknowledges risks from proprietary models, ambiguous language, bias and legal obligations to consider responses appropriately. It reports early historical-data evaluations and large efficiency gains, but identifies the tool as pre-deployment. Later Scottish and DWP reports provide more informative live-evaluation evidence. None of the functions specified here is an identity-verification mechanism, and its architecture is not evidence that fraudulent headcount has been solved.

## Key numbers

- The record describes a November 2024 human comparison; later live-evaluation scores belong to their own reports.

## Methods and limits

- Developer-provided and dated pre-deployment specification; not a current inventory or independent audit.
- Do not transfer topic de-duplication into an inference about unique people.
