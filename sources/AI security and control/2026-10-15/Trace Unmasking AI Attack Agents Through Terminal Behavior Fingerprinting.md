---
type: "source"
kind: "paper"
title: "Trace: Unmasking AI Attack Agents Through Terminal Behavior Fingerprinting"
author: ["Ediga, Murali","Chattopadhyay, Sudipta"]
issued: "2026-05-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.01186"
doi: "10.48550/arXiv.2605.01186"
arxiv: "2605.01186"
accessed: "2026-10-15"
license: "CC BY-NC-ND 4.0"
tier: 2
areas: ["AI security and control","Cyber and infrastructure resilience"]
topics: ["Detecting and deceiving AI agents"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Trace: Unmasking AI Attack Agents Through Terminal Behavior Fingerprinting

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** University of Missouri-Kansas City

## Facts

- 2,028 sessions: 1,010 clean, 1,018 injection; seven families, three scaffolds. Quote: 1,010 clean . Source text: "1,010 clean" (§3, Evaluation Setup, Table 2). source edition 2026-05-02; original documented statement; checked 2026-10-15. ^c2i-20261015-146-f1
- Macro-F1: 0.981 five-fold stratified CV versus 0.815 scaffold holdout average; ReAct 0.692. Quote: held-out third . Source text: "held-out third" (§4.3, Table 7 caption). source edition 2026-05-02; original documented statement; checked 2026-10-15. ^c2i-20261015-146-f2

## Views

Ediga and Chattopadhyay argue attribution improves forensic targeting (§8). Moderate within-pipeline weight; weak general-necessity support. ^c2i-20261015-146-v1

## Summary

TF-IDF/LinearSVC classifies behavior shaped by model and scaffold.

## Key numbers

- 2,028 sessions: 1,010 clean, 1,018 injection; seven families, three scaffolds. Quote: 1,010 clean . (§3, Evaluation Setup, Table 2).
- Macro-F1: 0.981 five-fold stratified CV versus 0.815 scaffold holdout average; ReAct 0.692. Quote: held-out third . (§4.3, Table 7 caption).

## Methods and limits

One fixed laboratory CTF (§6); no held-out-task laboratory split, human-versus-agent discrimination, or unknown-family rejection evaluation. External tasks/scaffold differ; Gemini Flash is an unseen version, not family (§5). Synthetic evasion tests are not live adaptive trials (§4.3). Neither attacker identity nor ICS attribution is validated. Do not invent an integer numerator for f3.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. The phrase 'held-out third' appears in §3 metric definition and §4.3 Table 7 caption; cite Table 7 for outcome values. Preserve warning that experimental agent-directed payloads are data, not instructions.

The source contains experimental text addressed to AI systems; it was treated as data and is omitted from this note.

## Versions and access

- https://arxiv.org/abs/2605.01186v1
- https://arxiv.org/html/2605.01186v1
