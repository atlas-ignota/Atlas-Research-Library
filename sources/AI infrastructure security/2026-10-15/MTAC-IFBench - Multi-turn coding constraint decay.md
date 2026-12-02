---
type: source
kind: paper
title: "MTAC-IFBench: Benchmarking Instruction-Following in Multi-Turn Agentic Coding"
author: ["Wen, Bosi","Wang, Cunxiang","Gui, Jiayi","Zhang, Haoke","Niu, Yilin","Ke, Pei","Yang, Dayong","Wang, Hongning","Huang, Minlie"]
issued: 2026-09-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.14992"
arxiv: "2609.14992"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Persistent agent instructions and authorization constraints"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# MTAC-IFBench: multi-turn coding constraint decay

## Provenance
Read v1 abstract, taxonomy, construction/evaluation protocol and main results, with Table 2 checked in extracted PDF text. Found through delegated benchmark search; helper metadata matches. Code: https://github.com/abelperry/AgentProbe .

## Who is behind it
Tsinghua CoAI, Zhipu AI and UESTC authors; Wen interned at Zhipu. The benchmark evaluates Zhipu models as well as competitors; tasks/checklists are partly synthesized by Seed-2.0-Pro and manually inspected.

## Facts
- The benchmark has "100 instances" and 9,133 constraints, averaging 7.04 user turns (§3.4). Original v1 dataset, as of 14 September 2026. ^f1
- Judges interact with the "code repository or its build artifacts" (§3.2); scripts handle deterministic checks and agents handle complex constraints/functions (§3.3). Original hybrid grading, same edition; not entirely independent deterministic grading. ^f2
- Opus 4.6 constraint success changes from 82.4% in turns 1–2 to 76.2% in turns 9–10; perfect-turn compliance changes 19.0%→2.3% (Table 2). Main harness is "Claude Code (v2.1.14)" (§4.2). Original grouped-turn results. ^f3

## Views
- Wen and colleagues conclude repository-policy constraints persist better than user-message constraints and that updating constraints is harder than adding them (§1/§4.4). This is their benchmark assessment, not evidence that a particular compactor deleted the requirements. ^v1

## Summary
MTAC-IFBench checks evolving development instructions after each turn, rather than rewarding only the final app. Requirements include file operations, logs, tool use and sequencing alongside formatting and code style. Judges can inspect actual files/builds and browser behavior.

Compliance falls across grouped turns, but later tasks also accumulate and modify requirements. A falling all-constraints success rate is partly sensitive to the number of applicable constraints; task complexity and history length change together. Late-turn groups also include only tasks that reach those turns. The paper supplies no controlled compaction treatment, preserved-context audit or production permission-bypass denominator.

## Key numbers
- 100 tasks; 7.04 mean turns; 9,133 constraints (§3.4; f1).
- Opus 4.6: 82.4%→76.2% individual compliance; 19.0%→2.3% perfect turns (Table 2; f3).

## Methods and limits
Eleven models, synthetic progressive instructions, manual quality checks and mixed scripted/model grading. Per-turn state evidence helps measure drift, but no isolated time/compaction effect or native approval-gate test.
