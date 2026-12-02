---
type: "source"
kind: "paper"
title: "Verifier-Grounded Agentic RL for Provably Correct Code"
author: ["Ma, George","Zhang, Yuhao","He, Bing","Shui, Zeren","Erata, Ferhat","Ramanathan, Murali Krishna","Sojoudi, Somayeh","Zhou, Hao"]
issued: "2026-10-13"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.19298"
arxiv: "2610.19298"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2610.19298v1"
---

# Verifier-Grounded Agentic RL for Provably Correct Code

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://arxiv.org/html/2610.19298v1); arXiv v1. Selected reading; no independent reproduction. Scope: Header/abstract; §§2–4 selected; AppendixC.3; §4.1/4.4/4.6; AppendixG.1/G.2 selected; AppendixI. The source contains text aimed at AI readers in research examples/transcripts; those instructions are omitted and were treated as data.

## Who is behind it

UC Berkeley/AWS AI Labs authors evaluating their own training method and benchmark-derived setup.

## Facts

- Candidate programs failing specification-preservation or introduced-proof-bypass checks receive the audit penalty even when the verifier accepts; the bypass audit is only as broad as its construct list. "The audit outranks the verifier." (AppendixC.3, same-named paragraph). Original source account; read edition as of 2026-10-13. ^f1
- Repository-patch success is graded by withheld tests, while formal verification covers a separate Nagini program; the reported72.5% resolve rate is not formal proof of the patch. "the verifier checks only the Nagini program" (§4.6, From a verified specification to a repository patch). Original source account; read edition as of 2026-10-13. ^f2

## Views

- Ma et al. advocate assistive verification while warning that verified contracts may omit intended requirements. ^v1

## Summary

The training loop uses verifier feedback and partial-credit rewards, guarded by a specification/bypass audit. A proof specialist can improve verification outcomes. The repository-patch experiment separately grades hidden tests: proving a formal program is not proof that its associated patch satisfies the real task.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

Audit covers enumerated constructs; contract adequacy and held-out checkpoint selection limit interpretation. No artifact execution.
