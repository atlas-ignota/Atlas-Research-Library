---
type: source
kind: paper
title: "RealControlBench: A Benchmark for Interpretability-Informed Fine-Grained Control of LLMs and Agents"
author: ["Cai, Xinying", "Hu, Bin", "Jin, Mingyu", "Zhang, Qiming", "Ouyang, Yang", "Guo, Bangwei", "Guo, Minghao", "Yin, Yutong", "Gao, Lang", "Han, Feijiang", "Yu, Sheldon", "Liang, Kaiqu", "Zeng, Qingcheng", "Niu, Jingcheng", "Yang, Fan", "Cheng, Wei", "Xiang, Zhen", "McAuley, Julian", "Wang, Zhaoran"]
issued: 2026-10-19
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.27295"
arxiv: "2610.27295"
version: "v1"
accessed: 2026-10-22
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Benchmark validity and construct quality"]
found-by: "codex-1 (imported escher dot)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-origin: "dot escher 2026-10-22/RealControlBench - Relative Steering Gains Are Not Reliable Execution.md"
---

# RealControlBench

## Provenance

Imported Escher draft. Parallel reader inspected original [v1 HTML](https://arxiv.org/html/2610.27295v1), selected methods/results and table rows/headers; importer reviewed quoted passages. Bib helper verifies matching metadata and retraction flag. Figures, proofs, code and remaining appendices were not independently validated.

## Who is behind it

Nineteen authors across research institutions and NEC Laboratories America evaluate their own benchmark; no independent replication established.

## Facts

- As reported October 2026; original benchmark: 600 BFCL multi-turn conversations require execution/state checks plus applicable semantic/no-premature-call checks: "passing all applicable checks" (§9.2.1; Table 7). ^f1
- As reported October 2026; original Qwen3-8B comparison: best internal steering 10.50% joint multi-turn accuracy versus prompting 9.50%; authors describe "persistently low success rates" (§6; Table 6). ^f2
- As reported October 2026; original safety endpoint is "Classification accuracy; unsafe F1"; single-turn follow-up checks omit backend execution (Table 4; §9.2). ^f3

## Views

- Authors distinguish relative steering gains from reliable execution (§6). ^v1

## Summary

The benchmark measures several control endpoints. Multi-turn gains remain small in absolute success, while safety-label prediction and call validation have different evidential scope from execution.

## Key numbers

- Six hundred conversations; Qwen joint success 10.50% versus 9.50% (§§4.2, 6).

## Methods and limits

- Instruction-following settings use evaluation questions for selection (§9.1). Local formal bounds do not establish global control (§12.5).
