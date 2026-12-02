---
type: "source"
kind: "paper"
title: "DistillGuard: Evaluating Defenses Against LLM Knowledge Distillation"
author: ["Jiang, Bo"]
issued: "2026-03-08"
publisher: "arXiv"
doi: "10.48550/arXiv.2603.07835"
arxiv: "2603.07835"
link: "https://arxiv.org/abs/2603.07835"
edition: "arXiv v1, March 8, 2026; HTML edition"
license: "CC BY 4.0"
accessed: "2026-10-15"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://arxiv.org/abs/2603.07835v1"
---

# DistillGuard: Evaluating Defenses Against LLM Knowledge Distillation

**Provenance.** Imported from Escher’s dot draft (DistillGuard - Token Caps Without a Positive Capability-Transfer Baseline.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/abs/2603.07835v1); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

Bo Jiang evaluates DistillGuard.

## Facts

- Scores "before any distillation" were 68.4% MATH-500, 94.5% HumanEval+, 8.04 MT-Bench; undefended distillation yielded 67.8%, 91.5%, 8.20 respectively (Appendix B). Math/code therefore did not improve. As of 2026-10-15; original source account/analysis. ^f1
- Qwen3-14B generated cached responses to "10,000 training prompts" for Qwen2.5-7B-Instruct fine-tuning, allowing up to 4,096 tokens each (§§3.3,4.1–4.3). As of 2026-10-15; original source account/analysis. ^f2
- "Token limit" 512 produced 64.4%, 93.3%, 8.10; limit 1,024 produced 67.4%, 89.0%, 8.11, in the same benchmark order (Table 2). As of 2026-10-15; original source account/analysis. ^f3
- Mean "Distillation Effectiveness" was 0.986/0.985 for those caps: averages of defended-to-undefended distilled-score ratios, not gains over the pretrained student (§3.4, Table 2). As of 2026-10-15; original source account/analysis. ^f4

## Views

Near-one ratios suggest weak protection to the author (§5.4). Without positive math/code transfer, they cannot establish that caps fail to prevent capability learning. ^v1

## Methods and limits

Single teacher–student pair, fixed data scale and same-family MT-Bench judge (§7.4). Only “seed 42” is reported; no intervals accompany results (Appendix C, Table 2). Post-generation token truncation is not cumulative query, egress-bandwidth or request-rate enforcement (§2.3, Appendix A).
