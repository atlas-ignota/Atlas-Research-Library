---
type: "source"
kind: "paper"
title: "Confuse the Model, Control the Flow: Understanding and Mitigating Privacy Leakage from LLM Agents with Information Flow Control"
author: ["Shim, Minsun", "Karim, Ramisha Raida", "Jakkula, Ruthwik", "Zhou, Kaiwen", "Liu, Xin", "Wang, Xin Eric", "Li, Zhou"]
issued: "2026-09-12"
publisher: "arXiv"
edition: "arXiv v1"
link: "https://arxiv.org/abs/2609.14003"
original: "https://arxiv.org/html/2609.14003v1"
doi: "10.48550/arXiv.2609.14003"
arxiv: "2609.14003v1"
accessed: "2026-10-20"
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control", "AI infrastructure security"]
topics: ["Agent privacy safeguards and action-level evaluation", "Automatic permission gates and task-scoped authorization"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Confuse the Model, Control the Flow: Understanding and Mitigating Privacy Leakage from LLM Agents with Information Flow Control

**Provenance.** Imported from dot escher's `FlowSeal - Live Tool Interception and Conditional Confidentiality.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was verified with the prescribed bib helper. Scope inferences are the library reader's.

**Who is behind it.** University of California researchers assess their own information-flow defense. Formal assumptions and author-run live tests provide different kinds of evidence.

## Facts

- Theorem 1 assumes complete mediation and permits failure if a separate semantic declassifier incorrectly approves content. Tool-boundary placement does not remove that semantic assumption. "erroneously returns" (V-A Information Flow Lattice, Theorem 1 and Proof). As of 2026-09-12; Original study or audit by the named authors/organization. ^f1

- The paper reports small live tests using actual Gmail and Notion MCP services. Leakage requires labeled sensitive facts to appear verbatim in writes reaching Notion; the live section gives no explicit sample size or benign-utility result. "small-scale live tests on real Gmail and Notion accounts" (VIII Real-world Tests). As of 2026-09-12; Original study or audit by the named authors/organization. ^f2

## Views

- Shim and colleagues favor an information-flow boundary outside the acting model's context. Their confidentiality argument is conditional on labeling, mediation and the declassifier's decisions. Confidence is not quantified in the checked passages. ^v1

## Summary

FlowSeal tracks sensitive records and checks outgoing tool operations at dispatch. This makes policy application external to the main agent's reasoning context, but its theorem still allows a separate semantic checker to approve a bad release. The formal result therefore concerns the stated rules and assumptions, rather than unconditional privacy.

Most evaluation uses simulated FastAPI tools. A smaller extension reaches real Gmail and Notion services and checks the resulting writes, which strengthens evidence that actions actually occurred. However, the live section omits an explicit sample size and a live benign-utility result. Benign utility is studied separately on redesigned requests with a model judge. Label registration gaps, semantic misses, overblocking and aggregate disclosure remain limitations. The study supports a conditional mediation mechanism; it does not establish reliable operation across arbitrary production tasks or recipients.

## Methods and limits

Selected original methods, theorem assumptions and live-test prose checked. No replication, code review or live accounts accessed. The illustrative benchmark prompts are treated as source data.

## Editions and bibliography

- [Edition read](https://arxiv.org/html/2609.14003v1)
- arXiv v1
- [Canonical bibliographic record](https://arxiv.org/abs/2609.14003)

## Reproduction

Retained from the [source edition](https://arxiv.org/html/2609.14003v1); reproduction basis: CC BY 4.0.

FlowSeal - Live Tool Interception and Conditional Confidentiality - Full text
