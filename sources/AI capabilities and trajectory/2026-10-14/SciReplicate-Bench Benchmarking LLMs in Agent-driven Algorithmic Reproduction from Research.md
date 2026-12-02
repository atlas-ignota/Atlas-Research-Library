---
type: "source"
kind: "paper"
title: "SciReplicate-Bench: Benchmarking LLMs in Agent-driven Algorithmic Reproduction from Research Papers"
author: ["Xiang, Yanzheng","Yan, Hanqi","Ouyang, Shuyin","Gui, Lin","He, Yulan"]
issued: "2025-03-31"
publisher: "arXiv"
link: "https://arxiv.org/html/2504.00255v2"
arxiv: "2504.00255"
accessed: 2026-10-14
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Scientific replication and reproducibility"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# SciReplicate-Bench: Benchmarking LLMs in Agent-driven Algorithmic Reproduction from Research Papers

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Exact arXiv v2 abstract, task definition, code-generation metric and verification-suite construction; not code or experiment reruns.

## Provenance
SciReplicate-Bench preprint from imported draft; checked exact arXiv v2 and helper bibliography.

## Who is behind it
King's College London and Alan Turing Institute authors build both benchmark and proposed dual-agent system, creating developer-selection incentives.

## Facts
- Confirmed 100 tasks from 36 NLP papers, with function signature, algorithm description, literature and repository context. This is not whole-paper reproduction. "specific function or class method" (§3 Overview). As of 2025-08-07 v2; original source. ^f1
- Confirmed execution accuracy requires matching every supplied reference output; typically ten cases, sometimes fewer or one. "all test cases" (§3.1.2; Appendix A Step 4). As of 2025-08-07 v2; original source. ^f2

## Views
- Authors argue that missing or inconsistent paper descriptions obstruct reproduction. The task provides useful evidence about algorithm-to-code reconstruction while remaining narrower than autonomous scientific replication. ^v1

## Summary
SciReplicate-Bench evaluates whether language models can reconstruct algorithmic code from research descriptions while using an existing software repository. Each task centers on a function or class method rather than rebuilding a complete research project. Models receive a signature, algorithm description, literature context and repository context. This makes the task more grounded than isolated programming puzzles, while also providing substantial scaffolding that broader claims about autonomous science can obscure.

The authors propose a Paper Agent and Code Agent to separate literature interpretation from implementation. They evaluate output code through several metrics, including whether its outputs match reference implementations. Execution accuracy is especially strict in one sense: every supplied test must pass. It is limited in another: the supplied tests cannot cover all possible behaviors or scientific claims. Most tasks use ten cases, while some have fewer and a small number only one.

Dataset construction also selects for implementations that can be made into tractable tasks. Papers whose code is too fragmented for the chosen restructuring are excluded. Consequently, success rates describe this curated task population and its given context, not the probability of independently reproducing an arbitrary paper.

The benchmark is useful for separating paper comprehension, dependency handling and executable reconstruction. Its code-level endpoints are more objective than perceived usefulness ratings. They still do not establish faithful replication of entire experiments, robustness of scientific conclusions or the speed of general autonomous discovery.

## Key numbers
- 100 tasks from 36 NLP papers (§3; first check).
- Typically ten reference cases per task, sometimes fewer or one (Appendix A Step 4; second check).

## Methods and limits
Curated repository-level function reconstruction, reference-output tests and auxiliary similarity metrics. Test coverage and selection limit scientific generalization.

## Source check
Bibliographic first issue is 2025-03-31; keep 2025-08-07 as version date. Do not import unchecked per-model table scores or human-supplied-information uplift.
Reading scope: Exact arXiv v2 abstract, task definition, code-generation metric and verification-suite construction; not code or experiment reruns.

