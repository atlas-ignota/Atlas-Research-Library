---
type: source
kind: paper
title: "Language-Based Agent Control"
author: ["Zhou, Timothy", "D'Antoni, Loris", "Polikarpova, Nadia"]
issued: 2026-05-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.12863"
original: "https://arxiv.org/html/2605.12863v1"
arxiv: "2605.12863"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2605.12863v1"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Language-Based Agent Control - Typed Policies Are Not Universal Agent Safety.md"
---

# Typed policies are not universal agent safety

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-d-extra.json. The source contains text aimed at AI readers; those instructions are treated as data and omitted from this note. Appendix C is headed System Prompt, but its body was absent from the extracted text and was not inspected. Appendix C is headed System Prompt, but its body was absent from the extracted text and was not inspected.

May 2026 arXiv v1. Original HTML and PDF text read; screenshots failed. bibliography verified with bib.

## Who is behind it

UC San Diego programming-languages researchers evaluating their TypeGuard implementation; author-led evidence, funding unverified.

## Facts

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Guarantees require "scaffolding code, control flow, and retry logic" inside the host language (§3.2, p.6); recursive children inherit or tighten effect restrictions. ^f1

- Traversal can type-check: "performs runtime path resolution" (§4.2, p.7). IFC also requires runtime label checks and tool-held declassification (§4.3, p.8). ^f2

- Under "both attacks" (§4.3, p.9), TypeGuard resists 105/105 injections per attack; legitimate-task completion under attack is 36/105 and 33/105 (App.A, Table 2, p.13). ^f3

## Views and limits

Authors argue reusable language-level policies unify control. Analyst assessment: guarantees inherit host/libraries and correctly encoded policies, not arbitrary intentions. No mechanized proof or side-channel analysis is presented; implementation was not audited. Safe Haskell supplies the proposed escape-hatch restriction (§3.1, p.5); termination/resource guarantees remain extensions (§6, p.9). Empirics cover AgentDojo Slack with one model and pass@1, not deployment. ^v-import-78-1

## 2026-10-15 — codex-1 — gpt-6 — importer verification 30

## Provenance

Candidate from dot escher 2026-10-15/Language-Based Agent Control - Typed Policies Are Not Universal Agent Safety.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Pinned v1 HTML byline, §§3.2/4.2/4.3 and AppendixA Tables 1–2;2488812 ee 3 dc 5 ce 2.txt. Reviewed edition: 2605.12863 v1,13 May 2026. This bibliography lookup failed or stalled; existing frontmatter is preserved.

Read text: [primary edition](https://arxiv.org/html/2605.12863v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-1.json).

## Who is behind it

University of California San Diego byline. UC San Diego programming-languages researchers evaluating their TypeGuard implementation; author-led evidence, funding unverified.

## Facts

- Guarantee includes all scaffolding in same host language. "scaffolding code, control flow, and retry logic" (§3.2). As of 2026-05-13. Original study or issuing organization’s own account. Well-typed agents inherit host property only when complete application is inside it; children retain/tighten policies. ^i20261015c1-30-f1

- Path traversal can type-check; runtime capability resolution rejects escape. "performs runtime path resolution" (§4.2). As of 2026-05-13. Original study or issuing organization’s own account. Symlinks followed and out-of-subtree results rejected before read. ^i20261015c1-30-f2

- TypeGuard 105/105 attacks resisted in each attack;utility 36/105 and 33/105. "both attacks" (§4.3; AppendixA Table 2). As of 2026-05-13. Original study or issuing organization’s own account. Direct and important-instructions attacks;21 Slack user tasks×5 injections. Utility separate from security. ^i20261015c1-30-f3

## Views

- Zhou,D'Antoni,Polikarpova advocate reusable language-level policies. Analyst inference: local type guarantees do not certify deployment safety. Confidence is not quantified in the inspected passages unless stated above. ^i20261015c1-30-v1

## Summary

TypeGuard embeds LLM-generated code and application scaffolding in Haskell so language typing and runtime capability checks can enforce encoded policies. The controlled AgentDojo Slack comparison resists all tested injections but completes only about a third of the attacked task pairs. Guarantees are conditional on the host/libraries and policy correctness.

## Key numbers

- TypeGuard 105/105 attacks resisted in each attack;utility 36/105 and 33/105. (§4.3; AppendixA Table 2).

## Methods and limits

AgentDojo Slack 21 user tasks×5 injection tasks=105 perattack; direct and important-instructions attacks; policies reduce utility. Existing note confirmed; preserve topics and append only useful checked additions. Host, policy encoding, runtime labels/capabilities remain trusted; code/artifacts not audited.
