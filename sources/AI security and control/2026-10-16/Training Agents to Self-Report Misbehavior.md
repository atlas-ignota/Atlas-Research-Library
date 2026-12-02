---
type: "source"
kind: "paper"
title: "Training Agents to Self-Report Misbehavior"
author: ["Lee, Bruce W.","Chen Yueh-Han","Korbak, Tomek"]
issued: "2026-02-25"
publisher: "arXiv"
link: "https://arxiv.org/abs/2602.22303"
arxiv: "2602.22303"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Agent trace integrity and monitorability", "Model self-reports and introspective access"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2602.22303v1"
---

# Training Agents to Self-Report Misbehavior

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://arxiv.org/html/2602.22303v1). Scope: Byline/date/license, §§3.1,4.1,7.1; Figure 4 caption, Appendix J.8, acknowledgments; figures not visually inspected. Chen Yueh-Han is preserved literally from the byline because family-name order is unclear.

## Who is behind it

UPenn, NYU, MATS and OpenAI affiliations; MATS/OpenAI funding; own-method evaluation.

## Facts

- Training covers 45 scientific environments; authors find "no exact matches" between 926 training and 337 evaluation tool names (§3.1; Appendix J.8). Original experiments as of 2026-02-25. ^f1
- GPT-4.1 task-averaged posterior successful-undetected rate falls "from 56% to 6%"; each run uses 20 attack trajectories/task across 15 tasks (§4.1; Figure 4 caption). This is a posterior task mean, not a pooled observed fraction. Original experiments as of 2026-02-25. ^f2

## Views

- Lee, Chen Yueh-Han and Korbak frame the findings as a proof of concept limited to non-reasoning models and supervised fine-tuning (§7.1). ^v1

## Summary

Supervised reporting lowers estimated undetected attacks in selected tasks. Reporting does not interrupt harm; reasoning-model and reinforcement-learning generalization remain unresolved.

## Key numbers

45 training environments; 20 attack trajectories/task across 15 tasks (§§3.1,4.1).

## Methods and limits

No figure audit or replication.
