---
type: source
kind: paper
title: "Getting Better at Working With You: Compiling User Corrections into Runtime Enforcement for Coding Agents"
author: ["Zhou, Yujun","Guo, Kehan","Zhuang, Haomin","Wang, Xiangqi","Huang, Yue","Liang, Zhenwen","Chen, Pin-Yu","Gao, Tian","Moniz, Nuno","Chawla, Nitesh V.","Zhang, Xiangliang"]
issued: 2026-06-11
publisher: "arXiv"
link: "https://arxiv.org/abs/2606.13174"
arxiv: "2606.13174"
accessed: 2026-10-21
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Getting Better at Working With You: Compiling User Corrections into Runtime Enforcement for Coding Agents

**Provenance.** Dot draft checked against selected arXiv v1 main-text and appendix passages. Reading checks do not constitute replication.

**Who is behind it.** Notre Dame, Tencent AI Lab and IBM Research authors evaluate their own system.

## Facts

- The single-user diagnostic has 19 tasks and "29 manually annotated preference checks" (section 3.1; Appendix B.1). As of 2026-06-11; original author experiment. ^f1
- ClawArena uses 32 training/ID templates and 30 unseen-family OOD templates. Mean violations are "37.6%" ID and "2.0%" OOD, versus 100% without memory; mean runtime is 42.5/41.8 seconds per round. MemoryArena OOD violations remain 97.0% (sections 5-5.3). As of 2026-06-11; original author experiments. ^f2
- All 47 deployed entries use verify-retry enforcement; the "semantic tier remained available" but unused (section 4.3). The diagnostic allows three additional retries; simulation has a two-user-turn ceiling excluding internal retries (Appendix C.3). As of 2026-06-11; original implementation description. ^f3

## Views

- Zhou and colleagues argue that compiling corrections into hook checks improves compliance beyond advisory memory; uncovered rules remain a limitation (sections 5-6). ^v1

## Summary

TRACE turns corrections into reusable checks at agent hooks. Simulated-feedback compliance improves markedly on ClawArena but transfers poorly to MemoryArena's unseen constraint families. Benchmark stores are frozen during testing.

## Key numbers

- Evaluation populations, violations and runtime: f1-f3.

## Methods and limits

- One researcher's diagnostic; simulated users; trusted hooks and rule selection. No adversarial-agent test or independent execution audit.
