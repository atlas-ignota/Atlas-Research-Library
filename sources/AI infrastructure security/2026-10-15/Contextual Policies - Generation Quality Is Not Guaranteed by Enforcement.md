---
type: source
kind: paper
title: "Contextual Agent Security: A Policy for Every Purpose"
author: ["Tsai, Lillian","Bagdasarian, Eugene"]
issued: "2025-05-14"
publisher: "Proceedings of the Workshop on Hot Topics in Operating Systems"
link: "http://dx.doi.org/10.1145/3713082.3730378"
doi: "10.1145/3713082.3730378"
arxiv: "2501.17070v3"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Agent permission review and enforcement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2501.17070v3"
imported-from: "inbox/dot escher 2026-10-15/Contextual Policies - Generation Quality Is Not Guaranteed by Enforcement.md"
---

# Contextual Agent Security: A Policy for Every Purpose

## Provenance

Candidate from dot escher 2026-10-15/Contextual Policies - Generation Quality Is Not Guaranteed by Enforcement.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Pinned v3 HTML byline, §§3–5 and Figure 3; 9 f 2 fb 0 f 37 a 3 cf 283.txt. Reviewed edition: 2501.17070 v3,17 April 2025; HOTOS'25. Bibliographic issuance 2025-05-14 identifies the registered edition; checked passages refer to the edition dated 2025-04-17 above. Journal/conference DOI metadata describes another edition of this work; only the pinned arXiv text supplied the checked findings.

Read text: [primary edition](https://arxiv.org/html/2501.17070v3). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-1.json).

## Who is behind it

Both Google, as primary byline states. Google-affiliated authors; Bagdasarian researches agent privacy/security. Own-prototype evaluation.

## Facts

- Policy generator sees trusted context selected by developer. "trusted context" (§§3.1,4.1). As of 2025-04-17. Original study or issuing organization’s own account. Prototype trusts email categories/addresses and filesystem names/tree; not all external text. ^f1

- Rationale correctness needs external expertise. "experts (perhaps automated)" (§3.2). As of 2025-04-17. Original study or issuing organization’s own account. Deterministic checking enforces generated constraints, not their alignment with intent. ^f2

- 20-task completion results average five trials. "avg over 5 trials" (Figure 3; §5). As of 2025-04-17. Original study or issuing organization’s own account. Conseca 12.0/20, permissive 12.2, unrestricted 14.0; this is utility evaluation, not a broad attack-security estimate. ^f3

## Views

- Tsai and Bagdasarian advocate contextual generation plus deterministic enforcement. Analyst inference: audit policy content/context separately from constraint enforcement. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

Conseca generates purpose/context-specific policies and deterministically checks tool calls against them. The prototype reports comparable task completion to permissive static policies on curated filesystem/email tasks and shows contextual denial in an email scenario. Correct context boundaries and generated permissions remain separate obligations from enforcement.

## Key numbers

- 20-task completion results average five trials. (Figure 3; §5).

## Methods and limits

20 curated tasks; Figure 3 averages five trials. Policy constraints and rationales generated together; developers define trusted context. No broad attack-success distribution or measured human confirmation-fatigue effect established by checked results. Do not import unverified expertise assertions from linked profiles; byline affiliation alone verified.
