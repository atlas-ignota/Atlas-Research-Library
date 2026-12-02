---
type: "source"
kind: "paper"
title: "Design and Evaluation of Multi-Agent AI Oracle Systems for Prediction Market Resolution"
author: ["Kota, Tarun"]
issued: "2026-05-29"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.30802"
arxiv: "2605.30802"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Reliability of multi-agent AI teams"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Design and Evaluation of Multi-Agent AI Oracle Systems for Prediction Market Resolution

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Tarun Kota, Yale University. Proposer tests own oracle framework.

## Facts

- Agents receive identical evidence : one date-filtered Exa packet per question. This controls information access but preserves shared retrieval failures. Source text: "identical evidence" (§3.2). source edition 2026-05-29; original documented statement; checked 2026-10-15. ^c2i-20261015-059-f1
- Table3 reports weighted aggregation 83.43% and deliberation 76.11% over 1,189 questions; these concern past-event resolution, not forecasting. Source text: "1,189 questions" (See source section named in statement). source edition 2026-05-29; original documented statement; checked 2026-10-15. ^c2i-20261015-059-f2

## Views

Author attributes deliberation losses to persuasive error propagation and recommends confidence/unanimity-based escalation. Those are hypotheses to test, not deployment guarantees. The reported 97.87% accuracy on 563 unanimous/high-confidence rows still includes errors and excludes over half the workload. ^c2i-20261015-059-v1

## Summary

Model identity is inconsistent: methods name GPT-5-nano, results label GPT-4o. Table5 labels its comparison weighted but reports 117 versus 37 discordances, matching Table4's majority row rather than weighted 123 versus 37.

Within-deliberation revisions net only two fewer correct individual answers; this alone does not explain the larger between-architecture gap. Require matched initial outputs and accounting before causal attribution.

Human arbitration effectiveness, costs and adversarial evidence robustness are not measured. Correlated failures under shared retrieval do not establish a universal ceiling on architectures.

## Key numbers

- Table3 reports weighted aggregation 83.43% and deliberation 76.11% over 1,189 questions; these concern past-event resolution, not forecasting. (See source section named in statement).

## Methods and limits

Dot reading record: Read main/tables; appendix/code uninspected. Yale thesis/preprint; system-design advocacy, reporting inconsistencies require replication.

Importer check of two quoted Facts blocks and source identity. Retained assessment/methods prose outside checked facts remains draft material unless separately mentioned in this audit.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read main/tables; appendix/code uninspected. Yale thesis/preprint; system-design advocacy, reporting inconsistencies require replication.

## Versions and access

- https://arxiv.org/html/2605.30802v1
