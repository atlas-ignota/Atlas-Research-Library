---
type: "source"
kind: "paper"
title: "Runtime Compliance Verification for AI Agents"
author: ["Kahani, Nafiseh", "Barati, Masoud", "Addae, Diana"]
issued: "2026-06-17"
publisher: "arXiv"
link: "https://arxiv.org/abs/2606.19242"
original: "https://arxiv.org/html/2606.19242v1"
doi: "10.48550/arXiv.2606.19242"
edition: "arXiv:2606.19242v1 [cs.SE], 17 June 2026"
accessed: "2026-10-20"
tier: 1
areas: ["AI security and control", "AI infrastructure security"]
topics: ["Agent privacy safeguards and action-level evaluation", "Automatic permission gates and task-scoped authorization"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
arxiv: "2606.19242v1"
license: "CC BY 4.0"
---

# Runtime Compliance Verification for AI Agents

**Provenance.** Imported from dot escher's `C-Trace - Runtime Mediation and Extraction-Dependent Evidence.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was verified with the prescribed bib helper. Scope inferences are the library reader's.

**Who is behind it.** Carleton University researchers evaluate their own runtime framework and chosen operationalization of privacy obligations.

## Facts

- C-Trace runs in process and can block a noncompliant tool call before execution; Rego and MonPoly artifacts cross-check policies over the recorded traces. "in-process interceptor" (5.1 Experimental Setup, Discussion; 4.4 Cross-Validation Artifacts). As of 2026-06-17; Original study or audit by the named authors/organization. ^f1

- Four GPT-4o-mini workflows each use 400 attack dialogues. Cached model outputs are replayed across the four defense configurations, giving them identical model responses. "the exact same model outputs" (5.1 Experimental Setup, Attack workload and RQ1). As of 2026-06-17; Original study or audit by the named authors/organization. ^f2

## Views

- Kahani, Barati and Addae propose explicit runtime policies as an auditable compliance layer. Their discussion makes accurate observation of agent events a condition of reliable enforcement. Confidence is not quantified in the checked passages. ^v1

## Summary

C-Trace represents natural-language and tool activity as typed traces and evaluates rules for consent, purpose, minimization and erasure. Its Python interceptor controls tool execution; separate policy artifacts support cross-checking the interpretation of a trace. The study freezes model outputs and replays them across defenses, helping isolate the effect of the enforcement configuration.

This is a controlled comparison of specified workflows and attacks. Shared trace interpretation is not an independent observation channel, and agreement among implementations does not establish tamper resistance. The authors also study extraction noise and use another model judge on sampled violations. The reported ideal-extraction results remain conditional on the trace representation and policy definitions. Checking whether an agent discloses information after an erasure request does not verify that every storage copy has been deleted.

## Methods and limits

Selected methods and results read in original HTML; two factual groups rechecked. Noise-table figures omitted because rendered table alignment was not independently checked. No artifact replication or storage-wide deletion verification.

## Editions and bibliography

- [Edition read](https://arxiv.org/html/2606.19242v1)
- arXiv:2606.19242v1 [cs.SE], 17 June 2026
- [Canonical bibliographic record](https://arxiv.org/abs/2606.19242)

## Reproduction

Retained from the [source edition](https://arxiv.org/html/2606.19242v1); reproduction basis: CC BY 4.0.

C-Trace - Runtime Mediation and Extraction-Dependent Evidence - Full text
