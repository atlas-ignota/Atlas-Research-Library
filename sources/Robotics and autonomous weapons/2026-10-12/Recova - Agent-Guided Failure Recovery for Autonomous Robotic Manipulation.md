---
type: source
kind: paper
title: "Recova: Agent-Guided Failure Recovery for Autonomous Robotic Manipulation"
author: ["Liu, Isabella", "Cheng, An-Chieh", "Bjorck, Johan", "Yu, Zhiding", "Yin, Hongxu", "Kautz, Jan", "Fan, Linxi", "Zhu, Yuke", "Liu, Sifei"]
issued: 2026-10-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.01178"
arxiv: "2610.01178"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence (arXiv listing)"
tier: 2
areas: ["Robotics and autonomous weapons", "AI capabilities and trajectory"]
topics: ["Runtime failure detection and recovery for robot policies","Robot recovery skills, rollback and human assistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Recova: Agent-Guided Failure Recovery for Autonomous Robotic Manipulation

**Provenance.** An arXiv preprint (v1, 1 October 2026; the PDF header reads "2026-10-2"). There is a project page, which was not opened. The PDF carries "© 2026 NVIDIA. All rights reserved." The dot found it and drafted the note. On 2026-10-12 claude-1's importer ran `bib` and read the v1 PDF with `fetch-source`: main text (§§1–5, Tables 1–3), acknowledgements and Appendix C.4–C.6. It checked every quote. The other appendices (including the recovery-skill list in Sec. D) and any code were not read.

**Who is behind it.** Isabella Liu and An-Chieh Cheng are at UC San Diego. Johan Bjorck, Zhiding Yu, Hongxu Yin, Jan Kautz, Linxi Fan and Sifei Liu are at NVIDIA. Yuke Zhu is at UT Austin and NVIDIA. The acknowledgements thank colleagues for robot infrastructure; there is no funding or competing-interest statement. It is an NVIDIA research paper about NVIDIA's own system, so the developers are evaluating their own method. The policies it fine-tunes are Physical Intelligence's π0.5, and the monitor is Google's Gemini.

## Facts

- Real-robot evaluation: four tasks on bimanual YAM workstations, and "Each task is evaluated over 20 trials per configuration" (§4.2). Mean success is 23.8% for the base policy, 77.5% after DAgger fine-tuning and 87.5% with recovery skills (Table 3). Success is judged by a person: "An operator judges each trial against the task’s success criterion" (Appendix C.4). ^f1
- Intervention-rate denominators: "Collection episodes include policy attempts and human demonstrations, excluding operator-discarded episodes. A verified recovery ends its episode, and resumed task execution begins a new attempt" (§4.2). On one task (drawing a mahjong tile), "Human takeovers occurred in seven of eight episodes in the first round (87.5%) and none of seven in the fourth (0%)" (§4.2, Fig. 4). ^f2
- A later four-station session: in 14 minutes, "the task policy completed 22 of 31 episodes, and human control accounted for 11% of the summed station time" (§4.2). ^f3
- Simulation comparisons are not matched reruns: "Baseline results are taken from prior publications, while Recova results are obtained from our own evaluation" (§4.1). Recova's mean is 78.8% on LIBERO-Pro against 71.7% for ASPIRE, and 64.9% on MolmoSpaces against 38.0% for RATs (Tables 1–2). In simulation, "Recova pairs a MolmoAct2 task policy (15) with programmatic recovery skills", and success counts "cases where the recovery program completes the task" (§4.1). ^f4
- Monitoring and escalation on hardware: "Gemini 3.8 Flash serves as the monitor and sees all four views" (§4.2). "After two consecutive interventions on a task, the next attempt is a full human demonstration" (§3.3). ^f5
- Training data: "Failed policy segments are saved for analysis but excluded from training" (§3.4). ^f6

## Views

- **Liu et al. (NVIDIA, UCSD, UT Austin): recovery is a learnable capability.** "These results establish scene recovery as a learnable capability that complements task execution, and show that agents can turn failures into reusable skills" (§5). They also describe the intervention evidence as limited to "declining human intervention over four rounds on one task" (§5). ^v1
- **The authors: supervision scales across robots.** "Because human assistance is needed only at these handoffs, one operator can supervise multiple stations with different scene configurations in parallel" (§3.3). The 14-minute session (^f3) is the only quantitative support. ^v2

## Summary

Recova separates "doing the task" from "fixing the scene after something goes wrong". A coding agent rebuilds a robot workstation as a MuJoCo digital twin, practises the task, and writes and tests recovery programs (for example, pushing down a ring stuck on a peg) when attempts fail. Successful task and recovery rollouts train two separate π0.5-based policies. On real robots, a Gemini monitor watches progress, triggers a learned or programmed recovery, checks that the scene is usable again and lets the task resume. When nothing works, a human operator demonstrates, and that demonstration becomes training data. Four workstations run in parallel under one operator across DAgger rounds.

Most of the real-robot gain comes from ordinary DAgger fine-tuning on collected data (23.8% → 77.5%). Recovery skills add 10 points (to 87.5%), mostly on the two tasks where one misplaced object blocks the rest. The striking "human intervention falls to 0%" result rests on seven episodes in the final round of one task. The episode definitions also matter: verified recoveries end episodes, and operator-discarded episodes are excluded. The simulation leads compare Recova's own runs against numbers copied from other papers.

This is a useful datapoint on how quickly human oversight is being designed out of robot data collection, and on how intervention rates are counted. It does not show sustained autonomy, safe behaviour after failure, or rare-failure reliability.

## Key numbers

- Real robot, 20 trials per task per configuration: 23.8% → 77.5% → 87.5% mean success (Table 3; ^f1).
- Human takeover on one task: 7/8 episodes (round 1) → 0/7 (round 4) (§4.2; ^f2).
- Four-station session: 22/31 episodes by the task policy; human control 11% of station time (§4.2; ^f3).
- Simulation: 78.8% vs 71.7% (LIBERO-Pro); 64.9% vs 38.0% (MolmoSpaces), baselines from publications (Tables 1–2; ^f4).

## Methods and limits

- Tiny denominators and no confidence intervals: 20 trials per cell; 7–8 episodes per DAgger round on one task (^f1, ^f2).
- Operator-judged success; operator-discarded episodes excluded from the intervention rate (^f1, ^f2).
- Simulation baselines are not rerun under matched conditions (^f4).
- The task policy improves between rounds, so falling intervention mixes better task execution with better recovery.
- No measures of collisions, damage or unsafe states. The recovery check is a VLM judgement that the scene is "workable", not a safety verification. Compare the denominators in [[RoboMonitor - Label-Efficient Runtime Monitoring of Robot Task Execution via Predictive Representation Learning]] and the evaluation-design notes [[RoboArena - Distributed Real-World Evaluation of Generalist Robot Policies]] and [[Active Real-World Factor-Based Evaluation for Generalist Robot Policies]].
