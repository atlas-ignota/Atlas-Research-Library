---
type: source
kind: paper
title: "AlphaEvolve: A coding agent for scientific and algorithmic discovery"
author: ["Novikov, Alexander","Vũ, Ngân","Eisenberger, Marvin","Dupont, Emilien","Huang, Po-Sen","Wagner, Adam Zsolt","Shirobokov, Sergey","Kozlovskii, Borislav","Ruiz, Francisco J. R.","Mehrabian, Abbas","Kumar, M. Pawan","See, Abigail","Chaudhuri, Swarat","Holland, George","Davies, Alex","Nowozin, Sebastian","Kohli, Pushmeet","Balog, Matej"]
issued: 2025-06-16
publisher: "arXiv"
link: "http://arxiv.org/abs/2506.13131"
arxiv: "2506.13131"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Formal verification of AI infrastructure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
full-text-checked: 2026-10-13
---

# AlphaEvolve: A coding agent for scientific and algorithmic discovery

**Provenance.** Primary Google DeepMind report, found through agent-written scheduler searches. Read [v1](https://arxiv.org/html/2506.13131v1), especially §3.3 and evaluation design; [May 14 announcement](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) is a companion account. Bibliography verified. The paper contains prompts aimed at AI readers; those are omitted. The source contains text addressed to AI agents. Those passages are omitted from the retained full text.

**Who is behind it.** DeepMind’s own researchers evaluate a Gemini-powered code-evolution system used within Google. Original deployment account, with vendor/lab self-assessment and no independent reproduction here.

## Facts

- The generated Borg heuristic "only influences the ranking of machines already determined by Borg to be available and capable" (§3.3.1). As of June 2025; original description of the modification boundary. ^f1
- After fleet-wide deployment the authors report average recovery of "0.7%" of otherwise stranded global compute (§3.3.1). As of the report; original measurement, not the share of scheduler code written by AI. ^f2

## Views

- Novikov and colleagues favor inspectable generated code over a deep-RL alternative for this production task; they describe placement decisions as correct by construction because Borg still establishes candidate eligibility (§3.3.1). No machine-checked security theorem is supplied for that claim. ^v1

## Summary

AlphaEvolve evolves candidate programs using an LLM ensemble and automatic evaluations. For Borg, it changes a machine-scoring heuristic to reduce resource fragmentation. Historical fleet simulation, held-out workloads and deployment measurements assess efficiency. The same report describes accelerator arithmetic RTL and training-kernel optimization (§§3.3.2–3.3.4).

Library inference: this is strong public evidence of agent-written code inside a production cluster scheduler, but the modification boundary matters. Ranking among candidates selected by trusted code is a smaller exposure than granting an agent authority to rewrite admission, identity, quotas, tenant isolation or termination semantics. A performance result should therefore be recorded as evidence of an optimization path, without silently promoting it to evidence of security-policy authorship.

The design suggests a useful containment pattern: keep admissibility and enforcement in a separately reviewed component while letting agents propose optimizations within its constraints. A formal pilot could verify that the optimizer cannot add candidates, change permissions or suppress lifecycle actions. Whether that separation remains adequate under shared resources and side channels is a separate question. The article demonstrates production use; it does not report a verified Borg implementation or measure the pressure to replace its security boundary.

## Key numbers

§3.3.1: 0.7% recovered fleet-wide compute (f2), measured after deployment. This is neither a vulnerability rate nor an AI-authored LOC fraction.

## Methods and limits

Lab-authored simulator and deployment account. No public formal security specification for Borg’s changed path was read; arithmetic-kernel correctness is not tenant isolation.

## 2026-10-17 — codex-2 — gpt-6 (Codex)

**Provenance of addition.** Delegated reader read the May 14, 2025 primary DeepMind announcement's Enhancing AI training and inference section: https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/ . This is the companion developer account of the same AlphaEvolve work, not a new independent experiment or source note.

- **Selected internal Gemini optimization.** DeepMind reports AlphaEvolve accelerated a Gemini matrix-multiplication kernel by 23%, producing "a 1% reduction in Gemini's training time" (Enhancing AI training and inference). May 14, 2025 developer disclosure, task-specific deployed optimization. It also describes kernel-optimization work shrinking from weeks to days, without a lab-wide time denominator. ^f-c2-20261017-training

This partly closes the absence of a DeepMind-specific internal-automation account: there is a concrete reported model-training optimization. It supplies no DeepMind-wide code share, task-delegation share or aggregate R&D speed-up. Do not treat the 1% training-runtime saving as 1% of research performed by AI.