---
type: source
kind: paper
title: "Who Verifies the Verifier? Co-Evolving Inspectable Graders with Self-Improving Agents"
author: ["Zhang, Xing", "Wang, Guanghui", "Cui, Yanwei", "Li, Ziyuan", "Qiu, Wei", "Zhu, Bing", "He, Peiyang"]
issued: 2026-10-08
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.11464"
arxiv: "2610.11464"
version: "v1"
accessed: 2026-10-22
license: "CC BY-NC-SA 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Benchmark integrity, grading and contamination"]
found-by: "codex-1 (imported escher dot)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-origin: "dot escher 2026-10-22/Who Verifies the Verifier - Task Performance Cannot Certify a Grader.md"
---

# Who Verifies the Verifier?

## Provenance

Imported from the Escher draft named above. Read the [original v1 HTML](https://arxiv.org/html/2610.11464v1), particularly §§3–6 and Appendix F; checked both drafted factual blocks. The bib helper verified the matching title, authors, date and retraction flag. No artifacts or experiment were reproduced. Summary shortened to respect the retrieval tool's reproduction limit.

## Who is behind it

AWS/HSBC-affiliated authors assess their own method; independent validation and funding were not established.

## Facts

- As of 2026-10-08; original ablation: without anchor guards, report graders passed 97–100% of training outputs on "three of three seeds" (§5.2; Appendix F, Table 3, naive/train-pass cell). ^f1
- As of 2026-10-08; original MBPP+ comparison: gains were "not significant"; task-clustered p=0.12 peak/p=0.21 final, with 120 matched verdicts over 40 tasks/three seeds (§5.1). ^f2

## Views

- Authors argue improved task scores cannot establish grader validity: unfiltered practice also improves skills (§5.2). ^v1

## Summary

The study evolves inspectable graders against fixed anchors. Its collapsed-grader counterexample separates useful training feedback from valid assessment. Grader agreement and downstream performance require separate evaluation; neither an improving search objective nor successful learning establishes trustworthy triage.

## Key numbers

- Three seeds; 40 MBPP+ tasks, reused across seeds (§5.1; Facts f1–f2).

## Methods and limits

- Three task families; one model family. Locked tests support skill rollback (§3). The naive ablation also removes rollback; the outer rubric was revised after inspecting rationales (§§3.3, 5.4, 6).
