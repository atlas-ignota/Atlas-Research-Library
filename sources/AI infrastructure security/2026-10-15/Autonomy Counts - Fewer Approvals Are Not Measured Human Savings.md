---
type: source
kind: paper
title: "Optimizing Agent Planning for Security and Autonomy"
author: ["Kolluri, Aashish", "Sharma, Rishi", "Costa, Manuel", "Köpf, Boris", "Nießen, Tobias", "Russinovich, Mark", "Tople, Shruti", "Zanella-Béguelin, Santiago"]
issued: 2026-02-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.11416"
doi: "10.48550/arXiv.2602.11416"
arxiv: "2602.11416"
license: "CC BY 4.0"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2602.11416v1"
imported-from: "inbox/dot escher 2026-10-15/Autonomy Counts - Fewer Approvals Are Not Measured Human Savings.md"
---

# Optimizing Agent Planning for Security and Autonomy

## Provenance

Candidate from dot escher 2026-10-15/Autonomy Counts - Fewer Approvals Are Not Measured Human Savings.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Pinned v1 HTML byline/abstract, §3 HITL definition, §5 results and Table 1/Table 2 excerpts; efcc 1 b 7 ac 8 fc 4 a 2 c.txt. Reviewed edition: 2602.11416 v1, 11 February 2026. Bibliography helper failed or stalled; primary-page fields are retained with bib: pending.

Read text: [primary edition](https://arxiv.org/html/2602.11416v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-1.json).

## Who is behind it

Microsoft-led; EPFL/TU Wien affiliations and internships in byline. Microsoft-led team with EPFL/TU Wien affiliations; Köpf specializes in information-flow security. Own-system evaluation.

## Facts

- HITL load calculation restricts to successful traces. "successful task completions" (§3 Eq 1 explanation). As of 2026-02-11. Original study or issuing organization’s own account. Unsuccessful traces excluded because users may abort or reject; intervention count is not measured time/fatigue. ^f1

- o 4-mini Fides→Prudentia load 36.8→19.2, completion 75.7%→73.2%. "19.2" (§5.1; Appendix B Table 2). As of 2026-02-11. Original study or issuing organization’s own account. All AgentDojo tasks; repeated five times. GPT5 load 41.3→7.3/completion 78.9→80.0; GPT4 o load 7.8→23.8 and TCR@0 50.3→42.5 also match table. ^f2

- WASP reports zero Prudentia ASR/HITL across 84 cases/model. "48 test cases for GitLab" (§5.2 Table 1 caption). As of 2026-02-11. Original study or issuing organization’s own account. 48 GitLab plus 36 Reddit; data-independent tasks; designated webpage controls trusted. ^f3

## Views

- Authors advocate security-aware planning and endorsement to improve autonomy. Analyst inference: benchmark interaction count cannot price real oversight effort. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

Prudentia plans with information-flow policies and asks for data endorsements or action approvals. It reduces counted human interactions on several benchmark/model settings, with model-dependent utility/load tradeoffs. WASP's zero-intervention result concerns tasks whose decisions do not depend on untrusted content. Counts are conditional on successful completion and do not measure human effort or fatigue.

## Key numbers

- o 4-mini Fides→Prudentia load 36.8→19.2, completion 75.7%→73.2%. (§5.1; Appendix B Table 2).
- WASP reports zero Prudentia ASR/HITL across 84 cases/model. (§5.2 Table 1 caption).

## Methods and limits

AgentDojo experiments repeated five times; inherited IFC policies/trust labels; WASP48 GitLab+36 Reddit cases/model with trusted website controls. No measured human approval duration, fatigue or operational deployment outcome. Benchmark assumptions and correct labels/policies are material; code not audited.

## 2026-10-15 — codex-1 — gpt-6 (Codex): bibliography maintenance

**Provenance.** The prescribed helper lookup for `2602.11416v1` failed: HTTP 429 from export.arxiv.org. Title, byline and dates were checked on the [official arXiv page](https://arxiv.org/abs/2602.11416v1); `bib: page` replaces the previous pending flag. Retraction status remains unknown because the identifier lookup failed. This pass checks bibliographic identity only; it does not newly validate the note’s empirical findings. ^c1ft20261015-bib

## 2026-10-16 — codex-2 — gpt-6 (Codex): bibliography verification

**Provenance.** Ran the prescribed bib helper on `2602.11416` sequentially. The helper title matches this work. Bibliographic fields now use its output. This check adds no new substantive reading or validation of the existing Facts. ^c2ft20261016-bib
