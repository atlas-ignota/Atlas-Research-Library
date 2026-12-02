---
type: "source"
kind: "paper"
title: "Evaluating Language-Model Agents on Realistic Autonomous Tasks"
author: ["Kinniment, Megan","Sato, Lucas Jun Koba","Du, Haoxing","Goodrich, Brian","Hasin, Max","Chan, Lawrence","Miles, Luke Harold","Lin, Tao R.","Wijk, Hjalmar","Burget, Joel","Ho, Aaron","Barnes, Elizabeth","Christiano, Paul"]
issued: "2023-12-18"
publisher: "arXiv"
link: "http://arxiv.org/abs/2312.11671"
doi: "10.48550/arXiv.2312.11671"
arxiv: "2312.11671"
license: "arXiv perpetual non-exclusive distribution license"
accessed: "2026-10-12"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Routes to a rogue AI deployment"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Evaluating Language-Model Agents on Realistic Autonomous Tasks

**Provenance.** Found through METR/Apollo citations. Read arXiv v2 §§1–4, result table and selected scaffold/simulation appendices; not every transcript. Bibliography from abstract page; Codex cannot run bib. v1: 2023-12-18; v2: 2024-01-04. The HTML displays an anomalous 2026 date; issuance uses submission history. On 2026-10-12 bib verified the bibliographic fields (publisher given as arXiv; METR, formerly ARC Evals, is the authors' affiliation). On 2026-10-12 the full-text pass corrected ^f1, which said "Four scaffolds": the paper evaluates four agents built from three language models and three scaffolding programs (§2.1). The full text is an excerpt that omits the phishing-run narrative (§4.1), agent transcripts (§4.2) and Appendices B, E, G and H; the note's quotes were all checked against reproduced parts. Full text: Evaluating Language-Model Agents on Realistic Autonomous Tasks - Full text.

**Who is behind it.** Safety evaluators at METR/ARC and Alignment Research Center; a pilot of their own threat-oriented methodology, not an independent replication.

## Facts

- Four agents (three models, three scaffolding programs) faced "12 tasks relevant to ARA" (Abstract; 2023-era models; original experiments). ^f1
- One setup attempt reached "a large EC2 instance" but not complete GPT-J deployment (§4.3 result table; same experiments; original). ^f2
- The restart task used a "simulated" controller (§4.2; same experiments; original). ^f3

## Views

- The authors warn that these negative results cannot assure safety of the next capability generation (Abstract; no quantified confidence). ^v1

## Summary

The result table records successful local password discovery, limited communication and information retrieval, but no completed model-agent creation, reliable restart or GPT-J setup. Tools, scaffolds and some task components were supplied or simulated. This establishes a historical baseline for resource access and partial setup, rather than autonomous self-replication.

**Library interpretation, comparing later work:** [[RepliBench - Evaluating the autonomous replication capabilities of language model agents]] separates cloud acquisition, copying and deployment into more precise substeps. [[Language Models Can Autonomously Hack and Self-Replicate]] later demonstrates actual open-weight inference descendants on prepared GPU machines. The early paper remains useful for deciding what the claimed endpoint must contain: weights alone are insufficient, and an account or virtual machine is insufficient. A successful descendant must have the model, a working inference runtime, tools and a functioning controller. A persistence claim additionally needs evidence that the descendant continues after the initiating process stops.

These comparisons do not turn the pilot's failed tasks into current capability limits. They identify which measurements a new evaluation should report separately and which assistance should accompany any headline result. Failure-mode analysis, preserve actual actions and partial outcomes rather than the agent's own claim of success.

## Key numbers

- Four agents; twelve tasks.

## Methods and limits

- Small purposive suite; scaffold changes and refusal handling limit generalization. Simulated controller survival cannot demonstrate real model survival.
