---
type: source
kind: paper
title: "Improving Evaluation Realism with Inference-Time Compute and Deployment Scaffolds"
author: ["Ahlqvist, Axel","Guan, Richard","Rivera, Juan-Pablo","Kassler, Adeline","Troitskii, Dmitrii","Souly, Alexandra","Fronsdal, Kai","Kirk, Robert","Hughes, John"]
issued: 2026-09-02
publisher: "arXiv"
link: "https://arxiv.org/abs/2609.02302"
arxiv: "2609.02302"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Evaluation awareness and testing for deployment"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Improving Evaluation Realism with Inference-Time Compute and Deployment Scaffolds

**Provenance.** Read arXiv v1 main methods/results/limitations, with Appendix T's cost caveat. Found by forward search for evaluation-realism interventions; bibliography verified. The canonical abstract links CC BY 4.0. Full text: Improving Evaluation Realism with Inference-Time Compute and Deployment Scaffolds - Full text.

**Who is behind it.** UK AISI, Meridian-associated and other auditing researchers; authors include developers of the evaluated methods. This is an under-review preprint, not independent validation of a deployed assurance service.

## Facts

- Critique refinement asks an instance of the target for feedback and pairwise realism selection on candidate auditor actions (§3). On Sonnet 4.6, four parallel chains with two refinement iterations improve realism win rate "from 10% to 26%" against deployment transcripts (§3.2/Figure 2). As of September 2026; original experiment. The metric is the fraction of pairs where an audit is rated more realistic, so 50% is the symmetric reference. ^f1
- Wrapping a target in deployment harnesses (DISH) raises realism win rate on coding seeds "from 9% to 21%" for Sonnet 4.6 and 0.1% to 3% for GPT-5.5 (§1/Figure 7). Combining DISH and refinement gives Sonnet a further 13 percentage points over DISH; verbalized-awareness score for Opus 4.7 drops from 0.31 under DISH to 0.01 combined (§4.2). Same edition; original results, with awareness scores normalized from 1–10 ratings rather than percentage incidence. ^f2
- On matched re-creations of 50 real Claude Code tasks, the best single-method realism rate remains "below 20%" for Sonnet 4.6 and Opus 4.8 (§4.3). Composition does not consistently beat the better individual method. Same edition; original stricter task-matched comparison. ^f3
- Refinement can reduce intended-scenario adherence: GPT-5.5 drops "from 0.92 at baseline to 0.72" at the selected protocol (§7). Same edition; original normalized judge scores. ^f4

## Views

- The authors conclude that additional inference compute and matching deployment scaffolds improve realism, but acknowledge that measurement of unspoken recognition remains unsolved and the target's role in designing its own audit creates an untested collusion surface (§7). ^v1

## Summary

Two interventions tackle different cues. Critique refinement improves simulated user/tool responses using a target-model critic and selector. DISH supplies genuine coding-agent prompts, tool definitions and reminders. Both improve prompted realism comparisons, and their combination works best on the selected coding seeds. Longer ordinary audits spend similar compute less effectively on realism, although they may elicit more concerning behaviour.

The improvement remains far from deployment equivalence. Gains for some frontier models are only a few percentage points from very low baselines; harder matched-task comparisons retain a large gap. DISH alone does not reliably reduce spontaneous verbalized awareness. Refinement can also drift away from the intended dangerous opportunity, so a quieter audit may simply test less of the original concern. Realism, seed adherence and observed misalignment must all be reported.

## Key numbers

- Sonnet realism win rate 10% → 26% under refinement (§3.2; f1).
- Coding DISH 9% → 21%; combined adds 13 points for Sonnet (§4.2; f2).
- Matched-task best individual methods below 20% on two targets (§4.3; f3).
- GPT-5.5 adherence 0.92 → 0.72 (§7; f4).

## Methods and limits

149 eligible seeds from Petri's 181; 50-seed scaling subset; 12 coding seeds plus 12 rephrases. Realism compares against WildChat and safety-research Claude Code traces. LLM judges; unequal reasoning visibility; only selected harness gains significant. Appendix T says corrected comparison budgets are similar rather than identical, with the multibranch baseline about 1.3× more costly on corrected accounting. No actual deployment sabotage validation.
