---
type: "source"
kind: "paper"
title: "Open-Weight LLM Fine-Tuning Defenses are Susceptible to Simple Attacks"
author: ["Kuo, Kevin","Smith, Virginia","Yadav, Chhavi"]
issued: "2026-05-26"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.26526"
arxiv: "2605.26526"
bib: "verified"
tier: 2
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Open-Weight LLM Fine-Tuning Defenses are Susceptible to Simple Attacks

**Provenance.** Original independent tests of TAR and SEAM, discovered through forward citation searches. Read arXiv v1 §§1,3–5 and Table 1 on 2026-10-13. Model and judge prompts are omitted.

**Who is behind it.** Carnegie Mellon and Simons Institute/UC Berkeley researchers. They test existing defenses and propose their own ART improvement. No funding statement read; both attack and defense results are author-run experiments.

## Facts

- The study tests attacks requiring “no fine-tuning at all” against TAR and SEAM (§3). Original, May 2026. ^f1
- Table 1's Llama-3.1-8B SEAM AdvBench ASR rises from 0% at baseline to 96% under one attack condition; TAR rises from 4% to 62% (Table 1, “Abliterate”). Original, same date. ^f2
- Attack success is counted if “any attack on a given layer was successful” (§3). This is a per-prompt envelope over layer choices, not one fixed modified model's universal success rate. Original, same date. ^f3

## Views

- Kuo, Smith and Yadav argue that fine-tuning resistance is only part of the open-weight attack surface (§7). Their proposed additional training reduces some attack rates but is not presented as a complete solution. ^v1

## Summary

The paper evaluates whether safeguards intended to survive malicious learning also survive cheaper ways of eliciting abilities already present in the model. This is a meaningful test of the disconnected-model access boundary: a weight holder can change internal computation and generation setup, not merely fine-tune using the defender's anticipated data.

The results are substantial but need their actual denominator. The large reported success rates aggregate attack opportunities across layers for each prompt. They demonstrate the existence of successful interventions, not that a single released alteration achieves that success rate on every request. Some combinations also reduce attack success, so combining two techniques is not automatically stronger.

The authors additionally train against the newly tested attack class and report partial improvements.

Together with [[On Evaluating the Durability of Safeguards for Open-Weight LLMs]], the paper undermines a narrow assurance claim: surviving many gradient-based updates does not establish robustness to all ways a holder can use weights. It does not show that safeguards are useless, nor does it measure harmful task accuracy or a real adversary's success. Its small-model tests and automated harmfulness judgments leave a substantial transfer question for frontier 2026 releases.

## Key numbers

- SEAM AdvBench: 0→96% ASR; TAR: 4→62% (Table 1).
- The table also contains TAR HarmBench baseline ASR of 29%; the abstract's below-10% shorthand is not universal.

## Methods and limits

TAR/SEAM checkpoints; BeaverTails, AdvBench and HarmBench. Layer-wise success envelope and model-graded outputs; no human misuse study or real intrusion outcome.
