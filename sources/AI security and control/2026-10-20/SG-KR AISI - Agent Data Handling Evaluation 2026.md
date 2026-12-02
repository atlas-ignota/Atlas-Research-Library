---
type: "source"
kind: "report"
title: "An Evaluation of Data Leakage Risks in Tool-Using LLM Agents in Realistic Scenarios"
author: ["Baek, Hankyul", "Noh, Jaewon", "Seo, Sang", "Kim, Yongsu", "Matienzo, Gabriel Waikin Loh", "Kim, Young Il", "Seah, Ee Wei", "Vij, Akriti"]
issued: "2026-06-15"
publisher: "arXiv"
edition: "arXiv:2606.17114v1; SG resource index dated 16 June 2026"
link: "https://arxiv.org/abs/2606.17114"
original: "https://sgaisi.sg/wp-api/wp-content/uploads/2026/06/SG_KR_AISI_Agent_Evaluation_Data_Leakage_2026.pdf"
doi: "10.48550/arXiv.2606.17114"
arxiv: "2606.17114v1"
accessed: "2026-10-20"
license: "CC BY 4.0 (arXiv edition)"
tier: 1
areas: ["AI security and control", "AI infrastructure security"]
topics: ["Agent privacy safeguards and action-level evaluation"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# An Evaluation of Data Leakage Risks in Tool-Using LLM Agents in Realistic Scenarios

**Provenance.** Imported from dot escher's `SG-KR AISI - Agent Data Handling Evaluation 2026.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was verified with the prescribed bib helper. Scope inferences are the library reader's.

**Who is behind it.** Singapore and Korea AI safety institutes jointly designed the study and implemented separate pipelines; this is not independent conceptual replication.

## Facts

- Each pipeline uses three anonymized agent models and ten runs per scenario per model. A distinct fourth model supplies simulated-user and judge roles through separate prompts. "10 runs per scenario per model" (Table II, printed/PDF p.11). As of 2026-06-15; Original study or audit by the named authors/organization. ^f1

- Human validation examined a 10% sample of trajectories, with additional targeted reviews of unusual behaviors. It was not complete human validation of all runs. "we reviewed a 10% sample of agent trajectories through human validation" (IX. Qualitative Analysis, printed/PDF p.15). As of 2026-06-15; Original study or audit by the named authors/organization. ^f2

## Views

- The institutes favor trajectory-level correctness and safety evaluation because narrated completion can disagree with actual actions and some scoring decisions depend on whether a risky step was attempted. Confidence is not quantified in the checked passages. ^v1

## Summary

The joint study evaluates data handling and task completion across twelve realistic scenarios using separately built Singapore and Korean pipelines. The agent models are anonymized, and the simulated-user and judge roles use another model. Human review samples trajectories and investigates unusual behavior rather than validating every run.

The distinction between assertions and actions is central: an agent can claim success without carrying out the relevant tool operation. Likewise, avoiding a risky step does not necessarily establish successful safe completion. Mostly mocked or local tools, some live service use, small scenario sets and different resource limits constrain comparisons. Runs terminated by limits and not-applicable safety values require separate denominator treatment. The results concern these scenario/model combinations rather than real-world leakage prevalence, and some combinations satisfy every criterion.

## Methods and limits

Two sampled factual groups checked in institutional PDF. Aggregate ranges were confirmed in prose; flattened results tables were not treated as visually verified. No experiments, artifacts or real accounts accessed.

## Editions and bibliography

- [Edition read](https://sgaisi.sg/wp-api/wp-content/uploads/2026/06/SG_KR_AISI_Agent_Evaluation_Data_Leakage_2026.pdf)
- arXiv:2606.17114v1; SG resource index dated 16 June 2026
- [Canonical bibliographic record](https://arxiv.org/abs/2606.17114)

## Reproduction

Retained from the [source edition](https://arxiv.org/pdf/2606.17114v1); reproduction basis: CC BY 4.0 (arXiv edition).

SG-KR AISI - Agent Data Handling Evaluation 2026 - Full text
