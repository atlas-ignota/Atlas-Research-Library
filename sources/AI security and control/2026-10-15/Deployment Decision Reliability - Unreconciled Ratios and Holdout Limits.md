---
type: source
kind: paper
title: "Deployment Decision Reliability: A Generalizability-Theory Framework for Sizing Long-Horizon Agent Evaluations"
author: ["Srinivasan, Vasundra"]
issued: 2026-08-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.11323"
original: "https://arxiv.org/html/2608.11323v1"
doi: "10.48550/arXiv.2608.11323"
arxiv: "2608.11323"
accessed: 2026-10-15
license: "CC BY-NC-ND 4.0"
tier: 3
areas: ["AI security and control"]
topics: ["Evaluation statistics and benchmark reviews"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2608.11323v1"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Deployment Decision Reliability - Unreconciled Ratios and Holdout Limits.md"
---

# Reliability estimates need reconciliation

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-a.json.

Complete v1 HTML/PDF text read; code/data uninspected. Bibliographic verification pending.

## Who is behind it

Srinivasan's enterprise-evaluation preprint; independent-researcher/Stanford affiliation self-described.

## Facts

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Trace reanalysis includes "three frontier agents" on τ²-bench: 150 tasks, four trials/task (§4). TheAgentCompany uses 17 agents/175 tasks; AppWorld 18 configurations/750 tasks. ^f1

- "50 random 70/30 splits" (§3) yield reported action-check projected/held-out correlation −0.90 (§5.4), not prospective deployment validation. ^f2

- TheAgentCompany gap ratio is "<0.001" (Table 1, p6) versus "0.38" (§5.5, p7), despite the same stated diagnostic. PDF text preserves this unresolved discrepancy. ^f3

- The "target" coefficients are ≥0.85 for rankings, ≥0.90 for absolute thresholds (§1), not demonstrated safety levels. ^f4

## Views and limits

Srinivasan advocates difficulty-conditioned, held-out reporting. Useful agenda, but inconsistent ratios prevent treating the numerical conclusions as established. Main-effect variance excludes agent×task interactions; low main effects do not establish model irrelevance. Small agent populations and exchangeable-check assumptions limit generalization (§7). Training-cell fits and retrospective holdouts do not validate future deployment decisions. ^v1
