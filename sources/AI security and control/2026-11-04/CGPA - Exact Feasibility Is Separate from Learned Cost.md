---
type: "source"
kind: "paper"
title: "Certified Speculative Execution for Untrusted AI Agents"
author: ["Zhou, Chenyu","Jiang, Qiliang","Wu, Shuning","Zhou, Xu"]
issued: "2026-06-30"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.31023"
doi: "10.48550/arXiv.2606.31023"
arxiv: "2606.31023"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["AI control protocols and their limits"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Certified Speculative Execution for Untrusted AI Agents

**Provenance.** Imported from dot escher 2026-11-04/CGPA - Exact Feasibility Is Separate from Learned Cost.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2606.31023v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "A safe repair is always available." (§2.3 Assumption1). The fallback must return a feasible action at every reachable state. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "the learned value boundary cannot double as the feasibility gate." (§2.3). A non-conservative surrogate can admit an infeasible action despite bounded score error. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Thus assurance depends on the formal constraints, dynamics, verifier and fallback rather than the proposal agent's reliability. ^v1

## Summary

CGPA wraps speculative action prefixes with exact feasibility checking, a learned-value cost gate and verified fallback. Its safety argument requires feasible repair at every reachable state. The paper gives a counterexample showing why a non-conservative learned value estimate cannot substitute for exact feasibility. White-box attack proposals know but cannot modify the trusted core. Under violation-maximizing attacks the wrapper defers at every step, preserving tested modeled constraints while reducing solver-call savings to zero. Thus assurance depends on the formal constraints, dynamics, verifier and fallback rather than the proposal agent's reliability.

## Methods and limits

Exact dynamics, verifier and fallback trusted; no replication.
