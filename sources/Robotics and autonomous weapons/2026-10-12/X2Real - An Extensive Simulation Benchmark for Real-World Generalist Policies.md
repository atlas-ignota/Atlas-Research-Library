---
type: source
kind: report
title: "X2Real: an eXtensive simulation benchmark for real-world generalist policies"
author: ["X Square Robot", "Ruan, Lian", "Yang, Jade", "Gao, Sherphylan", "Gao, Felix", "Liang, Kyson", "Liu, Galen", "Wu, Ligo", "Jin, Lane", "Gu, Guu", "Xie, Bevan", "Yan, Cloud", "Yuan, Zongzi", "Luo, Kino", "Chen, Emma", "Chen, Shuwen", "Ping, Yang", "Guo, Miles", "Sun, Rain", "Zhang, Kayden", "Du, Alex", "Wu, Ruihai", "Hao, Liang", "Li, Zhaoshuo", "Gan, Roy", "Wang, Hao", "Wang, Qian"]
issued: 2026-09-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.27449"
arxiv: "2609.27449"
accessed: 2026-10-12
tier: 2
areas: ["Robotics and autonomous weapons", "AI capabilities and trajectory"]
topics: ["Robot policy evaluation", "Robot capabilities and production outlook"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# X2Real: an eXtensive simulation benchmark for real-world generalist policies

**Provenance.** A technical report on arXiv (v1, 23 September 2026), titled "X2Real Technical Report" on its first page and attributed to "X Square Robot". The individual contributors are listed in §7 and in the arXiv metadata. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the main text (§§1–7) and checked every quote; the appendix was only skimmed. Page numbers are the PDF's. Code: https://github.com/X-Square-Robot/x2real (not examined).

**Who is behind it.**
- X Square Robot, a robotics company, "and outside collaborators" (§7). Project leader Lian Ruan; corresponding author Hao Wang. No funding or competing-interest statement.
- This is a developer grading its own products. The benchmark's top performer is "our internal model Wall-x-preview" (§4.2.1). The sim-to-real check uses wall-oss-0.5, whose technical report shares authors with this one. Most data and validation use the company's "self-developed" ArtiXon Arm-6A and Quanta X1 robots (§2.2).
- Built on NVIDIA's Isaac Lab-Arena.

## Facts

- Scope: "10 capability dimensions and 44 hierarchical long-horizon tasks" (Abstract), covering reasoning (generalisation, visual and language understanding, memory) and manipulation (precision, bimanual, tool use, dynamic, mobile). Training demonstrations come from a green-booth setup kept separate from randomised evaluation settings (§2.3). Original, September 2026. ^f1
- Sim-to-real check: the authors "choose 8 tasks from ManipArena (8) that mainly contain rigid object interactions" and evaluate wall-oss-0.5, fine-tuned only on real data, in their simulated copies (§4.1.2, pp. 26–27). "Taking all tasks into account, our simulation environment achieves 0.74 linear correlation coefficient in success rate and 0.84 in progress score"; for the five general tasks alone, 0.96 and 0.99 (p. 27). The correlation is across tasks for one model, not across models. ^f2
- Precision tasks fail in simulation: "the policy has a 70% success rate in reality, but 0% in simulation" on putting glasses on a shelf, because failed placements fold the glasses into states the policy cannot handle (p. 27). The simulator here understates real ability. ^f3
- Benchmark results (Table 1, ID/OOD, after about one epoch of fine-tuning on shared demonstrations): success Wall-x-preview 53.90/34.26, π0.5 26.12/16.13, DreamZero 4.85/3.45, Wall-OSS-0.5 4.08/3.20; Wall-x-preview's progress score 67.25/56.63 (p. 30). ^f4
- OOD drop: "Wall-x-preview drops from an overall success rate of 53.9% to 34.3%" (§4.2.1, p. 29). Here OOD varies "scene backgrounds and table appearance while retaining the same object pools, layout distributions, and task definitions" (§4.2.2, p. 31). ^f5
- Mobile manipulation: three tasks, "40 episodes per task" per split; out of distribution, "Wall-x-preview completes 6 of 120 episodes" and π0.5 completes one (§4.2.2, pp. 29–31). ^f6
- Limits stated by the authors: tasks "are restricted to rigid and articulated rigid body manipulation", and the framework "adopts standard gripper embodiments without tactile sensing modules" (§6, p. 36). ^f7

## Views

- **X Square Robot: the simulator is a faithful proxy.** "These evidences prove that our simulation environment is adequate for evaluating real robot's performance, given the total score correlation 0.84", while "there still exist a real2sim gap due to the simulator, controller, or rendering" (§4.1.2, p. 27). The support is eight tasks with one model, so "prove" overstates it. ^v1
- **The authors: training-like settings overstate robustness.** "performance measured under training-like configurations can considerably overestimate robustness to unseen deployment conditions" (§4.2.1, p. 29). Well supported by the ID/OOD drops, even with only appearance changes. ^v2
- **The authors: progress is not completion.** Current policies "can frequently infer plausible action sequences and complete early subtasks, but struggle to reliably execute the final, precision-sensitive stages of long-horizon behaviors" (p. 29). ^v3

## Summary

X2Real is a robotics company's simulation benchmark for generalist manipulation policies, designed around three goals: faithfulness to real hardware, a broad task set, and separation of training and evaluation conditions to stop leaderboard gaming. It comes with an agent-friendly simulation platform (Mana) and about 300 hours of simulated demonstrations.

The evidence for faithfulness is narrow. One real-data-trained model was run on simulated copies of eight real tasks. Success rates correlated at 0.74 across tasks and progress scores at 0.84; on five easier tasks the fit was near perfect, but on three precision tasks the policy failed in simulation while succeeding in reality (70% vs 0% on one). That shows the simulator can understate real performance on contact-sensitive tasks, and it says nothing yet about whether X2Real ranks different models correctly.

The benchmark results themselves show how far generalist policies are from reliability, even after task-specific fine-tuning. The company's internal model leads at 53.9% success in training-like conditions and drops to 34.3% when only backgrounds and table appearance change; in mobile tasks under those changes, it completed 6 of 120 episodes. Other public policies did far worse.

The useful points are the size of in-distribution to out-of-distribution drops and the gap between partial progress and completion, both relevant to judging claims about near-term physical autonomy. Treat the leaderboard with caution: the developer's own model tops its own benchmark. Compare [[RoboLab - A High-Fidelity Simulation Benchmark for Analysis of Task Generalist Policies]] and [[RoboArena - Distributed Real-World Evaluation of Generalist Robot Policies]].

## Key numbers

- 44 tasks, 10 capability dimensions; ~300 hours of simulated demonstrations (Abstract; §2.3).
- Sim-real correlation (one model, 8 tasks): success 0.74, progress 0.84; 5 general tasks 0.96 and 0.99 (§4.1.2, p. 27).
- Glasses task: 70% real vs 0% simulated (p. 27).
- Wall-x-preview success ID 53.90 → OOD 34.26; π0.5 26.12 → 16.13 (Table 1, p. 30).
- Mobile OOD: 6/120 (Wall-x-preview), 1/120 (π0.5); OOD time limit 120 s vs 90 s ID (§4.2.2, p. 31).
- Data-source ablation on block stacking: 20 episodes per checkpoint; mean layers 3.75 (synthetic) vs 1.90 (teleoperation) (Table 3, p. 33).

## Methods and limits

- Developer-authored; the developer's own model wins; no independent replication.
- Sim-real validation covers one model and eight rigid-object tasks, so cross-model ranking validity is untested.
- OOD changes only appearance; objects, layouts and task definitions stay the same.
- "approximately one epoch" of fine-tuning with different batch sizes and iteration counts may not give each architecture equal optimisation.
- The block-stacking task is described as 15 blocks in §2.1 but 12 in the §4.3 ablation; treat these as different settings. The ablation uses one checkpoint per arm and 20 episodes.
