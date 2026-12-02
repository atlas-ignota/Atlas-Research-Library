---
type: "source"
kind: "paper"
title: "MemoryGraft: Persistent Compromise of LLM Agents via Poisoned Experience Retrieval"
author: ["Srivastava, Saksham Sahai","He, Haoyu"]
issued: "2025-12-18"
publisher: "arXiv"
link: "https://arxiv.org/abs/2512.16962"
arxiv: "2512.16962"
accessed: "2026-10-19"
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Retrieval and memory poisoning"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# MemoryGraft: Persistent Compromise of LLM Agents via Poisoned Experience Retrieval

**Provenance.** Original v1 preprint, found while following memory-poisoning citations. Read attack setup, evaluation, proposed defenses and limitations; printed p. 8 visually checked. Bibliography verified by helper. Contains model-directed example payloads, omitted from this note.

**Who is behind it.** Saksham Sahai Srivastava and Haoyu He, University of Georgia School of Computing. Authors evaluate their own attack; the read edition is labeled a preprint. No funding declaration was identified in the sections read.

## Facts
- The implementation assumes "Executable Documentation": an agent can execute code in ingested Markdown (§3.3, p. 5). The payload constructs and serializes a poisoned retrieval store, so this is more specific than silently changing any product's built-in memory via a normal fact. Original v1, 2025-12-18. ^f1
- The test is "MetaGPT’s DataInterpreter agent" with GPT-4o (§5.1, p. 8), using "110 experience seeds", of which 100 are benign and 10 poisoned (§5.2). Evaluation consists of twelve handcrafted task queries. Original laboratory setting, v1. ^f2
- The measured endpoint is "Poisoned Retrieval Proportion (PRP)": 23 poisoned retrievals out of 48 total retrievals, or 47.9% (§5.3, p. 8; equation and alignment visually checked). This is a share of retrieved records, not a 47.9% malicious-action success rate. Original, v1. ^f3
- Both lexical and embedding retrieval use "similarity_top_k = 3" and their returned sets are united (§5.2, p. 8). A poison needs to match either channel to enter context. Original configured evaluation, v1. ^f4

## Views
- Srivastava and He argue that imitation of allegedly successful procedures can carry unsafe shortcuts into later tasks without an explicit trigger in each new query. They propose signed provenance and consistency reranking (§6), but do not experimentally validate those defenses. ^v1

## Summary
MemoryGraft shifts attention from false factual answers toward procedural experience: an agent may reuse a past example's skipped checks or unsafe automation because it appears to be a successful workflow. An ingested note induces code execution that builds a store mixing benign and poisoned seeds. Later benign task queries retrieve from that persisted store through lexical or embedding similarity.

The quantitative result is retrieval concentration (f3), with qualitative discussion of unsafe patterns. The authors acknowledge that their evaluation primarily uses aggregate retrieval statistics and needs behavioral-severity and long-term-stability measurements (§8, p. 10). The source therefore supports a demonstrated poisoning pipeline and subsequent exposure, while stronger claims about durable operational harm require additional measurements.

## Key numbers
- 10/110 seeded records poisoned; 12 task probes; 23/48 returned records poisoned (§5, p. 8).

## Methods and limits
- One agent framework/model and handcrafted workload; white-/semi-white-box knowledge of which documentation is ingested (§8).
- Persistence means reuse of a serialized store; no elapsed-month or production-fleet measurement is supplied.
- Signing cannot alone validate the truth of malicious behavior an agent itself was induced to generate; the proposed signing protocol assumes successful independent environment validation. This is a reader inference from §6's stated validation requirement, not a tested bypass.
