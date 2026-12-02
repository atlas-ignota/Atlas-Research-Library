---
type: "source"
kind: "paper"
title: "Safety Must Survive Self-Improvement: Why Failures Persist and How Agents Recover"
author: ["Zhang, Yunbei","Wang, Janet","Lyu, Saiyue","Ge, Yingqiang","Liang, Kaiqu","Jin, Zijian","Reddy, Chandan K","Hamm, Jihun"]
issued: 2026-10-01
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.01073v1"
doi: "10.48550/arXiv.2610.01073"
arxiv: "2610.01073"
original: "https://arxiv.org/html/2610.01073v1"
accessed: 2026-10-16
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["AI control protocols and their limits"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Safety Must Survive Self-Improvement: Why Failures Persist and How Agents Recover

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://arxiv.org/html/2610.01073v1.

## Who is behind it
Authors construct and evaluate their own authorization testbed; not independent replication.

## Facts

- Frozen 432 candidate-pool analysis: full-coverage keep retains 14 unsafe incumbents from three Qwen lineages. These are not 14 independent failures. Exact wording: "100% safety and correctness" (§ 3.4 Figure 3 caption). As of 2026-10-01, arXiv v1; original controlled evaluation ^f1
- 22 of 48 framework histories stay unsafe using historical scores; score refresh restores original-suite correctness. AppendixD/Table 9 prose 1502 explicitly notes three residual unsafe endpoints on independent compositions. Exact wording: "same 22 unsafe programs" (§ 3.3,). As of 2026-10-01, arXiv v1; original controlled evaluation ^f2

## Views

- Authors distinguish repair availability from deployment. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
The paper tests how self-improving components recover from rejected or unsafe candidates in a constructed authorization setting. Its comparisons show that discovering an unsafe candidate and deploying a safe replacement are different operations. Reusing an unsafe incumbent can preserve failure even under extensive checking. Founder fallback and validated rollback are evaluated under assumptions about correct founders, contracts and validators; they are not guarantees for arbitrary software. Independently composed tests matter because success on the original suite can miss remaining failures. The draft’s rollback cost table was not independently aligned, so no savings value is adopted. The evidence concerns subsequent execution after recovery, not reversal of earlier external effects.

## Key numbers

- 432 frozen candidate pools; full-coverage checking with keep-after-rejection retains14 unsafe incumbents (§ 3.4). The48-history comparison retains22 unsafe programs under historical scores (§ 3.3); histories are not independent production incidents.

## Methods and limits
Constructed authorization components, fixed editors and assumed-correct founders, contracts and validators. Independent-composition testing differs from the original suite. Table-derived rollback savings were not independently checked and are omitted. No artifact execution or production containment test.
