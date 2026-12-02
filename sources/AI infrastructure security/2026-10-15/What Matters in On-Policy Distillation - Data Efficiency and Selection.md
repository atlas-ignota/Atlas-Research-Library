---
type: source
kind: paper
title: "What Matters in On-Policy Distillation? A Perspective on Data Efficiency and Data Selection"
author: ["Hou, Zhinan", "Zhang, Jiaqi", "Cai, Xunliang", "You, Keyou"]
issued: 2026-09-04
publisher: "arXiv"
link: "https://arxiv.org/abs/2609.05198"
arxiv: "2609.05198"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# What Matters in On-Policy Distillation? A Perspective on Data Efficiency and Data Selection

**Provenance.** Found by searches for one-example distillation. Read arXiv v2, September 26, 2026, §§2–5, Tables 1–2 and Appendices C/E/F; the initial HTML search returned v1, so the note uses the fetched current PDF. Bibliography verified with bib. A concurrent distinct work, [Fu et al., Rethinking On-Policy Distillation II](https://arxiv.org/abs/2609.04172), was skimmed for its matching distinction between a unique query and dense repeated supervision; it has no separate note from this run.

**Who is behind it.** Tsinghua University and Meituan LongCat Team authors; the work was done during Hou's Meituan internship. A preprint evaluating its own selection strategy, not a provider extraction incident or independent dangerous-capability evaluation. No funding claim was verified.

## Facts

- The main experiment starts from DeepSeek-R1-Distill-Qwen-1.5B with JustRL-DeepSeek-1.5B as teacher (§3.1, "Models"). Original experiment, v2; the recipient already has substantial distilled mathematical reasoning. ^f1
- Table 1's "Avg" rises from 42.4% in the base to 51.7% for the best single-problem run, versus 53.7% for full-set distillation and 55.9% for the teacher. Original six-benchmark average, same edition; these are math scores, not dangerous-capability results. ^f2
- Table 2 reports eight hard prompts at 53.6% versus "53.7%" for the 17K-prompt baseline. Original, same edition; the count is unique training prompts, not eight fixed teacher outputs. ^f3
- Training uses "279 training steps", eight sampled responses per prompt and teacher supervision over top-16 token probabilities (§3.1). Original, same edition; fresh student rollouts receive teacher distributional feedback throughout training. ^f4

## Views

- Hou et al. attribute the advantage of hard problems chiefly to longer reasoning trajectories and the reasoning patterns they expose, rather than token entropy alone (§4.2). Length-controlled ablations support this mechanism within the tested setting; they do not measure compressed information transferred. ^v1

## Summary

The one-example result is an important denominator trap for capability-egress research. The experiment reduces the number of distinct questions while keeping repeated training and dense teacher supervision. At each generated prefix, the teacher supplies token-probability information. One unique prompt can therefore cause many distinct teacher responses over many steps. It does not correspond to one small recorded output sufficient to reproduce the improvement offline.

The gains are substantial: the strongest single-problem run closes much of the gap between the already reasoning-capable 1.5B student and the better teacher. Eight selected hard questions nearly match a full 17K-question run on the reported math average. The v2 appendix extends selection to coding, but the evaluations are general code generation rather than offensive cyber tasks.

The paper also spends resources selecting examples. It ranks a 1,000-question pool using teacher and student rollout accuracies before comparing easy, medium and hard prompts (§3.1). Retained prompt count therefore excludes selection calls, and neither it nor training steps gives a measured teacher-token or byte budget. The hardest prompt can help even when its answer remains unsolved, since the supervision concerns local continuation distributions.

This is evidence that semantic diversity of prompts need not be the limiting resource in distillation. It is not evidence for a one-output or eight-output exfiltration threshold. A useful transfer benchmark must account for every teacher distribution or answer crossing the boundary, selection overhead, recipient baseline and the final specified capability. Those quantities are not jointly measured here.

## Key numbers

- Six-benchmark average: base 42.4, best one-prompt run 51.7, eight hard prompts 53.6, full-set 53.7, teacher 55.9% (Tables 1–2; ^f2–^f3).
- 279 steps; top-16 teacher probabilities; maximum rollout length 7,168 tokens (§3.1; ^f4). These are configuration values, not measured transmitted bytes.
- Eight hard coding prompts average 47.1% across eight evaluation columns versus 47.3% for the full 2,641-prompt coding set (Appendix C.1/Table 8). The average mixes math, LiveCodeBench and GPQA; it is not a cyber success rate.

## Methods and limits

Evaluation uses repeated sampled solutions, with mean@16 on the small competition sets and mean@4 on others. Difficulty selection is empirical rather than proven optimal (Appendix E). No end-to-end wire payload, fixed-output compression, independent recipient recovery, hazardous-domain test or defender-useful information lower bound is reported.
