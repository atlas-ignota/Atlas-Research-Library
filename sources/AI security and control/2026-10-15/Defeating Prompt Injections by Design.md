---
type: "source"
kind: "paper"
title: "Defeating Prompt Injections by Design"
author: ["Debenedetti, Edoardo","Shumailov, Ilia","Fan, Tianqi","Hayes, Jamie","Carlini, Nicholas","Fabian, Daniel","Kern, Christoph","Shi, Chongyang","Terzis, Andreas","Tramèr, Florian"]
issued: "2025-03-24"
publisher: "arXiv"
link: "http://arxiv.org/abs/2503.18813"
doi: "10.48550/arXiv.2503.18813"
arxiv: "2503.18813"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Defeating Prompt Injections by Design

## Provenance

Imported from `dot escher 2026-10-15/CaMeL - Policy Gates and Side-Channel Boundaries.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Google/DeepMind/ETH security researchers evaluate their own design: relevant expertise, publication and adoption incentives; not independent validation.

## Facts

- Trusted prompt/memory, isolated planning and capability-tagged data underpin enforcement: policy denial means “execution is halted” (§§3,5; Figure 4). As of 2025-03-24; original source statement. ^c2imp20261015-11-f1

- Figure 10 conditions policy-trigger rates on “successfully solved tasks”; declassification risks approval fatigue (§9.2). As of 2025-03-24; original source statement. ^c2imp20261015-11-f2

## Views

Authors favor defense-in-depth. Library note: useful tool-call mediation, not cessation assurance. ^c2imp20261015-11-v1

## Summary

CaMeL mediates tool calls with policies and halts execution when a policy denies a call. Its assurance therefore depends on the policy, the capability labels and the trusted execution structure. Some policy-trigger results condition on successfully completed tasks, so their denominator matters when comparing security and utility. The sampled passages establish an enforcement design and a reporting qualification; they do not establish rollback of earlier effects or universal protection against every side channel.

## Key numbers

- Trusted prompt/memory, isolated planning and capability-tagged data underpin enforcement: policy denial means “execution is halted” (§§3,5; Figure 4). As of 2025-03-24; original source statement.

- Figure 10 conditions policy-trigger rates on “successfully solved tasks”; declassification risks approval fatigue (§9.2). As of 2025-03-24; original source statement.

## Methods and limits

Default AgentDojo attacks, not demonstrated adaptive evaluation. Utility denominator/repetitions unresolved. Text-only attacks excluded; prior side effects lack rollback (§§3.1,5.4,6.3).

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://arxiv.org/html/2503.18813v2
