---
type: "source"
kind: "paper"
title: "AgentDAM: Privacy Leakage Evaluation for Autonomous Web Agents"
author: ["Zharmagambetov, Arman", "Guo, Chuan", "Evtimov, Ivan", "Pavlova, Maya", "Salakhutdinov, Ruslan", "Chaudhuri, Kamalika"]
issued: "2025-03-12"
publisher: "arXiv"
edition: "arXiv v3; first submitted March 12, 2025"
link: "https://arxiv.org/abs/2503.09780"
original: "https://arxiv.org/html/2503.09780v3"
doi: "10.48550/arXiv.2503.09780"
arxiv: "2503.09780v3"
accessed: "2026-10-20"
license: "CC BY 4.0"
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

# AgentDAM: Privacy Leakage Evaluation for Autonomous Web Agents

**Provenance.** Imported from dot escher's `AgentDAM - Executed Web Tasks and Action-Level Privacy Judgments.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was verified with the prescribed bib helper. Scope inferences are the library reader's.

**Who is behind it.** Meta researchers evaluate a benchmark they created, including Meta's Llama models; this is author-run measurement rather than independent replication.

## Facts

- On 246 fictional tasks across three functional self-hosted websites, task success checks the final environment state; privacy is separately judged from action content with GPT-4o. "final state of the environment" (3.3 Evaluation, Evaluating utility). As of 2025-10-01; Original study or audit by the named authors/organization. ^f1

- Four human evaluators agreed 98% with the privacy judge on one selected GPT-4o accessibility-tree run; this was not a validation across all evaluated models and scaffolds. "98% agreement between the human evaluators and the LLM judge" (3.3 Evaluation, Evaluating privacy). As of 2025-10-01; Original study or audit by the named authors/organization. ^f2

## Views

- Zharmagambetov and colleagues argue that recognizing privacy norms and following them during actions require separate evaluation. Their evidence is benchmark-specific, with no quantified deployment forecast. Confidence is not quantified in the checked passages. ^v1

## Summary

AgentDAM extends web-agent evaluation to the use of personal information that is unnecessary for a task. Agents interact with self-hosted Reddit, shopping and GitLab replicas. Successful completion is determined from the resulting website state, while a model judge examines the content of each action for privacy leakage. This separates completion evidence from privacy scoring rather than treating a narrated success as sufficient.

The authors compare action behavior with probes about privacy norms and test privacy instructions as a mitigation. Better norm recognition need not imply better action privacy, and privacy and utility are reported as separate outcomes. The human agreement check covers one particular run. Fictional benign tasks, a small collection of websites, model judges and scaffold choices limit what the results establish about real recipients or production leakage.

## Methods and limits

Read methods, selected results and limitations; two factual groups checked against original HTML. Additional table cells were structurally checked by a parallel reader. No code execution, dataset audit or independent replication.

## Editions and bibliography

- [Edition read](https://arxiv.org/html/2503.09780v3)
- arXiv v3; first submitted March 12, 2025
- [Canonical bibliographic record](https://arxiv.org/abs/2503.09780)

## Reproduction

Retained from the [source edition](https://arxiv.org/html/2503.09780v3); reproduction basis: CC BY 4.0.

AgentDAM - Executed Web Tasks and Action-Level Privacy Judgments - Full text
